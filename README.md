# 基于SpringBoot+Vue的宠物用品在线订购系统的设计与实现

**项目编号** `A-118`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-118，基于SpringBoot+Vue的宠物用品在线订购系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统为宠物用品在线订购平台，采用 B/S 架构 + 前后端分离 设计模式，面向 用户（买家） 和 商户（卖家） 两大核心角色，实现宠物用品的在线浏览、选购、下单及商品管理等全流程功能。

为管理员提供商家、商品、用户、订单、菜单、轮播图等后台管理能力，保证基础数据可维护、业务记录可追溯。

以 14 张数据表承载业务实体，保证t_admin、t_user、t_merchant、t_goods之间的关联关系在数据库层面有明确约束。

#### 适用角色

- 论文原文数据库设计中已有管理员实体（管理员编号、账号、密码、创建时间），但未展开功能设计。新增管理员端，实现系统的后台管理。
- **管理员登录**　管理员通过账号+密码登录后台管理系统，无需注册（系统内置管理员账号）。
- **商户审核管理**　查看待审核商户列表，进行审核通过/驳回操作。查看所有商户列表，可禁用/启用商户账号。
- **数据统计看板**　首页展示系统核心数据：用户总数、商户总数、商品总数、订单总数、今日新增数据等。

#### 核心功能

**登录/注册模块**

- **用户注册**　支持通过手机号/账号 + 密码 + 验证码完成注册。系统验证信息合法性（非空、格式校验）。注册成功后自动登录并跳转首页。
- **商户注册**　支持通过营业执照、手机号等信息完成注册。注册后审核状态默认为 0（未审核），需系统审核通过后方可登录。
- **商户审核**　系统审核商户注册信息，审核通过后将审核状态修改为 1（已审核）。未通过审核的商户无法进行任何操作。
- **商户登录**　根据商户账号查询数据库，验证密码匹配且审核状态为 1（已审核）后方可登录。生成登录令牌。

- **商品分类展示**　支持按分类（宠物食品、宠物玩具、宠物洗护用品等）展示商品列表。通过 Menu 组件实现分类导航栏。Card 组件渲染商品列表，显示名称、价格、图片、库存等。

- **订单记录查看**　在"我的订单"标签下查看历史订单记录。显示订单号、商品名称、下单时间、订单金额等信息。

**商品管理模块**

- **添加商品**　支持添加宠物用品信息（名称、价格、规格、库存、图片、分类等）。系统校验信息合法性（非空、库存为正、图片格式正确）。商品关联对应商户 ID。
- **修改商品**　根据商品 ID 查询商品，验证商户是否为商品发布者（权限隔离），验证通过后更新商品信息。支持批量修改库存和价格。

论文结论中明确指出"商品搜索功能仅支持基础关键词查询"，现补充完善。

- **查看评价**　在商品详情页展示该商品的所有用户评价列表，显示评分、评价内容、评价时间、评价用户。

原系统订单功能较为简单（仅创建和查看），现增强订单全流程管理。

#### 系统设计

**系统架构（三层）**

- **前端展示层**　Vue 框架 + Element UI，分用户端和商户端两个子模块。
- **后端业务逻辑层**　Java + SpringBoot，按功能划分为用户模块、商户模块、商品模块、购物车模块，提供 RESTful API。
- **数据持久层**　MySQL 数据库，通过 MyBatis 框架进行数据交互。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/01.jpg)
[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/02.jpg)

[![演示视频 00:16](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/03.jpg)
[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/04.jpg)

[![演示视频 00:32](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/05.jpg)
[![演示视频 00:35](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/06.jpg)

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-118/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-118」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
