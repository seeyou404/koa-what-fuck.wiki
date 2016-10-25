## koa-router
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

* koa-router
  * Router
    * new Router([opts])
    * _instance_
      * .get|put|post|delete|patch => Router
      * .param(param, middleware) => Router
      * .use([path], middleware, [...]) => Router
      * .routes() => function
      * .allowedMethods([options]) => function
      * .redirect(source, destination, code) => Router
      * .route(name) => Layer | false
      * .url(name, params) => String | Error
    * _static_
      * .url(path, params) => string
### Router

类型：外置的路由类

#### new Router([opts])

创建一个路由。

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| [opts] | <code>Object</code> | |
| [opts.prefix] | <code>String</code> | 路由的路径前缀 |

**基本使用**
```javascript
 const app = require('koa')();
 const router = require('koa-router')();****

 router.get('/', function *(next){......});

 app.use(router.routes())
    .use(router.allowedMethods());
```
#### router.get|put|post|patch|delete => <code>Router</code>

> _(注：Router表示的就是方法的返回值是一个路由实例，进而可以实现链式调用)_ 

创建一个router.verb()方法，verb就是http协议中的部分请求动词，比如<code>router.get()</code>或者<code>router.post()</code>等。

当请求的url和方法匹配了某个设定的url模式和请求动词的时候，对应的回调函数就会被调用

