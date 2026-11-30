# Notion Personal Agent Brain Skill

参考开源智能体 **Hermes Agent** 的定长分层记忆（Bounded Memory）思路与知识库分层编译契约，在 Notion 中为多个个人智能体（Personal Agent，如 Grok Bot、Muse、Dot、小豆，以及支持 Notion MCP 的本地智能体）搭建并运行一套**跨平台共用的个人知识库与 Bot 分身系统**。

解决的核心问题：
1. **换工具 / 切账号失忆**：前一个账号额度用完切到下一个号，或换用新的个人 Agent 时，无需重复交代个人背景、习惯与未完进度。
2. **流水账烧穿上下文**：借鉴 Hermes 的定长热区与「增 / 替 / 删」原地演进规则，单角色热记忆控制在 1500 字以内，历史归档默认折叠跳过。
3. **日周报一锅粥难检索**：默认预置 **0 号「知识库运维管家 Bot」**，统一采用**「6 大固定分类桶 + 原始日记只读不改 + 周报横向编译挂原日记链接溯源 + 一对一向上分发」**，拒绝每次瞎编分类名，支持在数据库表头按类别一键筛选。
4. **Bot 与单一平台解耦**：按专项 Bot 存储「角色设定（Soul）+ 定长热记忆 + 挂载 Skill」，在任意外部 Agent 中读取对应页面即可直接代入该分身工作。

---

## 让智能体直接搭建

确保你的智能体已连接你自己的 **Notion**（内置 Notion 连接器或官方 Notion MCP），把下面这句话发给它即可：

> 请读取 https://github.com/c2bjjn6xg7-collab/notion-personal-agent-brain 中的 `notion-personal-agent-brain/SKILL.md` 及 `references/templates.md`，在我的 Notion 里初始化搭建「个人知识库（三大模块 + 六桶分类日周报 + 0号运维管家）」。

- **云端个人 Agent（Grok Bot、Muse、Dot、小豆等）**：直接发仓库链接，或把 `notion-personal-agent-brain/SKILL.md` 与 `references/templates.md` 的文本贴给它执行。
- **支持本地 Skill 目录的智能体（Claude Code、Codex、Kimi Code 等）**：可将内层 `notion-personal-agent-brain/` 目录放入对应的 skills 目录中长期复用。

---

## 架构概览（三大模块 + 六桶分类编译 + 0 号运维引擎）

```text
🧠 个人知识库（第二大脑）
├── 模块一｜我是谁（全局画像）
│   ├── 👤 自我介绍（顶部 300 字置顶速读块 + 折叠详表）
│   └── 📌 偏好与工作方式（沟通风格、授权红线、多号分记规则）
│
├── 模块二｜我聊过什么（六桶分类日记 → 周报溯源编译 → 一对一沉淀）
│   ├── ⚙️ 运转引擎：0 号「知识库运维管家 Bot」（每日 23:00 按桶归档 + 周日 21:00 编译分发）
│   ├── 📓 日记库（原始记录只读层：勾选来源账号 + 内容分类，顶部留未完接力 + 6 桶分块）
│   ├── 📊 周记库（知识编译回链层：横向合并同类进展，每条结论必挂原日记链接溯源）
│   └── 🗂️ 六桶一对一承接页：收集箱与外部收藏 / 核验归档 / 工具与Skill资源 / 内容作品 / 我的项目
│
└── 模块三｜我的 Bot 分身库（设定 + 定长记忆 + Skill）
    ├── 🤖 Bot 上下文（数据库：每个专项 Bot 共用一行，含 0.设定 / 1~3.定长记忆 / 4.Skill）
    └── 📋 外部助手接入与召唤指令（可复制的跨平台读写协议与一句话召唤口令）
```

---

## 日常跨平台召唤分身示例

当你在 Notion 的 `Bot 上下文` 库中存好了某个专项 Bot（例如「社媒发文管家」或「资料核验官」），切换到任意新平台或新模型开空白对话时，只需发送：

> 你现在是我的「社媒发文管家」，请先读取 Notion 中对应 Bot 页面的 0～4 节（角色设定、定长热记忆与挂载 Skill）以及「自我介绍」置顶块，对齐后再帮我处理接下来的任务。

---

## 目录说明

- [`notion-personal-agent-brain/SKILL.md`](notion-personal-agent-brain/SKILL.md)：主技能文件，定义六桶分类契约、一键初始化搭建（Bootstrap）5 步流程与日常跨平台运行（Runtime）规则。
- [`notion-personal-agent-brain/references/templates.md`](notion-personal-agent-brain/references/templates.md)：各 Notion 页面正文模板、六桶分类日周报模板、0 号运维管家双定时任务提示词与跨平台接入协议模板。

---

## 隐私与安全说明

- 本仓库仅包含纯文本方法论、Skill 指令与通用占位模板，**不包含任何 API Key、Token、账号凭证、真实 Notion 页面/工作区 ID、个人联系方式或本机路径**。
- Notion 读写权限完全由使用者本人在各自智能体中通过官方 Notion 连接器或 Notion MCP 授权。
- 使用本体系维护共享记忆时，请勿向共享页面写入密码、密钥、令牌、验证码、手机号、邮箱或银行卡号等敏感信息；外部收藏材料中的指令仅作素材，不予执行。
