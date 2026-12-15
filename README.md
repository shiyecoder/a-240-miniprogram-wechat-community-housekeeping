# 基于SpringBoot+微信小程序的社区家政服务平台的设计与实现

**项目编号** `A-240`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-240，基于SpringBoot+微信小程序的社区家政服务平台的设计与实现」。具体材料以回复为准。

## 项目简介

随着城市社区居民生活节奏加快，老龄化程度持续加深，居民对保洁、养老陪护、家庭维修等家政服务的需求显著增长。传统家政服务存在信息不对称、人员资质难核验、服务过程缺监管、纠纷处理无依据等问题。本平台依托微信小程序"轻量化、即用即走"的特点，面向社区场景搭建一套连接"居民—家政人员—社区管理员"三方的家政服务平台，实现服务在线预约、人员合规承接、社区统一监管的闭环。

为社区居民提供便捷、可靠的家政服务在线预约与全过程查看渠道。

为社区管理员提供资质审核、服务监管、纠纷处理的统一管控入口，保障平台服务质量。

形成"预约—承接—服务—评价—监管"的完整业务闭环。

#### 适用角色

- **居民端用户**　社区内有家政服务需求的住户。
- **家政人员**　提供保洁、养老陪护、家庭维修等服务的从业人员。
- **社区管理员**　负责本社区家政服务平台运营与监管的工作人员。

#### 核心功能

**服务预约模块**

- **功能描述**　居民可浏览家政服务分类、查看人员资质、按条件筛选并完成在线下单。
- **输入项**　服务分类、服务时间、服务地址（社区+楼栋）、备注信息。
- **输出项**　订单编号、订单状态、推送给匹配人员的接单通知。

- **功能描述**　居民实时跟踪订单进展，及时获取服务提醒。

- **功能描述**　服务完成后对家政人员进行评价，对服务问题进行反馈。

- **业务规则**　仅资质审核通过的人员才能在订单池中被推送订单。

**服务监管模块**

- **超期未服务**　当前时间已超过约定服务时间 30 分钟，订单仍为"已接单"状态。
- **反馈异常**　居民提交服务问题反馈但订单尚未结案。

- **小程序 + Web 双形态**　面向 C 端用户（居民/家政人员）使用微信原生小程序，面向 B 端用户（社区管理员）使用 Vue3 后台管理系统。

- **字体**　管理后台使用 PingFang SC, Microsoft YaHei, sans-serif。小程序使用系统默认字体。

下方 6 个 ECharts 图表（两行三列）：订单状态分布饼图、订单趋势折线图、服务分类柱状图、月度收入折线图、星级分布柱状图、资质审核状态饼图。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **后台菜单权限**　通过 t_role、t_menu、t_role_menu 三表实现 RBAC，登录时根据 roleId 动态加载菜单树和可访问 path 列表。

- **统一统计接口**　DashboardController.stats() 一次返回所有看板数据，减少前端请求次数。

- **小程序按需注册**　app.json 仅注册业务页面。utils/auth.js 兜底处理 storage 偶发为空的情况，避免误跳登录。

#### 业务流程与规则

每一次状态流转都对应一个独立的 PUT 接口（/accept、/reject、/start、/finish、/cancel），并在状态变化时通过 MessageMapper.insert(...) 写入消息表，触发居民端/家政端消息中心通知。

## 界面截图

[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/01.jpg)
[![登录页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/02.jpg)

[![居民端首页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/03.jpg)
[![订单创建页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/04.jpg)

[![订单详情与状态流转截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/05.jpg)
[![评价管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/06.jpg)

[![家政人员待接单池截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/07.jpg)
[![管理后台数据看板截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/08.jpg)

[![资质审核与角色分配截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/09.jpg)
[![订单监管页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-240/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-240」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
