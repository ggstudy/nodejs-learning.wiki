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

6. PhantomJS 是一个基于WebKit的服务器端 JavaScript API。可以当作无界面的浏览器。http://www.woiweb.net/phantomjs-quick-use-tutorials.html

7. casperjs CasperJS[1] 是一个开源的导航脚本处理和测试工具，基于PhantomJS（前端自动化测试工具）编写。CasperJS简化了完整的导航场景的过程定义，提供了用于完成常见任务的实用的高级函数、方法和语法。