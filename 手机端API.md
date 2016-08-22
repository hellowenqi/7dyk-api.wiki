# 目录
* [浏览历史记录](#历史记录)
  * [查询历史记录](#查询历史记录) 
  * [删除历史记录](#删除历史记录)
* [修改问题](#修改问题)
* [获取导师列表](#获取导师列表)
* [获取用户列表](#获取用户列表)
* [修改导师](#修改导师)
* [登录](#登录)
* [刷新验证码](#刷新验证码)

------

##获取问题列表
GET ``admin/v1/question``
###参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
page | true | int | 起始页 |
number| true | int | 每页包含的数目 |
is_answered | true | boolean | 是否是被回答的问题
field | false | String | 与sort同时使用，排序名称，可选项：answer_listen、 answer_listen_virtual、answer_like、answer_like_virtual、weight、question_id、question_prize、 question_time、 teacher_id、user_id
sort | false | String | 与field同时使用，升序（“asc”）、降续（‘desc’）
search | false | String | 搜索的内容（对问题内容搜索）