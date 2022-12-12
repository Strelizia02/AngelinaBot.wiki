# 静态配置html

## 项目概述

主要是因为配置文件过于复杂，需要自动生成配置文件，需要支持现有配置文件导入，和导出配置文件。

### 导入功能

这个不多说，就读取配置文件，然后把里面的内容解析到网页上。

### 导出功能

[配置文件参考](https://github.com/Strelizia02/AngelinaBot/blob/dev/src/main/resources/application.yml)以下为全部的配置项

#### 端口配置：

必填

默认为8086

#### Spring配置：

不允许修改，必填

#### 超级管理员: 

非必填

#### QQ账号列表：

非必填

采用弹窗的方式，填写【账号】【密码】，并且通过下拉框选择【登录协议】(IPAD(推荐) ANDROID_PAD ANDROID_PHONE MACOS(推荐) ANDROID_WATCH（不可用))

#### QQ频道账号：

同QQ账号列表

#### 定时任务：

必填

参考cron表达式生成器，Spring的cron有特殊性，需要特殊对待，我的建议是只给下拉框选择时分秒就行，当然能够多功能的生成cron是更好的

#### 百度配置

非必填

提供一个注册的流程教学(已有Word文档)

#### openAi

非必填

# 中心仓主页