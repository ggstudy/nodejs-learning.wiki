Welcome to the nodejs-learning wiki!

1. How to get the timestamp.
* new Date().gettime() or new Date().valueOf 毫秒级
* Date.(new Date());

2. Why the lookup event callback cannot be called in httprequest?
* 可能是因为，在注册 lookup event 之前，socket 已经创建了，所以emit lookup 是在 lookup 之前。

3. 如何在nodejs 运行时输出某 func 的代码吗？ eval 的反向。用Debug
node debug app.js

4. JS 的问题，大量的一致性不能在编译时检查，都要到运行时。很容易出错。

5. nodejs 的升级 ==》 http://www.jb51.net/article/52409.htm