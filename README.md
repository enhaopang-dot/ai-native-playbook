# AI Native Playbook · 一个人的 CEO Agent 体系

> 五个分析 Agent 各自判断自己的业务线，一个 CEO Agent 汇总裁决，人只处理三类升级。这是这套体系的设计文档与运行记录。

**关键词**：AI Native · CEO Agent · 多 Agent 协作 · 一人公司 · Agent 编排 · AI 中台 · 决策分级 · 进化回路 · multi-agent · agent orchestration · solo company · Claude Code

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-v0.1.0-blueviolet.svg)

![体系结构](docs/architecture.svg)

> 示意图：采集 → 五路分析 → CEO 裁决 → 人只处理三类；每天 19:00 跑一次进化回路。

## 这是什么

2026-10-22 起在一人公司里真实运行的 AI Native 运营体系。五个 Agent 每天处理消息、录音和平台数据，各自调模型给出结论、依据、建议和置信度；CEO Agent 汇总成待办；人只拍板升级上来的事。

不是演示 demo，也不是教程转述。这里写的是设计判断、硬规则和踩过的坑。

## 一句话结构

采集 → 五个 Agent 各自用模型分析 → CEO 汇总裁决 → 只有三类事升级给人。

## 它解决什么问题

- 面板摆满数字，判断还得人做：每个 Agent 先出自己的判断，人只看结论和理由。
- 五个模块各说各话：CEO Agent 合并重复、降级、定优先级，裁决留理由。
- 自动化不敢放权：只有三类事升级给人，自动动作留痕、可撤。
- 系统上线后不进化：每天 19:00 出进化建议，落台账、带验收。

## 它不做什么

- 不提供中台源码（含真实业务数据，代码不公开）
- 不是开箱即用的框架，没有安装包
- 不保证套在任何业务上都成立；先做数据源盘点（见 05）

## 文档

| 文档 | 内容 |
|---|---|
| [01 五张卡](docs/01-五张卡.md) | 五个 Agent 各管什么、判断什么、输出什么 |
| [02 四层架构](docs/02-四层架构.md) | 采集 / 分析 / 裁决 / 人工四层与硬规则 |
| [03 三类升级](docs/03-三类升级与决策分级.md) | 什么必须人拍板，自动动作如何留痕 |
| [04 进化回路](docs/04-每日进化回路.md) | 每天 19:00 的八维体检与台账 |
| [05 数据源盘点](docs/05-数据源盘点.md) | 没有可编程数据源的模块，搭了是空壳 |
| [06 落地路线](docs/06-从零落地路线.md) | 四步走，每步带验收 |
| [07 踩过的坑](docs/07-踩过的坑.md) | 阈值沉掉重要会话、模型挂了不能把面板搞空等 |

## 相关仓库

这套体系里可独立拆出来的工具，都已经开源：

- [roundtable](https://github.com/enhaopang-dot/roundtable)：多人多 Agent 圆桌讨论
- [wechat-decrypt](https://github.com/enhaopang-dot/wechat-decrypt)：微信本地数据解密与导出
- [wechat-realtime-monitor](https://github.com/enhaopang-dot/wechat-realtime-monitor)：本机实时消息监控
- [wechat-extraction](https://github.com/enhaopang-dot/wechat-extraction)：聊天记录结构化分析
- [claude-code-toolbox](https://github.com/enhaopang-dot/claude-code-toolbox)：上下文预算 / 出站扫描 / AI 味检测
- [ecommerce-automation](https://github.com/enhaopang-dot/ecommerce-automation)：电商平台取数总台
- 更多见 [enhaopang-dot](https://github.com/enhaopang-dot?tab=repositories)

## 授权

MIT License。文档可自由引用与改写，注明来源即可。

## 联系

想把这套结构搬进自己的业务，加微信：**enhaopang**

添加时请备注：GitHub-ai-native-playbook

> 不提供免费技术支持；定制与落地走微信沟通。

## 如果你也想搭一套

先回答三个问题再动手：

1. 你的业务里有哪些**可编程的数据源**（消息、录音、平台后台、财务表）？
2. 哪一条线的判断最重复、最耗人？从那一条开始试点。
3. 哪些事**永远不能让机器定**？先把升级规则写死。

三个问题答不上来，先别搭系统，先把流程写清楚。
