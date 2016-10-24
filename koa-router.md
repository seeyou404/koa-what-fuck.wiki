## koa-router中间件
> koa路由中间件

* 类express风格的路由使用方式`app.get`,`app.put`,`app.post`等 
* 命名的URL参数
* 使用url命名的路由
* 多种请求和响应的方式
* 支持405 Method Not Allowed 和 501 Not Implemented
* 多路由中间件
* 多种路由定义
* 嵌套的路由
* 支持 ES7 async/await 

### 安装
使用npm进行安装
```bash
$ npm install koa-router
```
### API参考

*koa-router
  * Router
    * new Router([opts])
    * _instance_
      * .get|put|post|delete|patch => router
      * .param(param, middleware) => router
      * .use([path], middleware, [...]) => router
      * .routes() => router
      * .allowedMethods([options]) => function