####HuntCode数据库设计

#####用户表(user)
| 字段名| 类型    |  简介   |
|:--------|:--------|:--------|
|id|long|自增id|
|username|string|用户名|
|email|string| 邮箱（唯一)|
|password|string|密码（加密）|
|avatar|string|头像地址|
|created_time|datetime|创建时间|
|updated_time|datetime|更新时间|

#####第三方登陆表(待定)(thirdparty)
| 字段名| 类型    |  简介   |
|:--------|:--------|:--------|
|id|long|自增id|
|identifier|string|第三方登陆唯一标示|
|user_id|long| 用户id(对应用户表)|
|type|int|第三方登录类型|
|created_time|datetime|创建时间|
|updated_time|datetime|更新时间|

#####项目表(project)
| 字段名| 类型    |  简介   |
|:--------|:--------|:--------|
|id|long|自增id|
|title|string|项目标题|
|intro_content|string|简介内容|
|user_id|long| 用户id(对应用户表)|
|language|string|项目语言|
|source_url|string|项目地址(URL)|
|status|int|项目状态，0审核/1发布|
|created_time|datetime|创建时间|
|updated_time|datetime|更新时间|

#####点赞表(star)
| 字段名| 类型    |  简介   |
|:--------|:--------|:--------|
|id|long|自增id|
|user_id|long|用户|
|project_id|long| 项目id|
|created_time|datetime|创建时间|

#####订阅表(subscribe)
| 字段名| 类型    |  简介   |
|:--------|:--------|:--------|
|id|long|自增id|
|sub_email|string|订阅邮箱|
|status|int| 订阅状态,0取消/1订阅中|
|created_time|datetime|创建时间|
|updated_time|datetime|更新时间|
#####评论表
| 字段名| 类型    |  简介   |
|:--------|:--------|:--------|
|id|long|自增id|
|user_id|long|评论用户id|
|project_id|long| 项目id|
|content|string|内容|
|created_time|datetime|创建时间|

user: id, username, email, password, avatar, created_time, updated_time,

thirdparty: id, identifier, user_id, type, created_time, uppdated_time

project: id, title, intro_content,language, source_url, user_id, created_time, updated_time, status

star: id, project_id, user_id, created_time

subscribe: id, sub_email, status, created_time

comment: id, user_id, project_id, content,created_time