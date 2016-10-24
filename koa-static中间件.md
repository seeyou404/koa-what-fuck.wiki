# koa-static
koa的静态文件服务中间件，内部使用koa-send中间件实现
## 安装
```bash
$ npm install koa-static
```
## API
```javascript
 var koa = require('koa');
 var app = koa();
 app.use(require('koa-static')(root, opts));
```

* root 指定静态文件服务器的根目录，不在根目录中的文件不能通过服务器访问到
* opts 静态文件服务器的配置对象

## Options
* maxage：指定浏览器缓存的max-age的值，单位是毫秒，默认是0
* hidden：是否允许传输隐藏文件，默认是false
* index：服务器默认访问的文件的名称，默认是'index.html'
* defer：如果设定为true，那么yield之后的所有下流中间件都能够有限发出响应
* gzip：如果gzip的格式被支持，或者请求的.gz的文件存在。那么则会自动的传输gzipped格式的文件，默认是true

## Example
```javascript
 const koa = require('koa');
 const static = require('koa-static');
 
 const app = koa();
 const config = {
   "port":8080,
   "static":path.resolve(__dirname, '../client')
 };

 //设置静态文件服务器的根目录
 app.use(static(config.static));
 app.listen(config.port, () => {
   console.log(`the server is running on the port ${config.port}`);
 })
```