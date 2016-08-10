# 目录
* [获取问题列表](#获取问题列表)
* [修改问题](#修改问题)
* [获取导师列表](#获取导师列表)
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
###请求示例
admin/v1/question?page=1&number=1&is_answered=true&field=question_id&order=asc
###结果示例
```
{
  "errCode": 0,
  "msg": "ok",
  "data": {
     page: 1,
     number: 1,
     total:30,
     datas：[
		{
		  "answer_listen": 0,
		  "answer_listen_virtual": 0,
		  "answer_like": 2,
		  "answer_like_virtual": 0,
		  "answer_audio": "f784cd7a351297bdc3bd8650d82d3b8e",
		  "weight": 2,
		  "question_id": 54,
		  "question_content": "测试提问功能，录一下音吧",
		  "question_prize": 1,
		  "question_time": "2016-07-10 17:40:10",
		  "teacher_id": 29,
		  "teacher_name": "57",
		  "teacher_face": "http://wx.qlogo.cn/mmopen/csYI6pZQtg2FVBFlL1czuMqgibwlrV56d8LiccXvnrYEaqBjxQricTicialtbzYBTFsQ8bD25yON7uoJkyficchfgUdoSHhlv0ZgQJ/0",
		  "user_id": 30,
		  "user_name": "秋泽",
		  "user_face": "http://wx.qlogo.cn/mmopen/Q3auHgzwzM7EuyG4CHbGHwXXibDjV0N2u2micSalWjlZXpTkv596dstNcDcXFxM1cZNnyppIW8XrZwBeC4J3cPew/0",
		  "is_answered": 1
		}
	  ]
    }
}
```
------

##修改问题
POST ``admin/v1/question/questionModify``
###参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
question_id | true | int | 问题Id |
order| false | int | 顺序 |
answer_like_virtual | false | int | 回答点赞数 |
answer_listen_virtual | false | int | 回答收听数 |

------



##获取导师列表
GET ``admin/v1/teachers``
###参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
page | true | int | 起始页 |
number| true | int | 每页包含的数目 |
is_answered | true | boolean | 是否是被回答的问题
field | false | String | 与sort同时使用，排序名称，可选项：answer_listen、 answer_listen_virtual、answer_like、answer_like_virtual、weight、question_id、question_prize、 question_time、 teacher_id、user_id
sort | false | String | 与field同时使用，升序（“asc”）、降续（‘desc’）
search | false | String | 搜索的内容（对问题内容搜索）
###请求示例
admin/v1/teachers?number=1&&page=1&&field=listener_number&&order=asc&&search=life
###结果示例
```
{
  "errCode": 0,
  "msg": "ok",
  "data": {
     page: 1,
     number: 1,
     total:30,
     datas：[
		{
		  "answer_listen": 0,
		  "answer_listen_virtual": 0,
		  "answer_like": 2,
		  "answer_like_virtual": 0,
		  "answer_audio": "f784cd7a351297bdc3bd8650d82d3b8e",
		  "weight": 2,
		  "question_id": 54,
		  "question_content": "测试提问功能，录一下音吧",
		  "question_prize": 1,
		  "question_time": "2016-07-10 17:40:10",
		  "teacher_id": 29,
		  "teacher_name": "57",
		  "teacher_face": "http://wx.qlogo.cn/mmopen/csYI6pZQtg2FVBFlL1czuMqgibwlrV56d8LiccXvnrYEaqBjxQricTicialtbzYBTFsQ8bD25yON7uoJkyficchfgUdoSHhlv0ZgQJ/0",
		  "user_id": 30,
		  "user_name": "秋泽",
		  "user_face": "http://wx.qlogo.cn/mmopen/Q3auHgzwzM7EuyG4CHbGHwXXibDjV0N2u2micSalWjlZXpTkv596dstNcDcXFxM1cZNnyppIW8XrZwBeC4J3cPew/0",
		  "is_answered": 1
		}
	  ]
    }
}
```