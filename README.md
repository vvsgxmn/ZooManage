# 基于SpringBoot+Vue的动物园综合管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向现代动物园园区运营与游客游园服务场景的动物园综合管理系统，针对传统园区动物台账分散、饲养医疗记录滞后、游客科普获取不便及门票订单追踪困难等痛点，将动物百科科普、园区导览、在线购票、动物档案维护及饲养医疗管理整合于统一平台，构建“百科导览—在线购票—入园核销—饲养医疗—运营分析”的闭环管理体系。

系统采用 Spring Boot + Vue 3 前后端分离架构，借助 JWT 与路由守卫实现游客与管理员权限隔离；支持动物种类与场馆关联绑定、购票库存校验及订单状态流转，并搭配 ECharts 仪表盘实时呈现票务营收与园内运营态势，适合作为毕业设计、课程设计与文旅园区信息化实践参考。

## 主要功能模块

- **统一认证与权限隔离**：支持游客与管理员账号注册登录，通过 JWT 签发令牌及前端路由守卫区分公开浏览与后台管理权限
- **动物百科科普展示**：支持游客按动物种类及关键词分页检索园内动物，查看动物图文百科、习性介绍及所属场馆信息
- **园区场馆导览服务**：提供园区导览地图与场馆分布浏览，展示各场馆驻场动物概况及园区最新公告资讯详情
- **在线购票与订单流转**：支持入园门票与表演票种浏览选购、下单支付与数量校验，游客可在个人中心查询订单状态及核销记录
- **动物与分类场馆管理**：管理员可维护动物档案、图片上传、动物分类体系以及园区场馆基础信息，实现动物与场馆精准绑定
- **饲养与健康医疗台账**：支持管理员记录每日饲养喂食明细、医疗诊疗过程及疫苗接种档案，保障园内动物全周期健康可追溯
- **票务配置与订单监管**：支持后台配置门票类型、价格与库存状态，并对游客提交的购票订单进行查询、核销及状态管理
- **用户与园区公告管理**：支持管理员维护平台用户账号与个人资料，定时发布及上下线园区动态、游园须知等公告新闻
- **园区运营数据大屏**：基于 ECharts 统计动物数量分布、门票销售趋势与订单营收等核心指标，辅助园区管理人员运营决策

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3.5 + Vue Router + Pinia + Element Plus + Vite 5 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E5%8A%A8%E7%89%A9%E7%99%BE%E7%A7%91.png" alt="动物百科" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E5%85%A5%E5%9B%AD%E8%B4%AD%E7%A5%A8.png" alt="入园购票" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E5%8A%A8%E7%89%A9%E7%AE%A1%E7%90%86.png" alt="动物管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png" alt="订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/zoomanage/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
