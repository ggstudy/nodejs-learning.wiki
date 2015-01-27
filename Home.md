Welcome to the nodejs-learning wiki!

1. How to get the timestamp.
* new Date().gettime() or new Date().valueOf 毫秒级
* Date.(new Date());

2. Why the lookup event callback cannot be called in httprequest?
* 可能是因为，在注册 lookup event 之前，socket 已经创建了，所以emit lookup 是在 lookup 之前。