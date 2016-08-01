Welcome to the 7dyk-api wiki!








//teacher 排序


访问：/admin/v1/teachers?number=5&&page=1&&field=answer_income&&order=desc&&searchfield=prize&&search=0.5

number:每页显示老师数目
page:显示页数
order:升降序
field: 排序方式
听众数目： 'listener_number'     =>'listennum',
问题价格： 'question_prize'      =>'prize',
回答题数： 'answer_number'       =>'answernum',
答题收入： 'answer_income'       =>'income'

searchfield：搜索范围，输入和filed结果一致
search：输入数值，搜索返回小于该数值结果的