### 安装
```bash
$ npm install co-body
```

### 选项

* <code>limit</code> number或者string表示请求大小的限制(json数据的大小是1mb，form-urlencoded数据的大小是56kb)
* <code>strict</code> 当设置为true的时候，json解析的时候参数只能是数组或者对象。当设置为false的时候，可以传递任意类型的数据格式。默认是true。(而且<code>strict</code>模式下的返回值总是对象)
* <code>queryString</code> 对象类型的数据，解析查询字符串和表单数据的时候
* <code>jsonTypes</code> co-body用来判断何种媒体类型作为json类型进行解析，通过[type-is](https://github.com/jshttp/type-is)库进行判断
* <code>formTypes</code> co-body用来判断何种媒体类型作为form类型进行解析，通过[type-is](https://github.com/jshttp/type-is)库进行判断
* <code>textTypes</code> co-body用来判断何种媒体类型作为text类型进行解析，通过[type-is](https://github.com/jshttp/type-is)库进行判断

更多可以使用的选项，请参考[raw-body](https://github.com/stream-utils/raw-body#getrawbodystream-options-callback)

### 例子
```javascript
var parse = require('co-body');

// application/json
var body = yield parse.json(req);

// explicit limit
var body = yield parse.json(req, { limit: '10kb' });

// application/x-www-form-urlencoded
var body = yield parse.form(req);

// text/plain
var body = yield parse.text(req);

// either
var body = yield parse(req);

// custom type
var body = yield parse(req, { textTypes: ['text', 'html'] });
```

### Koa
这个仓库也支持koa中的ctx.req。所以我们在koa中可以直接通过this来代替cxt.req

```javascript
// application/json
var body = yield parse.json(this);

// application/x-www-form-urlencoded
var body = yield parse.form(this);

// text/plain
var body = yield parse.text(this);

// either
var body = yield parse(this);
```