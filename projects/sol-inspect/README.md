# sol-inspect

## 项目概述

sol-inspect 是一个面向 Solana 开发者的命令行工具（CLI），提供快速检查 Solana 账户信息的能力。支持查询账户详情、SPL Token 持仓、交易历史，并以彩色终端表格展示结果。

- **仓库地址**：https://github.com/mumuzhong3/sol-inspect
- **技术栈**：TypeScript + @solana/web3.js + @solana/spl-token
- **安装方式**：`npm install -g sol-inspect`

### 核心命令

```bash
sol-inspect account <address>   # 账户详情（SOL余额、owner、可执行性、数据大小）
sol-inspect tokens <address>    # SPL Token 持仓列表
sol-inspect txs <address>       # 交易历史（支持 --limit 和 --json）
```

### 特色

- 终端彩色美化输出（chalk）
- 支持自定义 RPC 端点
- JSON 格式导出，方便脚本集成
- 零配置开箱即用

## 联系方式

- GitHub: [mumuzhong3](https://github.com/mumuzhong3)
- Email: mumuzhong3@gmail.com

## 社区影响

- 已开源发布在 GitHub，npm 可安装
- 降低 Solana 开发者查询链上数据门槛
- 适用于日常开发调试、教学演示、链上数据分析

## 本季度阶段性进展

- 2026-07-27：完成 v1.0.0 初始版本，包含 3 个核心命令
  - `account`：账户详情查询（SOL 余额、owner、executable 状态、rent epoch）
  - `tokens`：SPL Token 持仓查询（mint 地址、余额、decimals）
  - `txs`：交易历史查询（签名、slot、block time、状态）

## 对生态价值

- 为 Solana 华语区开发者提供便捷的命令行工具
- 代码质量高（TypeScript 严格模式、完整类型定义）
- 可作为 Solana 开发者教育素材（展示 @solana/web3.js 用法）
- 计划后续支持更多 Solana 生态工具集成

## 持续建设的 commit 记录

- [v1.0.0 初始提交](https://github.com/mumuzhong3/sol-inspect/commits/main)
