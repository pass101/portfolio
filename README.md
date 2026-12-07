# 郭金鑫 · 开发作品集

本科区块链工程在读，大专阶段学习电子信息工程技术。这里整理全栈开发、原生微信小程序及 AI 任务评审实践，展示实际程序、运行方法与可核查的测试依据。

**当前关注：计算机类大模型评测、前端与全栈应用的功能验证。**

## 项目入口

| 项目 | 主要内容 | 源码与说明 | 验证入口 |
| --- | --- | --- | --- |
| 牛奶溯源系统 | Spring Boot、Vue 3、MySQL、FISCO BCOS；批次业务、公开查询、召回与事件摘要核验 | [查看项目](https://github.com/pass101/milk-trace-system) | [运行与测试范围](https://github.com/pass101/milk-trace-system/blob/main/docs/testing.md) |
| 校园集微信小程序 | JavaScript、WXML、WXSS；校园资讯、图书、影音、本地日程与异常反馈 | [查看项目](https://github.com/pass101/campus-miniapp) | [测试记录](https://github.com/pass101/campus-miniapp/blob/main/docs/testing.md) |
| Verdict AI 任务工作台 | Node.js；本地任务队列、Codex/DeepSeek/API 接入、A/B 结果快照、GSB 依据与导出 | [查看项目](https://github.com/pass101/ai-task-workbench) | [验证与限制](https://github.com/pass101/ai-task-workbench/blob/main/docs/testing.md) |

## 我希望展示的能力

- **工程落地**：前后端结构、依赖与配置说明、启动步骤、接口和状态处理。
- **测试与问题定位**：主流程、重复操作、异常与边界条件，记录预期和实际结果。
- **书面表达**：把判断落实到页面、元素、操作步骤和证据，而不只给“好/不好”的结论。
- **AI 辅助开发**：使用 Codex 辅助实现、调试与文档整理；生成结果仍需运行与核验。

## 页面预览

### 牛奶溯源系统

下图为原项目历史浏览器验收截图，使用演示数据；不是本次公开副本的新一轮数据库/区块链验收。

![牛奶溯源系统历史质检页面](https://raw.githubusercontent.com/pass101/milk-trace-system/main/docs/screenshots/inspection-released.png)

### 校园集微信小程序

下图为原课程项目保留的历史游客界面，不代表已发布到微信线上。

<img src="https://raw.githubusercontent.com/pass101/campus-miniapp/main/docs/screenshots/profile-guest-historical.png" alt="校园小程序历史游客个人中心" width="300">

### Verdict AI 任务工作台

新制作的本地全栈项目，支持人工导入、真实模型接入、任务取消与评审导出。默认手动模式；支持 DeepSeek 专用配置，模型调用需使用自己的本地配置。界面、配置与验证步骤见项目仓库。

## 已有核验记录

整理日期：2026-12-07。具体命令、环境、历史记录与未覆盖项以各仓库测试文档为准。

| 项目 | 本次已完成 | 不外推的范围 |
| --- | --- | --- |
| 牛奶溯源系统 | 65 项默认后端测试通过 | 不等于本轮重测数据库、真实链、浏览器或生产环境 |
| 校园小程序 | 81 项 Node 测试通过；JS/JSON 检查；WXML/WXSS 原生编译 | 不等于微信真机、真实账号、远端媒体完整验收 |
| AI 任务工作台 | 39 项自动测试通过；最小真实 Codex / DeepSeek 文本调用；HTTP 任务与结果核验 | 不等于完整复杂任务、所有模型或严格随机盲评验证 |

## 开发与公开范围

这些是学习与实践项目，包含 AI 编程辅助，不将其表述为已有商业大模型评测工作经历。仓库提供源码、示例配置、必要资源和精选验证材料；运行数据、登录文件、私有配置和个人简历不随源码发布。

本汇总页作为项目导航；在线体验只在有实际部署并确认可访问后另行添加，源码链接不等同于在线演示。
