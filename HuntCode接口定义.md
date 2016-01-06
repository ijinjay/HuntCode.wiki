####接口定义
数据统一用json传输，某些接口可以考虑使用模板，简单一些

#####接口              　　
|方式|path|功能简介|
|:--|:---|:-----|
|GET| /users/new|跳转到注册页|
|POST| /users  	|创建用户|
|GET| /users/:user_id/projects	|获取指定用户的项目列表|
|GET| /users/:user_id	|获取用户信息|
|POST| /users/login 	|用户登陆|
||||
|GET| /projects　　　 	|获取项目列表|
|GET| /projects/:project_id/stars 	|获取制定项目的点赞用户列表|
|GET| /projects/:project_id 	|获取指定项目信息|
|GET| /projects/new 	|创建项目页|
|POST| /projects	|创建项目|
|GET| /projects/:date_time	|获取指定日期的项目集|
||||
|POST| /stars  	|点赞|