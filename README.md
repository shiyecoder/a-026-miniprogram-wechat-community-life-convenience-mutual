# 基于Flask+微信小程序的社区生活便民互助平台设计与实现

**项目编号** `A-026`  
**技术栈** Flask

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-026，基于Flask+微信小程序的社区生活便民互助平台设计与实现」。具体材料以回复为准。

## 项目简介

本项目旨在构建一个基于微信小程序的社区生活便民互助平台，解决社区邻里沟通少、便民服务获取难等问题。平台采用微信原生小程序 + Python后端(Flask) + MySQL数据库 + Vue3管理后台的技术架构。

为管理员提供分类、Help、用户、商家、角色、认证等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　后台管理系统用户，负责平台内容审核、用户管理、数据统计等。
- **居民**　小程序普通用户，可发布求助、浏览资讯、评价服务。
- **志愿者**　小程序用户，可接单响应互助请求，提供帮扶服务。
- **商家**　小程序用户，可发布商品/优惠信息，提供便民服务。
- 分配菜单时隐藏"菜单管理"选项。

#### 核心功能

**用户注册与登录**

- **小程序端**　微信授权一键登录，首次登录需完善基本信息。
- **后台管理端**　管理员账号密码登录/注册。
- **支持身份选择**　居民/志愿者/商家。

**个人信息管理**

查看/编辑个人资料（昵称、手机号、地址、简介等）。上传/更换头像（头像同步显示在右上角）。

**求助信息发布**

支持分类选择（物品借用、技能帮扶、家政服务、代买代办等）。填写求助详情（标题、描述、地点、期望时间、是否有偿等）。

志愿者浏览可接单的求助信息。

- **求助状态流转**　待接单 → 已接单 → 进行中 → 已完成。

互助信息列表（分页、搜索、筛选）。

小程序端用户浏览公告列表。

分类管理（家政、维修、教育、医疗等）。

公告管理（发布、编辑、删除、分页）。

- **订单状态流转**　待确认 → 进行中 → 待评价 → 已完成。

隐藏菜单管理中的"菜单管理"选项。

根据当前登录角色动态加载菜单。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（SQLAlchemy Pool），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

## 界面截图

[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/01.jpg)
[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/02.jpg)

[![演示视频 00:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/03.jpg)
[![演示视频 00:39](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/04.jpg)

[![演示视频 01:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/05.jpg)
[![演示视频 01:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/06.jpg)

[![演示视频 01:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/07.jpg)
[![演示视频 01:57](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-026/08.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-026」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
