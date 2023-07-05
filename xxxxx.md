# 功能总体描述

1.多用户组建家庭。

2.用户可以发布任务（title，text，imgs, type，amount）

3.家庭内其他用户可以接受任务-完成任务-发布动态并绑定任务-发布人点赞-积分到账。

5.创建任务提供模板（可以选择历史任务创建同类型）

6.个人设置积分商城。他人可以通过积分商城来兑换。

7.任何操作都有日志记录，可查询。

# 表结构

## 任务

|字段|
|-----|
|id|
|user_id|
|family_id|
|create_time|
|update_time|
|deadline|
|title|
|text|
|imgs|
|amount|
|do_user|
|type|
|status|

## 日常发布

|字段|
|-----|
|id|
|mission_id|
|cycle|
|count|
|done|

## 动态

|字段|
|-----|
|id|
|user_id|
|family_id|
|create_time|
|update_time|
|text|
|imgs|
|bound_type|
|is_delete|

## 动态绑定

|字段|
|-----|
|daymic_id|
|bound_id|

##评论

|字段|
|-----|
|id|
|text|
|create_time|
|father_id|
|father_type|
|is_delete|

##点赞

|字段|
|-----|
|user_id|
|daymic_id|

##Tags

|字段|
|-----|
|id|
|create_time|
|user_id|
|tag|
|is_delete|

##Tags_daymic

|字段|
|-----|
|tag_id|
|daymic_id|

## 商品

|字段|
|-----|
|id|
|title|
|imgs|
|family_id|
|description|
|price|
|create_user|
|create_time|
|update_time|
|is_delete|

## 订单
|字段|
|-----|
|id|
|goods_id|
|to_user_id|
|create_time|
|update_time|
|status|
|order_time|
|cashing_time|

## 菜单

|字段|
|-----|
|id|
|user_id|
|title|
|text|
|amount|
|img|
|create_time|
|update_time|

## 点菜

|字段|
|-----|
|id|
|foods_id|
|create_user|
|create_time|
|date|
|dinner/launch|
|status|

## user用户表

id

phone

pwd

name

img头像

amount余额

productivity生产力

## family家庭表

id

name

create_user

productivity总生产力=完成的所有任务积分总和

## family_user家庭关系表

id

family_id

user_id

is_admin

family_name家庭中的名字

## family_invite家庭加入申请表

id

family_id

to_user_id

from_user_id

add_user_id

agree