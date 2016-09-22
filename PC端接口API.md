# 目录
* [获取问题列表](#获取问题列表)
* [修改问题](#修改问题)
* [用户](#用户)
  * [获取用户列表](#获取用户列表)
  * [用户详情](#用户详情)
* [导师](#导师)
  * [获取导师列表](#获取导师列表)
  * [修改导师](#修改导师)
  * [删除导师](#删除导师)
* [登录](#登录)
* [刷新验证码](#刷新验证码)
* [历史记录](#历史记录)
* [热门关键字](#热门关键字)
  * [热门关键字列表](#热门关键字列表)
  * [添加热门关键字](#添加热门关键字)
  * [修改热门关键字](#修改热门关键字)
  * [删除热门关键字](#删除热门关键字)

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
### 请求示例
admin/v1/question?page=1&number=1&is_answered=true&field=question_id&order=asc
### 结果示例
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





```
------
## 用户
## 获取用户列表
GET ``admin/v1/user``
### 参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
page | true | int | 起始页 |
number| true | int | 每页包含的数目 |
search | false | String | 搜索的内容（对用户昵称搜索）
### 请求示例
admin/v1/teachers?number=1&page=1&search=秋
------
## 用户详情
```
GET admin/v1/user/userInfo
```
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
id | true | int | 用户id |
## 导师
## 获取导师列表
GET ``admin/v1/teachers``
### 参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
page | true | int | 起始页 |
number| true | int | 每页包含的数目 |
field | false | String | 与sort同时使用，排序名称，可选项：listener_number、 question_prize、answer_number、answer_income、teacher_id、answer_number_virtual、question_prize_virtual、question_prize
sort | false | String | 与field同时使用，升序（“asc”）、降续（‘desc’）
search | false | String | 搜索的内容（对导师姓名进行搜索）
### 请求示例
admin/v1/teachers?number=1&&page=1&&field=listener_number&&order=asc&&search=秋泽
### 结果示例
```
{
     "errCode":0,
     "msg":"ok",
      "data":{"page":1,
              "number":1,
              "total":1,
              "datas"：[
                 {
                     "listener_number":17,
                     "question_prize":0,
                     "answer_number":11,
                     "answer_income":197,
                     "teacher_id":24,
                     "answer_number_virtual":0,
                     "listen_number_virtual":0,
                     "question_prize_virtual":0,
                     "teacher_wechat":"秋泽",
                     "teacher_company":"北京邮电大学"
                 }
              ]
          }
}


## 修改导师
```
POST admin/v1/teachers/teacherModify
```
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
teacher_id | true | int | 导师Id |
listen_number_virtual | false | int | 偷听数虚拟 |
question_prize_virtual | false | int | 导师问题价格（身价）|
answer_number_virtual | false | int | 回答数 虚拟 |
order | false | int | 顺序 |
------
## 删除导师
```
POST admin/v1/teachers/deleteTeacher
```
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
id | true | int | user_id |

##登录
```
POST admin/v1/login/
```
###参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
username | true | string | 用户名 |
password | true | string | 密码，需要password = md5(password) |
captcha | true | string | 验证码 |
------
##刷新请求验证码
GET admin/v1/login/code
```
<img src="admin/v1/login/code" alt="" onclick="this.src='admin/v1/login/code?'+Math.random()">

```
------
##历史记录
```
GET admin/v1/history
```
###参数
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
page | true | int | 起始页 |
number| true | int | 每页包含的数目 |
user_id | false | int | 用户id， 设置了该参数查询该用户的历史关键字，否则查询所有用户的关键字 |
------
### 返回结果
> ``deleted_at`` 如果有值，则是已经被用户删除的

```
{
  "errCode": 0,
  "msg": "ok",
  "data": {
    "total": 3,
    "histories": [
      {
        "id": 30,
        "user_id": 33,
        "search": "问题",
        "created_at": "2016-08-22 15:01:48",
        "updated_at": "2016-08-22 15:02:54",
        "deleted_at": "2016-08-22 15:02:54"
      },
      {
        "id": 31,
        "user_id": 33,
        "search": "哈哈哈",
        "created_at": "2016-08-22 15:02:30",
        "updated_at": "2016-08-22 15:02:30",
        "deleted_at": null
      }
    ],
    "page": 1,
    "number": 2
  }
}
```
------
## 热门关键字
## 热门关键字列表
```
GET admin/v1/hot
```
### 参数
无

## 增加热门关键字
```
POST admin/v1/hot/add
```
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
category | true | int| 类别 1热点问题 2导师 |
search| true | string | 关键字 |

## 修改热门关键字
```
POST admin/v1/hot/update
```
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
id | true | int | 主键id | 
category | true | int| 类别 1热点问题 2导师 |
search| true | string | 关键字 |

## 删除热门关键字
```
POST admin/v1/hot/delete
```
名称 | 必选 | 类型 | 说明|
---- |---- | ---- | ----|
id | true | int | 主键id | 