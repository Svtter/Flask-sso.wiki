Welcome to the Flask-sso wiki!

- [单点登录系统](https://github.com/Svtter/Flask-sso/wiki/单点登陆系统设计)
- [注册模块-用户验证](https://github.com/Svtter/Flask-sso/wiki/%E6%B3%A8%E5%86%8C%E6%A8%A1%E5%9D%97-%E7%94%A8%E6%88%B7%E9%AA%8C%E8%AF%81)

我们的主框架是flask，flask对于每个请求(url)都会新建一个线程进行处理。
测试POST，GET请求的时候，可以使用`curl`，也可以使用[postman](http://lucia.xicp.cn/2016/05/21/test/postman%E7%AC%94%E8%AE%B0/)。

对于RESTful API，可以参考[这个文档](http://www.pythondoc.com/flask-restful/first.html)来进行设计。