```javascript
 router
   .get('/', function *(next){
      this.body = 'Hello World'; 
 })
   .post('/users', function *(next){
     // ... 
 })
   .put('/users/:id', function *(next){
     // ..
 })
   .del('/users/:id', function *(next){
    // ..
 })
```
路由的路径将通过[path-to-regexp](https://github.com/pillarjs/path-to-regexp)转换成正则表达式

#### 命名路由

路由有一个可选的名字，让你在开发阶段能够轻松的生成一个url和重命名一个url

```javascript
router.get('user', '/users/:id', function *(next){
  // ...
})
router.url('usre', 3);
// => '/users/3'
```
#### 多个中间件形式
> 我们可以为我们的某个路由指定多个中间件回调函数，这些中间件会被一次调用。这些路由中间件之间的上下文是共享的

```javascript
 router.get('/users/:id', function *(next){
    this.user = yield User.findOne({this.params.id});
    yield next;
 }, function *(next){
    console.log(this.user);
    // => {id:17, name:'Alex'}
 })
```
#### 嵌套路由
嵌套路由也被支持

```javascript
const forums = new Router();
const posts = new Router();

posts.get('/', function *(next){});
posts.get('/user/:id', function *(next){});
forums.get('/forums/:pid/posts', posts.routes(), posts.allowedMethods());

//响应 '/forums/123/posts'  '/forums/123/posts/456'
app.use(forums.routes());
```

#### 路由前缀
路由在创建的时候可以指定一个前缀，这个前缀会被置于路由的最顶层，也就是说，这个路由的所有请求都是相对于这个前缀的

```javascript
  const router = new Router({
    prefix: '/users'
  });
  
  router.get('/', ...); //实际的响应路径是：/users
  router.get('/:id', ...); //实际的响应路径是：/users/:id
```

#### URL参数

我们可以通过cxt.params来获取路由参数

```javascript
 router.get('/:category/:title', function *(next){
   console.log(this.params);
 })

 //请求 /seeyou404/koa-what-fuck的时候就会输出
 // => {category: 'seeyou404', title: 'koa-what-fuck'}
```

**类别**：<code>Router</code>实例的属性

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | <code>String</code> | |
| [middleware] | <code>function</code> | 可选的路由中间件 |
| callback | <code>function</code> | 路由回调函数 |

**比如结合koa-body来使用**
```javascript
const app = require('koa');
const router = require('koa-router')();
const koaBody = require('koa-body')();

router.post('/user/:id', koaBody, function *(next){
  //进行逻辑处理
})

app.use(router.routes()).listen(8000, () => {
  console.log('the server is running on the port 8000');
})
```

#### router.routes => <code>Function</code>
返回一个函数，这个函数会根据请求的路径自动匹配路由。这是路由实例的一个属性

#### router.use([path], middleware, [callback...]) => <code>Router</code>
在使用路由回调之前，使用路由中间件
只有路由被匹配的时候才会运行。如果声明了一个明确的路径，中间件只会在请求包含给定的路径的时候才会运行。这个也是路由实例的一个属性
| 参数 | 类型 |
| --- | --- |
| [path] | <code>String</code> |
| middleware | <code>function</code> |
| [...] | <code>function</code> |

**实例**

```javascript
 router.use(session(), authorize());
  
 //路径符合的时候才会调用路由中间件
 router.use('/user', userAuth());

 app.use(router.routes());
```

#### router.prefix(prefix) => <code>Router</code>
> 这是为路由设置前缀的第二种方式，为初始化后的路由设置前缀，也是路由实例的一个属性

**两种方式：**

```javascript
 //第一种：初始化的设置
 const router = new Router({
   prefix:'/user'
 });
 
 //第二种：初始化之后设置
 const router = new Router();
 router.prefix = '/user';
```

#### router.allowedMethods([options]) => <code>function</code>
返回一个单独的中间件，以便为请求返回一个<code>Allow</code>响应头，包含被允许的方法，也会在恰当的时候返回<code>405 Method Not Allowed</code>和<code>501 Not Implemented</code>。也是路由实例的一个属性

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| [options] | <code>Object</code> | |
| [options.throw] | <code>Boolean</code> | 抛出错误，而不是在响应中设置header和status |
| [options.notImplemented] | <code>Function</code> | 用该函数的返回值来来代替默认的NotImplemented错误(501状态码) |
| [options.methodNotAllowed] | <code>Function</code> | 用该函数的返回值来代替默认的MethodNotAllowed错误(405状态码) |

**实例**

```javascript
 const app = require('koa')();
 const router = require('koa-router')();
 
 app.use(router.routes()).use(router.allowMethods());
```

**使用**[Boom](https://github.com/hapijs/boom)

```javascript
 const app = require('koa')();
 const router = require('koa-router')();
 const Boom = require('boom')();
 
 app.use(router.routes()).use(router.allowMethods({
   throw: true,
   notImplemented: () => new Boom.notImplemented(),
   methodNotAllowed: () => new Boom.methodNotAllowed()
 }))
```

#### router.redirect(source, destination, code) => <code>Router</code>
重定向source到destination。同时返回30X的状态码
source和bdestination可以可路由的名称

```javascript
 router.redirect('/login', 'sign-in');
```

和下面的形式等价

```javascript
 router.all('/login', function *(){
  this.redirect('/sign-in');
  this.status = 301;
 })
```

**类别**：路由实例的一个方法

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| source | <code>String</code> | url或者路由的名字 |
|destination | <code>String</code> | url或者路由的名字 |
| code | <code>Number</code> | http状态码(默认是301) |

#### router.route(name) => <code>Layer | false</code>
使用给定的<code>name</code>查找路由

**类别**：路由实例的属性

| 参数 | 类型 | 
| --- | --- |
| name | <code>String</code> |

#### router.url(name, params) => <code>String | Error</code>
为路由生成一个url，参数是路由名称和一个命名参数的映射

```javascript
 router.get('user', '/users/:id', function *(next){
   // ...
 })

 router.url('user', 3);
 // => '/users/3'
 
 router.url('user', { id: 3 });
 // => '/users/3'
```

**类别**:路由的实例方法

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | <code>String</code> | 路由名称 |
| params | <code>Object</code> | url参数 |

#### router.param(param, middleware) => <code>Router</code>
为给定的参数运行中间件，对于自动加载和认证十分有用

**类别**：路由实例的方法

| 参数 | 类型 |
| --- | --- |
| param | <code>String</code> | 
| middleware | <code>function</code> | 

**实例**

```javascript
 router
   .param('user', function *(next){
     this.user = users[id];
     if(!this.user) return this.status = 404;
     yield next;
 })
  .get('/users/:user', function *(next){
    this.body = this.user;
  })
  .get('/users/:user/friends', function *(next){
    this.body = yield this.user.getFriends();
 })

 // /user/3 => {"id": 3, "name": "Alex"}
 // /users/3/friends => [{"id": 4, "name": "TJ"}]
```

#### Router.url(path, params) => <code>String</code>
根据给定的url模式和参数创建url

**类别**：<code>Router</code>的静态方法

| 参数 | 类型 | 描述 | 
| --- | --- | --- |
| path | <code>String</code> | url模式 |
| params | <code>Object</code> | url参数 |

**实例**

```javascript
 const url = Router.url('/users/:id', {id: 1});
 // => '/users/1'
```