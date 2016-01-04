记录一些安卓开发的新技术：

**Realm for Android快速入门教程**

http://www.jcodecraeer.com/a/anzhuokaifa/androidkaifa/2015/1226/3807.html

Realm是一个可以替代SQLite以及ORMlibraries的轻量级数据库。
相比SQLite，Realm更快并且具有很多现代数据库的特性，比如支持JSON，流式api，数据变更通知，以及加密支持。
（此数据库只做了解，据说使用并不方便，还是使用greendao吧。）

**Android 高清加载巨图方案 拒绝压缩图片**
http://www.jcodecraeer.com/a/anzhuokaifa/androidkaifa/2015/1021/3607.html
使用BitmapRegionDecoder来获取局部bitmap对象。