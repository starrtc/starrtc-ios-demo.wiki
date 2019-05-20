* ld: 'libstarRTC.a(XHLiveManager.o)' does not contain bitcode. You must rebuild it with bitcode enabled (Xcode setting ENABLE_BITCODE), obtain an updated library from the vendor, or disable bitcode for this target. file 'libstarRTC.a' for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)

解决：把你自己项目的bitcode关掉