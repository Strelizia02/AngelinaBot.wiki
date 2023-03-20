# 功能总体描述

1.多用户组建家庭。

2.用户可以发布任务（title，text，type，amount）

3.家庭内其他用户可以接受任务-完成任务-发布人确认（手动输入完成比例，默认100%）-积分到账。

4.对奖励发放比例不满意，可以有投诉通道。

5.创建任务提供模板（可以选择历史任务创建同类型）

6.个人设置积分商城。他人可以通过积分商城来兑换。

7.任何操作都有日志记录，可查询。

# 页面描述

## 1：登录页面

登录

注册

## 2：家庭页面

家庭创建/加入

家庭日常任务设置

家庭管理员设置（能增加成员、设置成员角色、日常任务）

家庭成员列表

操作记录（简单筛选）

## 3：任务页面

日常任务-悬赏任务-我的提交-我的审批

选择任务-上传照片-点击提交

选择任务-完成情况-审批

选择任务-审批结果-评价

## 4：商城页面、

积分商城（兑换内容-金额-详细描述）

兑换 - 二次确认 - 成功

## 5：个人页面

个人信息设置（姓名-头像）

未处理订单 - 已处理 - 我的兑换

个人商店列表

# 数据库设计

## user

id

phone

pwd

name

amount

## mission

id

title

description

amount

create_user

## goods

id

title

description

amount

create_user

## history

id

time

description

link_id

link_type

## user_comment

id

from_user

to_user

level

comment
