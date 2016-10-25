### 安装
```bash
$ npm install co-body
```

### 选项

* <code>limit</code> number或者string表示请求大小的限制(json数据的大小是1mb，form-urlencoded数据的大小是56kb)
* <code>strict</code> 当设置为true的时候，json解析的时候参数只能是数组或者对象。当设置为false的时候，可以传递任意类型的数据格式。默认是true。(而且<code>strict</code>模式下的返回值总是对象)
* <code>queryString</code> 对象类型的数据，解析查询字符串和表单数据的时候