# Deskgram 2 神经聊天

神经聊天是 Deskgram 2 中用于 Telegram 群聊和聊天场景的 AI 回复模块。它帮助你根据触发词、条件和上下文自动回应讨论，而不是靠人工持续盯着聊天流。

[Deskgram 2 中文总览](https://github.com/Deskgram-2/deskgram-2-telegram-automation-zh) | [官网](https://deskgram2.com/) | [Telegram Bot](https://t.me/DG2welcomebot) | [Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fneurochatting&lang=cn)

## 交互式 Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fneurochatting&lang=cn)

在浏览器中体验这个模块: [打开 Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fneurochatting&lang=cn)

如果你想先判断触发逻辑和 AI 回复区块是否符合当前场景，可以先打开 web preview，在浏览器里看清聊天路线，再决定是否继续安装和部署。

## 界面重点

### 主工作区

![神经聊天主界面](assets/screenshots/neuro-chatting__main__zh.png)

### 触发器

![触发器](assets/screenshots/neuro-chatting__triggers__zh.png)

### AI 设置

![AI 设置](assets/screenshots/neuro-chatting__ai-settings__zh.png)

### 自动回复层

![自动回复层](assets/screenshots/neuro-chatting__autoresponder__zh.png)

## 模块简介

| 参数 | 内容 |
|---|---|
| 核心任务 | 在 Telegram 群聊和聊天流中进行 AI 回复 |
| 工作模式 | 回复所有消息，或只回复符合条件的触发消息 |
| 关键模块 | 聊天来源、触发词、AI 设置、回复规则、自动回复层 |
| 适用场景 | 社群活跃、讨论参与、预热、可控式聊天互动 |
| 关联模块 | 神经评论、自动回复、神经私信 |

## 模块能力

- 在 Telegram 群聊和聊天中自动回复；
- 只响应符合条件的触发消息，而不是对所有内容都出手；
- 用 AI 生成更自然的回复；
- 把触发规则、账号节奏和过滤逻辑放在一条线路里；
- 接入额外的回复规则和排除条件；
- 在无需人工持续值守的情况下维持讨论活跃度；
- 与任务、账号、代理和设置层形成完整协作链路。

## 快速开始

1. 选择聊天来源和工作模式。
2. 配置触发词、关键词或回应条件。
3. 设置 AI 提供方、语气和生成参数。
4. 添加账号限速、延迟和排除规则。
5. 启动任务并在任务层追踪运行状态。

## 适合在什么情况下使用

- 当你需要在群聊里建立持续回应层时；
- 当团队希望增加活跃度，但不想人工全天盯聊天；
- 当只有相关消息才值得回复时；
- 当聊天互动本身就是更大增长或社群运营路线的一部分时。

## 前后适合接哪些模块

- [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh)，如果你同时要在评论区做 AI 互动；
- [自动回复](https://github.com/Deskgram-2/telegram-autoresponder-deskgram-zh)，如果私聊回复也要被后台承接；
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh)，如果聊天流量要分配给不同账号组；
- [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh)，如果更重的互动流依赖稳定基础设施；
- [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh)，如果要共享 AI 与系统参数；
- [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)，如果多个聊天 сценарий 同时并行。

## 该选哪个：神经聊天还是自动回复

| 如果你的目标是 | 更适合哪个 |
|---|---|
| 在群组和聊天讨论里实时回应 | [神经聊天](https://github.com/Deskgram-2/telegram-neuro-chatting-deskgram-zh) |
| 在私聊里维持后台回复层 | [自动回复](https://github.com/Deskgram-2/telegram-autoresponder-deskgram-zh) |
| 建立一条更完整的 AI 沟通路线 | 两个模块一起用 |
| 把评论区 AI 和聊天区 AI 联动起来 | 神经聊天 + [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh) |

## 场景 FAQ

### 可以先看界面再决定是否安装吗？

可以。README 里的 web preview 链接能让你先在浏览器里检查触发区块、AI 设置和聊天逻辑，再决定是否继续安装。

### 我必须对群里每一条消息都回复吗？

不需要。这个模块的核心优势之一就是触发式逻辑，你可以只处理关键词、条件或更窄的场景。

### 神经聊天什么时候比普通自动回复更合适？

当工作重点在群组讨论、聊天上下文和触发式实时回应时，它会更合适。尤其适合“讨论流”而不是单纯的私聊承接。

### 启动前最该准备什么？

先准备聊天来源、触发逻辑、AI 语气和账号限速。这几项清楚以后，启动会更稳，也更容易控节奏。

## 相关仓库

- [Deskgram 2 中文总览](https://github.com/Deskgram-2/deskgram-2-telegram-automation-zh)
- [神经评论](https://github.com/Deskgram-2/telegram-neuro-commenting-deskgram-zh)
- [自动回复](https://github.com/Deskgram-2/telegram-autoresponder-deskgram-zh)
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh)
- [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh)
- [设置](https://github.com/Deskgram-2/telegram-automation-settings-deskgram-zh)
- [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)

## 有用链接

- [Deskgram 2 官网](https://deskgram2.com/)
- [Deskgram 2 Telegram Bot](https://t.me/DG2welcomebot)
- [打开神经聊天 Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fneurochatting&lang=cn)

