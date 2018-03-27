WPE WebKit is a big project, lots of code to compile means unless you've got 32 cores at hand it may take a while. Now Yocto's sstate cache works great when there is no change. However if you're developing WPE WebKit or making frequent recipe changes to fine tune settings you're in for lots of recompiles.


At the writing of this document on a standard core i5 (4 cores, 8 HT) it takes about 45 to 60 minutes to recompile WPE WebKit. Now fine tuning things for embedded devices might require you to enable/disable a few things in a row, waiting 60 minutes a try... well isn't that great.


This is where ccache is fantastic, compile cache checks previous compilation output and if its the same it copies it from cache. Now keeping ccache outside of the WPE WebKit Yocto build directory means a lot of code can just be copied back in when you're rebuilding. Often enabling a feature or applying patches are limited to a hand full files in WebKit out of 4800+ files. Unfortunately ccache and Yocto do not like to play well together. However, there is hope! 


A noble gentlemen from our sister port WPE WebKit posted the following patch:
https://patches.openembedded.org/patch/136440/


Now that never got applied upstream, hopefully we can make that happen. 


Rebased patched for master Poky (should also apply to OpenEmbedded-core):
```
diff --git a/meta/classes/cmake.bbclass b/meta/classes/cmake.bbclass
index fcfd5dda4f..589b515284 100644
--- a/meta/classes/cmake.bbclass
+++ b/meta/classes/cmake.bbclass
@@ -4,9 +4,6 @@ OECMAKE_SOURCEPATH ??= "${S}"
 DEPENDS_prepend = "cmake-native "
 B = "${WORKDIR}/build"

-# We need to unset CCACHE otherwise cmake gets too confused
-CCACHE = ""
-
 # What CMake generator to use.
 # The supported options are "Unix Makefiles" or "Ninja".
 OECMAKE_GENERATOR ?= "Ninja"
@@ -25,8 +22,8 @@ python() {
         bb.fatal("Unknown CMake Generator %s" % generator)
 }
 # C/C++ Compiler (without cpu arch/tune arguments)
-OECMAKE_C_COMPILER ?= "`echo ${CC} | sed 's/^\([^ ]*\).*/\1/'`"
-OECMAKE_CXX_COMPILER ?= "`echo ${CXX} | sed 's/^\([^ ]*\).*/\1/'`"
+OECMAKE_C_COMPILER ?= "${@'${CC}'.replace('${CCACHE}','',1).split(' ')[0]}"
+OECMAKE_CXX_COMPILER ?= "${@'${CXX}'.replace('${CCACHE}','',1).split(' ')[0]}"
 OECMAKE_AR ?= "${AR}"

 # Compiler flags
@@ -137,10 +134,17 @@ cmake_do_configure() {
                oecmake_sitefile=
        fi

+        if [ -n "${CCACHE}" ]; then
+               OECMAKE_CCACHE="-DCMAKE_C_COMPILER_LAUNCHER=${CCACHE} -DCMAKE_CXX_COMPILER_LAUNCHER=${CCACHE}"
+        else
+               OECMAKE_CCACHE=""
+        fi
+
        cmake \
          ${OECMAKE_GENERATOR_ARGS} \
          $oecmake_sitefile \
          ${OECMAKE_SOURCEPATH} \
+         ${OECMAKE_CCACHE} \
          -DCMAKE_INSTALL_PREFIX:PATH=${prefix} \
          -DCMAKE_INSTALL_BINDIR:PATH=${@os.path.relpath(d.getVar('bindir'), d.getVar('prefix'))} \
          -DCMAKE_INSTALL_SBINDIR:PATH=${@os.path.relpath(d.getVar('sbindir'), d.getVar('prefix'))} \
diff --git a/meta/conf/bitbake.conf b/meta/conf/bitbake.conf
index 71f0b0a..8325fd4 100644
--- a/meta/conf/bitbake.conf
+++ b/meta/conf/bitbake.conf
@@ -443,7 +443,7 @@ export PATH
 CCACHE ??= ""
 # Disable ccache explicitly if CCACHE is null since gcc may be a symlink
 # of ccache some distributions (e.g., Fedora 17).
-export CCACHE_DISABLE ??= "${@[0,1][d.getVar('CCACHE', True) == '']}"
+#export CCACHE_DISABLE ??= "${@[0,1][d.getVar('CCACHE', True) == '']}"
```


This together with the latest change https://github.com/WebPlatformForEmbedded/meta-wpe/commit/e6f7bca54b20879de9302c886c8f9f736b031550 meta-wpe will enable WPE WebKit to leverage the ccache. Mind you, first build will still take time and when there are big deltas on WPE this will void the cache a bit. But once you have the first build done, rebuilding should take less then a few minutes. 


With those changes rebuild times vary, for me they've been between 20m to a few minutes dependent on the changes/delta en cache hit. To verify your ccache is being used:

```
ccache -s
```

This should return:

```
cache directory                     /home/wouter/.ccache
primary config                      /home/wouter/.ccache/ccache.conf
secondary config      (readonly)    /etc/ccache.conf
cache hit (direct)                  9249
cache hit (preprocessed)            4197
cache miss                          9989
couldn't find the compiler             1
files in cache                     33720
cache size                           2.0 GB
max cache size                       5.0 GB
```

While WPE WebKit is building you should see cache hit/miss ratio go up. This means the ccache is being used on your compile and subsequent rebuild times ought to go a lot faster then before.

Happy (re)building!