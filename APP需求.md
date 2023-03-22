# 功能总体描述

1.多用户组建家庭。

2.用户可以发布任务（title，text，type，amount）

3.家庭内其他用户可以接受任务-完成任务-发布人确认（手动输入完成比例，默认100%）-积分到账。

4.对奖励发放比例不满意，可以有投诉通道。

5.创建任务提供模板（可以选择历史任务创建同类型）

6.个人设置积分商城。他人可以通过积分商城来兑换。

7.任何操作都有日志记录，可查询。

8.做饭内容单独列出，每天点菜。先投票，谁做饭（做、不做）。都不做饭就本次作废。都做饭就随机一人。菜单显示当前人会做的菜单。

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

## 4：商城页面

积分商城（兑换内容-金额-详细描述）

兑换 - 二次确认 - 成功

## 5：个人页面

个人信息设置（姓名-头像）

未处理订单 - 已处理 - 我的兑换

个人商店列表

# 数据库设计

## user用户表

id

phone

pwd

name

img头像

amount余额

## family家庭表

id

name

productivity总生产力=完成的所有任务积分总和

## family_user家庭关系表

id

family_id

user_id

is_admin

type家庭角色

## mission全部任务表

id

title

description

amount奖励

family_id

create_user

count当前可接受的次数

max最大次数

deadline时间戳

is_delete

## doing_mission已接受任务

id

mission_id

user_id执行人

done_time完成时间

done_evidence完成举证

done_imgs照片举证

done_score完成得分（1-5分，发布人对执行结果打分）

done_comment对完成结果评论

comment_time打分时间

feedback_score反馈等级（1-5分，执行人对结果满意程度）

feedback执行人反馈

feedback_time反馈时间

## daily_mission日常任务刷新表

mission_id

start_time开始时间

cycle刷新周期(天)

open是否开启

is_delete

## goods商品表

id

title

family_id

description

amount价格

create_user

## history历史记录表

id

time

description

user_id

family_id

link_id可以连接到哪个id

link_type连接类型（任务/商品/订单）

## image图片表

id

path

name

## orders订单表

id

user_id

goods_id

order_time下单时间

cashing_time兑现时间

cashing_evidence兑现举证

cashing_imgs照片

level服务评价等级

comment评论

is_delete