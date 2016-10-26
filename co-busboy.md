### co-busbody

> 这个中间件主要是用于解析Content-Type为multipart/*的数据。同时，我们可以再co和koa里面使用yield进行调用

#### 安装
```bash
$ npm install co-busbody --save-dev
```

#### 官方例子
```javascript
const parse = require('co-busbody');
const app = require('koa')();

app.use(function *(){
 //请求体必须是multipart，否则busbody不能够解析它
 if(!this.request.is('multipart/*')){
  return yield next;
 }
 
 let parts = parse(this);
 let part;
 
 while(part = yield parts){
  if(part.length){
   //busboy解析之后的每个字段都是数组
   console.log(`key-${part[0]}`);
   console.log(`value-${part[1]}`);
  }else{
   //否则它是一个stream
   part.pipe(fs.createWhiteStream('file.txt'))
  }
 }
 console.log('we have done the ')
})
```

#### 自己的例子

```javascript
const koa = require('koa');
const parse = require('co-busboy');
const compose = require('koa-compose');
const fs = require('fs');
const render = require('./render.js');

const app = module.exports = koa();

function *index(next){
  if('GET' === this.method && '/' === this.path){
    this.body = yield render('add');
  }else{
    yield next;
  }
}

function *post(next){
  console.log(this.request.is('multipart/*'));
  if('POST' !== this.method || !this.request.is('multipart/*')){
    return yield next;
  }

  let parts = parse(this);
  let part;

  while (part = yield parts) {
    if(part.length){
      console.log(`the key is -- ${part[0]} and the value is -- ${part[1]}`);
    }else{
      part.pipe(fs.createWriteStream('file.txt'));
    }
  }
  return yield next;
}

function *cannotfind(next){
  this.body = 'cannot find the page';
}

app.use(compose([index, post, cannotfind]));

if(!module.parent){
  app.listen(8000, () => {
    console.log('the server is listening 8000');
  })
}

```
牢记：那个parts将会按照他们在表单中定义的顺序进行划分，所以，你应该把你的CSRF的token放在表单的最起始位置，把最大的文件放在最后

如果你想co-busboy自动的处理字段，你可以设置autoFields：true选项。

```javascript
var parse = require('co-busboy')
 
app.use(function* (next) {
  var parts = parse(this, {
    autoFields: true
  })
  var part
  while (part = yield parts) {
    // it's a stream 
    part.pipe(fs.createWriteStream('some file.txt'))
  }
  console.log('and we are done parsing the form!')
  // .field 以键值对的形式保存表单的各个字段的内容
  console.log(parts.field._csrf)
  // .fields 以数组[key, value]的形式保存各个表单字段的含义
  console.log(parts.fields[0])
})
```

### csrf检查的例子
我们可以使用options.checkField钩子函数来处理表单字段的检查。这个函数的基本参数主要有如下几种:function (name, val, fieldnameTruncated, valTruncated)

> 用自己的例子来检查 一下这个表单字段的基本使用

```javascript
const koa = require('koa');
const parse = require('co-busboy');
const compose = require('koa-compose');
const fs = require('fs');
const render = require('./render.js');

const app = module.exports = koa();

function *index(next){
  if('GET' === this.method && '/' === this.path){
    this.body = yield render('add');
  }else{
    yield next;
  }
}

function *post(next){
  console.log(this.request.is('multipart/*'));
  if('POST' !== this.method || !this.request.is('multipart/*')){
    return yield next;
  }

  let cxt = this;
  let parts = parse(this,{
    checkField(name, value){
      //我们可以在这个函数里面，对表单的各个字段进行一些基本的验证
      if(name === 'name' ){
        cxt.throw(500, 'name not needed');
      }
    }
  });

}

function *cannotfind(next){
  this.body = 'cannot find the page';
}

app.use(compose([index, post, cannotfind]));

if(!module.parent){
  app.listen(8000, () => {
    console.log('the server is listening 8000');
  })
}

```
### 文件后缀名检查的例子
我们可以使用options.checkFile这个钩子函数进行文件的后缀名的检查。这个函数的基本形式如下:function(fieldname, file, filename, encoding, mimeType)

```javascript
var parse = require('co-busboy')
var path = require('path')
 
app.use(function* (next) {
  var ctx = this
  var parts = parse(this, {
    // only allow upload `.jpg` files 
    checkFile: function (fieldname, file, filename) {
      if (path.extname(filename) !== '.jpg') {
        var err = new Error('invalid jpg image')
        err.status = 400
        return err
      }
    }
  })
  var part
  while (part = yield parts) {
    // ... 
  }
})
```

### API

#### parts = require('co-busboy')(stream, [options])

```javascript
const parse = require('co-busboy');
const parts = parse(stream, {
 autoFields:true
})
```
<code>options</code>被传递给busboy。唯一的额外的选项是<code>autoFields</code>
**注意**：如果busboy事件，<code>partsLimit</code>,<code>filesLimit</code>,<code>fieldsLimit</code>,被触发。将抛出一个错误

#### part = yield parts
Yield下一部分，如果autoFiels:true。这个将是一个文件流，否则它将作为数组的一个字段
* Readable Stream
 * fieldname
 * filename 
 * transferEncoding or encoding
 * mimeType or mime
* Field[]
 * fieldname
 * value 
 * valueTruncated-Boolean
 * fieldnameTruncated-Boolean
 
#### parts.field{}
如果<code>autoFields:true</code>，这个对象将是键值对保存表单字段

### parts.fields[]
如果<code>autoFields:true</code>，这个以数组的形式保存表单字段