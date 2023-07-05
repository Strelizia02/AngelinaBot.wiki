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
|bund_id|
|bund_type|
|is_delete|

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

## 订单
|字段|
|-----|
|id|
|goods_id|
|to_user_id|
|status|
|order_time|
|cashing_time|