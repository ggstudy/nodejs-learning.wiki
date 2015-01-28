Installation
1. go to http://nodejs.org/download/ 下载。

2. exe 就是一个node 可执行文件。msi 包含 npm (包管理器）

3. debugger 有3种方式 a) node debug x.js 用 debugger 在代码中加断点。b) 用V8的plugin c) 用 Chrome 的Debug plugin 
           * npm -g npm install -g node-inspector
           * node –debug-brk=5858 test.js
           * 新起个命令 ==》 node-inspector
           * http://127.0.0.1:8080/debug?port=5858