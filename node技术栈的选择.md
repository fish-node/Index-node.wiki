### node
node两大核心特色
- js运行环境
- 异步驱动

作为js的运行环境，node与前端技术链相辅相成，node为大大方便前端开发服务器以及搭建构建工具，同时前端程序员的参与让node生态后来居上，极其繁荣。

但是成也萧何败萧何，作为浏览器的脚本语言，js留下的坑太大了：动态类型、规范化。。。。以至于你一直要学新东西，但是这种新不是思想与设计的新，而是填坑，新的没有价值。

### TS

不用说了，至少对我而言，无ts，不node。一行js代码都不想写！！！

### MongoDB + mongoose

从技术选型上来说，我是不太愿意在node中连接关系数据库的

- ts的类型系统只是编译阶段的，js的弱类型做orm映射的时候太难受了
- Java 的JDBC + MyBatis/JPA 太惊艳了

node应该扬长避短

而MongoDB就不一样了
- JSON就是脱胎于js，和文档数据库结合太舒服了

### koa

node的web框架群雄割据，最终我还是选择了koa

- express提供了http web框架经典的实现
- koa的实现很node，第一次看的时候太惊艳了

既然选择node，我还是更希望使用koa这个非常node的框架

而其他的框架问题是，群雄格局，真的不知道怎么选，hapi还是fastjs? 我选择SpringMVC！！

koa很小巧，我还是喜欢这种

企业级的解决方案就交给Java把，koa是个很好的玩具

### template

我觉得模板引擎没必要学，那么多，没意义

- rest + vue/react
- rest + nuxt/next

就行可，偶尔花十分钟写个demo就行了