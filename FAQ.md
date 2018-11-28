**1. 崩溃报在了com.argusapm.android包下，请问一定是ArgusAPM的错误吗？**

因为ArgusAPM内部的部分功能采用了AOP代码织入，APK在构建的时候如果被这些AOP文件织入了相关的代码，将会有部分的APP代码在混淆的时候会被分配到该包下，请反混淆后确认是不是ArgusAPM引起的崩溃。
