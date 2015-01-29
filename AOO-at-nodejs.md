问题：
要监控 nodejs 中的网络创建活动。如 DNS Lookup 成功，Connect 成功。HTTP Request data receive， 等。

解决方案：
1. 在Socket/HTTP Connection 创建后，对Instance 加Event Hooker
问题：代码耦合度增加，Socket创建时不需要知道Monitor 的需求

2. 把NodeJS 的Lib net.js, http.js, https.js 改写掉。重新打包。
问题：个性化的NodeJS 版本，之后的升级，Patch 都是麻烦事

3. 把NodeJS 的Lib net.js, http.js, https.js 改写掉。用npm 替换。
问题：个性化的NodeJS 版本，之后的升级，Patch 都是麻烦事

4. Override Socket，用 Mysocket。
问题：好像搞不定，HTTP 是自己去 require 'net' 的。

5. Override Socket， Class.prototype.method = function ...
问题：不知道其他component call Socket 是怎么样的

6. 在Event 机制上想办法。Nodejs 的Event 侦听是基于 Object 而不是类的。
