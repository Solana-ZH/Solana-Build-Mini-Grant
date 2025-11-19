# Solar Earn 贡献说明

## 简介

	•	贡献仓库:
https://github.com/Solana-ZH/bounty-earn
	•	贡献人:
	•	GitHub: [@lvxuan149](https://github.com/lvxuan149) 、[@liushooter](https://github.com/liushooter)
	•	Telegram: [@dragon0195](https://t.me/dragon0195)￼、[@liushooter](https://t.me/liushooter)

⸻

## 贡献概述（Contribution Summary）

Solar Earn 是 面向 Solana 生态的任务赏金平台（Bounty Platform），参考 Superteam Earn 的业务逻辑，并在此基础上面向本地化与扩展性进行了完整重构。

在与 Solar 团队确认需求后，我们负责：

① 完整系统拆解设计（System Vision & Requirement Engineering）

根据 Superteam Earn 的代码结构、流程逻辑与未来扩展性，重新拆解 Solar Earn 的完整系统，包括任务系统、角色系统、支付系统、本土化系统等 12 大核心模块。

② 架构升级与全新工程化实现（Architecture & Engineering）

对 Superteam Earn 的设计进行深度复盘，重新构建更适用于 Solar 的前后端架构、模块划分、接口模型与性能优化路径。
在开发期间进行了两轮性能返工，使系统最终达到稳定、快速、本地化友好、可拓展的目标。

③ 全流程 50 天开发推进（Execution & Project Delivery）

从 09/30 至 11/30 历时 50 天，之后2025年7月至9月又花费50天完成：
	•	完整开发
	•	大量性能优化
	•	UI/UX 本地化
	•	多轮 QA 测试
	•	部署 & 交接文档
	•	国际化改写
	•	各模块安全审查
	•	与 Superteam Earn 的兼容性调优

本项目目前已经进入最后阶段，具备上线条件。

⸻

## 核心功能（Core Features）

Solar Earn 实现了一个 可全球使用、本地化优秀、支持扩展与性能优化的赏金任务平台，覆盖 12 个核心模块：

1. 任务管理系统（Bounty System）
	•	创建 / 编辑 / 发布任务
	•	多维度任务筛选
	•	滚动截止时间（Rolling Deadline）
	•	自动获取任务状态（破解 getListingStatus 超级任务流程）

2. 角色系统（Role System）
	•	Sponsor
	•	Admin
	•	User
	•	System（系统级校验、鉴权、权限控制）

3. 用户申请 & 提交系统（Submission System）
	•	任务申请
	•	任务提交
	•	评论、回复、多角色交互
	•	任务结果审核

4. 支付系统（Payment System）
	•	支持 Sponsor → User 的直接奖励
	•	支持系统自动处理任务完成流程
	•	后续可接入 on-chain 模块（预留）

5. 仪表盘系统（Dashboard）
	•	礼品卡状态
	•	任务完成度
	•	项目方管理后台
	•	多语言本地化仪表盘

6. 赞助商管理（Sponsor Management）
	•	赞助商申请与审核
	•	管理项目方任务
	•	超级管理员邀请机制（Solar Earn 新增）

7. 本地化系统（Localization）
	•	全站 i18n 重写
	•	大量中文 + 英文双语适配
	•	城市选择、新增区域功能
	•	邮件、通知全部本地化

8. 黑客松管理（Hackathon System）
	•	创建 Hackathon
	•	奖金池设定
	•	参赛管理

9. 邮件系统
	•	Resend 集成
	•	登录通知 / 状态通知 / 审核通知

10. 性能优化系统（Performance Optimization）
	•	图片优化
	•	字体优化
	•	API 调用优化
	•	JS 包体积减少
	•	缓存层设计与重用

11. 安全性（Security）
	•	API 权限控制
	•	防滥用处理
	•	安全 token
	•	服务端多层验证

12. 多端 UI/UX（UI Framework）
	•	全面替换 Solar Earn 的设计语言
	•	移动端 Banner & 交互优化
	•	新增本地化视觉内容

⸻

##  技术特性（Technical Highlights）

前端（Next.js）
	•	Next.js + TypeScript
	•	Chakra UI + Tailwind CSS
	•	Zustand、React Query
	•	React Hook Form
	•	i18next / next-i18next
	•	Framer Motion
	•	Sharp、Axios、PapaParse

后端（Next.js API / Prisma）
	•	Prisma ORM
	•	MySQL（可迁移至 TiDB、PlanetScale）
	•	Cloudinary 图像上传
	•	PostHog 数据分析
	•	Resend 邮件服务

工程化（Engineering Infrastructure）
	•	pnpm workspace
	•	GitHub Actions
	•	ESLint + Prettier
	•	CD pipeline + 部署文档
	•	Cloudflare R2 数据备份

⸻

## 项目完成状态（Completion Status）

核心功能完成度：100%
	•	任务系统
	•	支付系统
	•	角色系统
	•	本地化系统
	•	仪表盘
	•	搜索与筛选重构
	•	错误处理
	•	UI/UX + Mobile

性能优化完成度：100%
	•	首屏渲染优化
	•	资源加载优化
	•	API 调优
	•	JS load 优化

本地化完成度：100%
	•	全站中文
	•	全站英文
	•	邮件模板
	•	UI元素（按钮、Banner、图标）

文档与交接：100%
	•	部署文档
	•	维护指南
	•	服务器建议
	•	备份流程
	•	邮件系统配置
	•	数据迁移方案

⸻

## Solar Earn 生态价值（Ecosystem Value）

Solar Earn 不只是一个赏金平台，它为 Solana 中文社区 / 全球开发者社区 / 生态增长 提供了长期价值：

1. Solana 中文社区增长引擎
	•	中国区开发者可本地化参与
	•	Sponsor → Developer 的任务桥梁
	•	将更多开发者导入 Solana 生态

2. 降低进入门槛的任务经济系统
	•	用户无需 Web3 经验即可参与任务
	•	项目方能快速发放奖励
	•	促进生态项目快速冷启动

3. 多语言 + 模块化架构可扩展全球

得益于 modular 设计，平台未来可：
	•	添加更多区域语言
	•	扩展更多技能标签
	•	接入多链或 Solana 原生支付模块
	•	扩展为 AI 任务平台、教育任务平台

4. 支持 Solar 生态长期增长

Solar Earn 为 Solar ZH / Solana 开发者社区提供基础设施：
	•	任务激励
	•	内容激励
	•	技术推广
	•	黑客松平台
	•	教育平台
	•	开发者社区的经济循环

5. 一个可复用的 Bounty Infra（赏金基础设施）

未来可快速被复制到：
	•	教育平台
	•	DAO 激励系统
	•	AI 任务平台
	•	Web3 社区活动系统
	•	Developer Relations 体系

⸻

## 总结

Solar Earn 是一个从 0 到 1 复刻 + 本地化 + 重构 + 深度优化的完整系统工程。
它已经实现：
	•	更好的性能
	•	更清晰的架构
	•	更强的本地化能力
	•	更适合 Solana 中文社区的功能设计

并且通过大量优化、返工、测试，使它成为 稳定、可上线、可维护、可扩展的 Solana 华语区生态基础设施。

