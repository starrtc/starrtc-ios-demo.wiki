常见问题
---
- 请尽量使用最新版本进行测试

问题反馈（请将每问答案给出），请尽量在github上提issue反馈：<br/>
- 1  哪2端进行测试的，比如是Android和web互测，还是Android和iOS互测？是不是自已搭建的服务端程序？<br/>
- 2 如果是web端，是什么浏览器，版本是多少，是手机上的浏览器还是pc，mac上的浏览器？
- 3 拷贝相关日志供我们分析。请提供server端日志和测试的客户端日志：安卓的日志请连接android studio通过starrtc过滤后拷贝，ios通过xcode输出后拷贝，pc的日志文件在star.rtc, web的按f5看控制台输出后，提供完整截图。

iOS端常见问题
---
- ld: 'libstarRTC.a(XHLiveManager.o)' does not contain bitcode. You must rebuild it with bitcode enabled (Xcode setting ENABLE_BITCODE), obtain an updated library from the vendor, or disable bitcode for this target. file 'libstarRTC.a' for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)<br/>
把你项目的bitcode关掉
