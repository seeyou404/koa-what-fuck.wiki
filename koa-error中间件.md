# koa-error
koa的错误响应中间件
* text
* json
* html

## 安装
```bash
$ npm install koa-error --save-dev
```

## 选项
* template:显示错误的模板文件的路径
* engine:处理错误的模板引擎
* cache:缓存编译函数，默认是：NODE_DEV != 'development'

## 自定义模板
通过使用模板选项，我们可以覆盖默认的模板，有如下可用的局部变量：
* env:koa的运行环境
* ctx:koa运行的上下文
* request:本次的请求对象
* response:本次的响应对象
* error:错误的描述性文字
* stack:输出错误栈
* status:表示错误的状态码
下面是一些例子

## jade
```javascript
app.use(error({
  engine: 'pug',
  template: __dirname + '/error.pug'
}));
```

```jade
doctype html
html
  head
    title= 'Error - ' + status
  body
    #error
      h1 Error
      p Looks like something broke!
      if env == 'development'
        h2 Message:
        pre: code= error
        h2 Stack:
        pre: code= stack
```
## 项目中使用
```javascript
const koa = require('koa');
const error = require('koa-error');
const static = require('koa-static');
const resolve = require('path').resolve;

app.use(static(resolve(__dirname, './views')));
app.use(error({
  engine: 'jade',  //指定模板引擎的名字
  template: resolve(__dirname, './client/views/error/error.jade')
}))

app.listen(8080, () => {
  console.log('the server is running on the port 8080');
})
```