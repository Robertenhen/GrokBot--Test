# Grok Bot 产品调研

> 调研日期：2026-12-17  
> 范围：xAI/SpaceXSI 的官方 Grok Bot，不包括 GitHub 上以 GrokBot 命名的社区项目或非官方平替。  
> 方法：以 Grok 官方产品文档、定价页和官方更新日志为主要依据。文中明确区分“官方事实”和“分析判断”；价格与额度属于会变化的信息，已注明查阅日期。

## 一、结论摘要

1. **Grok Bot 的定位不是“更会聊天的 AI”，而是能持续交付结果的云端数字同事。** 官方将它定义为一个 proactive AI teammate，并赋予它浏览器、文件系统、终端和真实应用操作能力；用户可让它做汇报、营销、预订、日程等工作，而且任务可以在用户关闭电脑后继续运行。[官方概览](https://docs.grok.com/grok-bot/overview.md)｜[官方 FAQ](https://docs.grok.com/grok-bot/faq.md)

2. **产品体验围绕“有角色的 Bot + 长期记忆 + 可复用流程 + 自动触发 + 人机审批”展开。** Bot 有各自的角色、记忆和工作记录；成功任务可沉淀为 Skill，再通过 Routine 定时或由事件触发。高风险动作由 Auto-review 或用户审批把关，形成“自主执行但有边界”的闭环。[工作方式](https://docs.grok.com/grok-bot/how-grok-bot-works.md)｜[Skills 与 Routines](https://docs.grok.com/grok-bot/skills-routines-and-automations.md)

3. **最关键的架构判断是：隔离单位是用户，不是单个 Bot。** 每位用户有一台持久化云端计算机，同一用户的多个 Bot 共用文件、浏览器会话和登录状态；不同用户则运行在相互隔离的 Firecracker microVM 中。因此不能把“给不同 Bot 不同角色”误当成权限隔离，也不能把共享 Team Bot 当成个人数据隔离的方案。[企业架构](https://docs.grok.com/grok-bot/teams-and-enterprises.md)｜[安全与隐私](https://docs.grok.com/grok-bot/approvals-security-and-privacy.md)

4. **商业上，Grok Bot 是订阅体系的用量入口，而不是单独售卖的插件。** 新订阅体系 The X Subscription 中，Premium、Super、Ultra 包含 Grok Bot；官方列价分别为 30、100、200 美元/月。三档还有不同规模的共享周用量池，Grok、Grok Bot 与 Grok Build 共用该额度，而非各算一笔。[The X Subscription 定价](https://docs.grok.com/x-subscription/pricing.md)｜[Grok Bot 计划说明](https://docs.grok.com/x-subscription/grok-bot.md)

5. **适合先试点的，是重复频次高、信息来源分散、结果可人工复核的知识与运营工作。** 不宜一开始就把购买、发送、删除、生产变更或客户外联等高风险动作完全放权。企业落地应同时启用强制 Auto-review、连接器与网络白名单、审计与保留策略，并明确共享计算机和群组场景的安全边界。

## 二、产品定位与目标用户

### 2.1 从“回答”转向“执行”

官方对产品价值的定义是：Grok Bot 能像一个同事一样接活，并在云端计算机上使用浏览器、文件、终端和应用。它不仅能生成建议，还能维护日历、整理收件箱、制作演示文稿、研究竞品、准备营销活动或预订行程。[产品概览](https://docs.grok.com/grok-bot/overview.md)

相比传统聊天助手，它有三个结构性差异：

- **持续性**：云端任务和 Routine 不会因为手机关闭、笔记本合盖而停止。[FAQ](https://docs.grok.com/grok-bot/faq.md)
- **环境性**：Bot 拥有可跨任务保留的浏览器、文件、命令环境，并能把结果做成文件、Page 或 App 等可检查产物。[产品概览](https://docs.grok.com/grok-bot/overview.md)
- **协作性**：多个 Bot 可按角色分工、交接和互相调用；用户还能在桌面端、移动端、Slack、Microsoft Teams 或 X 等入口与它们协作。[产品概览](https://docs.grok.com/grok-bot/overview.md)

### 2.2 核心用户与典型任务

**个人用户**主要用其管理个人工作流：晨报、邮件分拣与回复草稿、竞品跟踪、会议纪要、旅行安排、文档和演示材料。官方示例还覆盖收件箱管理、竞争情报、旅行协调等现成模板。[快速上手](https://docs.grok.com/grok-bot/get-started.md)

**团队用户**获得“每个成员的一组常驻 Bot”，用于研究、运营、文档、浏览和自动化。企业管理员还可控制成员访问、连接器、网络、计算机、日志与数据保留。[团队与企业指南](https://docs.grok.com/grok-bot/teams-and-enterprises.md)

从产品设计判断，最匹配的任务具有以下特征：需要查询多个系统、需要操作应用或网页、需要重复执行、有明确交付物，并且允许在关键动作前让人复核。低频、强依赖专有系统、或错误成本不可逆的任务，并不适合作为首个自动化场景。

## 三、核心产品体验

### 3.1 以“岗位”而非“聊天窗口”组织 Bot

用户可以创建一个有名字、头像和职责的 Bot，也可以从市场安装已预配置任务的 Bot。官方建议每个 Bot 专注一项工作，而不是让一个万能的个人助理承担所有上下文。[快速上手](https://docs.grok.com/grok-bot/get-started.md)

每个 Bot 拥有自己的偏好、规则、工作日志和记忆；姓名、时区等少量“关于你”的信息会在用户的 Bot 之间共享。用户可要求 Bot 记住、修改或遗忘信息。但官方明确提醒“记忆不是事实来源”，对于价格、状态等变化的信息应重新查询当前来源。[工作方式](https://docs.grok.com/grok-bot/how-grok-bot-works.md)

### 3.2 从一次性任务沉淀为可重复能力

Routine 是观察 Grok Bot 产品化程度的重要功能。它既可按时间触发，也可由 Slack 消息、GitHub 活动、Teams 消息、Linear、Sentry、PagerDuty、邮件、Webhook、应用或网页变化等事件触发。执行前还可把成功步骤保存为 Skill，并通过测试后在后台运行。[Routine 触发器](https://docs.grok.com/grok-bot/routine-triggers.md)｜[Skills 与 Routines](https://docs.grok.com/grok-bot/skills-routines-and-automations.md)

这说明产品不是只提供一个通用 Agent，而是在构建“任务发现 → 一次演示 → 保存技能 → 定时/事件触发 → 审批与交付 → 继续使用”的工作流飞轮。该判断属于产品分析；支撑它的是官方提供的记忆、Skill、Routine、Marketplace 和分享能力。

## 四、工作架构

| 层级 | 官方描述 | 产品含义 |
| --- | --- | --- |
| 客户端 | 桌面与移动应用主要负责聊天、审阅和批准；官方称其为 hosted computer 的 thin clients。 | 客户端不是主要执行环境；换设备仍可查看同一批 Bot、会话、Routine 和计算机。 |
| 云端计算机 | 系统为每位用户运行一台持久化 Firecracker microVM，带浏览器、文件系统与终端。 | 任务可离开用户设备继续运行；文件、浏览器登录与软件环境可跨任务保留。 |
| Bot 运行时 | 同一用户的全部 Bot 共享这台计算机；每个 Bot 可拥有独立屏幕，但一次只能执行一个 computer-use 任务。 | 多 Bot 能并行处理不同工作，但个人 Bot 间并不是计算或凭据隔离墙。 |
| 模型 | Grok Bot 为任务选择模型；用户没有模型选择器，任务可能使用一方或受允许的第三方模型。 | 产品卖的是结果与工作环境，而不是让用户手动编排模型。企业模型白名单不直接适用于 Grok Bot。 |
| 扩展 | 通过 MCP 连接器、自定义 MCP、API 封装和可选本地执行接入外部系统。 | 连接器适合结构化、稳定的集成；浏览器自动化适合无专用连接器的长尾应用。 |

以上架构来自[团队与企业指南](https://docs.grok.com/grok-bot/teams-and-enterprises.md)、[工作方式](https://docs.grok.com/grok-bot/how-grok-bot-works.md)、[MCP 支持](https://docs.grok.com/grok-bot/mcp.md)和[官方 FAQ](https://docs.grok.com/grok-bot/faq.md)。

连接器令牌保存在 SpaceXSI 的连接器后端，Bot 的计算机不会直接拿到 OAuth token；浏览器、终端等长尾能力仍运行在共享计算机上。对于开发任务，Bot 还可将工作交给受既有 Cloud Agent 控制的 Grok Build 云代理，管理员可以选择关闭该能力。[团队与企业指南](https://docs.grok.com/grok-bot/teams-and-enterprises.md)

## 五、能力与集成版图

### 5.1 已体现的核心能力

- **记忆与个性化**：角色偏好、规则、工作日志和少量共享基础信息。
- **文档与内容生产**：处理附件、生成可编辑结果、制作 Page，并可在聊天中创建和发布 Web App。[文件与结果](https://docs.grok.com/grok-bot/files-and-results.md)｜[Pages](https://docs.grok.com/grok-bot/pages.md)｜[官方更新日志](https://grok.com/product/bot/changelog)
- **应用与网页操作**：优先使用连接器；没有连接器时可在浏览器中完成任务，并支持用户接管登录、CAPTCHA 或单点登录等步骤。
- **后台自动化**：Skill、定时/事件触发 Routine、Bot 自主推进和跨 Bot 协作。
- **团队协作**：Team Bot 可在成员聊天、Slack 和 Microsoft Teams 等场景使用，管理员可控制共享范围。
- **扩展开发**：MCP 支持 Streamable HTTP、HTTP+SSE、stdio、OAuth、静态令牌、工具调用和交互式 MCP App 卡片；但 prompts、sampling、资源订阅和 MCP Events 等能力目前有明确缺口。[MCP 文档](https://docs.grok.com/grok-bot/mcp.md)

### 5.2 平台与生态

桌面端支持 macOS（Apple silicon / Intel）、Windows（x64 / Arm64）和 Linux（x64 / Arm64）；手机端为 iOS 18+ 和 Android 9+。同一账号的 Bot、会话、Routine 与云计算机同步，手机也可审批动作和接管计算机。[快速上手](https://docs.grok.com/grok-bot/get-started.md)｜[移动端](https://docs.grok.com/grok-bot/mobile.md)

官方文档列出的连接与协作入口包括 Google Drive、Google Calendar、Gmail、Slack、Notion、Microsoft Teams、Granola、X、1Password、Bot 专属邮箱以及通用 MCP/API。应用目录不是产品能力的上限，真正决定覆盖范围的是 MCP 接入、浏览器操作和用户授予的账号。[产品概览](https://docs.grok.com/grok-bot/overview.md)｜[计算机与应用](https://docs.grok.com/grok-bot/computer-and-apps.md)

## 六、上手与商业化

### 6.1 上手路径

典型路径是：下载桌面应用 → 用 Grok Build 账号及符合资格的计划登录 → 系统创建首个名为 Grok Bot 的 Bot → 用自然语言交代目标、来源、限制和审批要求 → 将验证成功的任务设为 Routine。手机端可使用同一账号继续使用。[快速上手](https://docs.grok.com/grok-bot/get-started.md)

### 6.2 官方列价

下表是 2026-12-17 从官方定价文档读取的 The X Subscription 列表价格，税费和实际结算价可能不同：

| 计划 | 月付 | 年付折算 | Grok Bot |
| --- | ---: | ---: | --- |
| Free | $0 | $0 | 不含 |
| Plus | $8/月 | $80/年（约 $7/月） | 不含 |
| Premium | $30/月 | $300/年（约 $25/月） | 包含 |
| Super | $100/月 | $1,000/年（约 $84/月） | 包含 |
| Ultra | $200/月 | $2,000/年（约 $167/月） | 包含 |

来源：[The X Subscription 官方定价](https://docs.grok.com/x-subscription/pricing.md)。团队按席位提供 Premium、Super、Ultra，月价与个人档相同；团队支持混合席位档位，按月计费，不提供年付。[官方定价](https://docs.grok.com/x-subscription/pricing.md)

Premium、Super、Ultra 的 Grok Bot 用量进入工作区的共享周用量池；手机、桌面与各端共用额度。额度耗尽后的继续方式、按需计费及企业合同取决于账户与合同，不能只按订阅月费判断总成本。[Grok Bot 计划说明](https://docs.grok.com/x-subscription/grok-bot.md)｜[官方 FAQ](https://docs.grok.com/grok-bot/faq.md)

旧 Grok Build、SuperGrok 和 X Premium 计划仍可能通过原有付费档位或账户关联获得访问，但新客户使用 The X Subscription。若选择统一到新体系，官方明确账户统一不可撤销；用户也可选择保留旧计划。因此应按具体账户核对权益，不宜用个人月费简单横比。[新体系与旧计划说明](https://docs.grok.com/x-subscription/grok-bot.md)｜[官方定价](https://docs.grok.com/x-subscription/pricing.md)｜[上手文档](https://docs.grok.com/grok-bot/get-started.md)

## 七、企业治理与安全隐私

### 7.1 管理面

企业管理员可控制组织启停和分组访问、SSO/SCIM、连接器策略、MCP 白名单、Team Rules、强制执行 Auto-review、云端代理、Agent Email、模板共享、网络出口、团队 Secrets、Setup Scripts、保留策略、审计、Action Recording/OpenTelemetry、客户管理密钥及 Admin API。[团队与企业指南](https://docs.grok.com/grok-bot/teams-and-enterprises.md)

计划差异是采购要点：Self-serve Teams 默认给全部成员开启且没有组织总开关；Enterprise 可选择启用对象，并获得更多网络、强制审批、保留、审计等控制。官方建议安全敏感组织先小范围试点，再配置确定性控制。[团队指南](https://docs.grok.com/grok-bot/teams-and-enterprises.md)｜[推荐配置](https://docs.grok.com/grok-bot/security/recommended-configuration.md)

### 7.2 审批不是“全自动”与“全人工”的二选一

Auto-review 是由第二个模型检查高风险动作的机制，覆盖 shell 命令、连接器调用、computer use、修改 Routine 和启动代理等；默认开启，但个人可以关闭，Enterprise 可对整个组织强制开启。规则可要求“先问”或“自动允许”，但官方说明规则由模型判断，**Ask first 是指导审查模型的规则，不是硬阻断**；团队规则也只有在强制 Auto-review 时才生效。[审批与自动审查](https://docs.grok.com/grok-bot/security/approvals-and-auto-review.md)

真正的强控制还包括能力开关、连接器白名单、网络策略、推理 hook 和本地执行策略。尤其要注意：Slack 频道或群聊中无人能回应审批，除非管理员强制 Auto-review，否则 Team Bot 在这些场景会跳过 Auto-review；Routine 也会在无人值守时运行。[审批与自动审查](https://docs.grok.com/grok-bot/security/approvals-and-auto-review.md)

### 7.3 数据边界

- **存储与训练**：会话、记忆、Skill 与 Routine 保存在平台服务器；启用 Privacy Mode 后数据不用于训练，但 Legacy Privacy Mode 不支持 Grok Bot。[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)
- **模型与外部系统**：请求可能发往一方模型或获准的第三方子处理器，数据也会发往用户授权的连接器、访问的网站和企业自建系统。[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)
- **位置**：Grok Bot 计算机位于美国。Enterprise 可启用仅限美国的数据驻留，但身份认证、第三方连接器、外部网站和对外分享链接仍可能跨境。[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)
- **保护**：传输使用 TLS 1.2+，静态数据使用 AES-256；Enterprise 可配置 AWS KMS 客户管理密钥。[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)
- **删除**：删除一个 Bot 会删除该 Bot 的配置、会话、记忆和 Routine 等，但**不会删除共享计算机上的文件与登录会话**；管理员必须单独删除计算机数据或整个成员数据。[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)

## 八、限制、成熟度与风险判断

1. **安全边界必须按用户和团队设计。** 相同用户的 Bot 共用文件、浏览器会话与登录；一个 Bot 获得的能力可能被其他 Bot 间接使用。需要独立凭据和计算环境的工作负载，应使用独立用户账号。这是官方直接警告，也是采购时最容易误判之处。[安全指引](https://docs.grok.com/grok-bot/approvals-security-and-privacy.md)

2. **自主能力并不等于所有网站都能稳定自动操作。** 官方说明站点仍可能阻止自动化、要求重新登录、出现 CAPTCHA 或要求人工确认；专用连接器通常比模拟浏览器点击更可靠。[FAQ](https://docs.grok.com/grok-bot/faq.md)

3. **模型选择是平台策略，而非客户控制项。** 用户不能选择或看到底层模型，企业模型白名单也不适用于 Grok Bot；数据仍受子处理器范围和合同约束。对模型来源、可解释性或特定模型准入有硬要求的组织，应把这列为采购风险。[FAQ](https://docs.grok.com/grok-bot/faq.md)｜[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)

4. **云端依赖与共享运行环境限制适用场景。** 核心执行在云端；仅在美国之外有数据驻留要求的组织可能无法直接满足。Enterprise 有美国驻留选项，但不能消除第三方系统和跨境分享的例外。[数据与隐私](https://docs.grok.com/grok-bot/security/data-and-privacy.md)

5. **产品迭代很快，功能边界和额度仍会变化。** 官方更新日志在调研日显示最新版本 1.11.3（2026-12-14），页面记录 75 个版本；定价、Routine 限制、MCP 能力和管理控制也持续变化。因此上线前应以当前文档和实际租户为准，固定采购假设与复核周期。[官方更新日志](https://grok.com/product/bot/changelog)

官方材料没有提供可横向验证的任务成功率、平均人工返工率或总体拥有成本基准；这些只能通过企业自己的试点测量，不能从功能清单推断。

## 九、产品策略与竞争意义（分析判断）

以下为基于官方产品事实的分析，不是 xAI 公布的内部战略：

1. **竞争焦点从模型回复质量转向“模型 + 持久环境 + 流程 + 治理”的系统能力。** 通用 browser use 覆盖长尾应用，MCP 提供稳定集成，记忆和 Routine 提高复用性，Auto-review 与企业控制降低放权阻力。这些层次共同构成产品壁垒。

2. **订阅捆绑有利于快速分发，共享用量池则把重度代理任务直接转化为订阅升级和用量收入。** Grok Bot 与 Grok、Grok Build 共用一个工作区和额度池，降低单品采购摩擦，也让价值更高的长任务消耗更多高档订阅。

3. **模板市场和 Team Bot 是两类传播机制。** 前者把成熟岗位工作流产品化，后者让 Bot 进入同事已有的 Slack、Teams 和群聊界面；它们有望把个人工具扩散为团队工作方式，但共享凭据与群聊审批空白要求治理能力同步成熟。

4. **最大产品张力是“尽量自主”与“可信边界”之间。** computer use 越强，覆盖越多；权限越集中，共享计算机和群聊无人审批的风险越高。Enterprise 的确定性网络、连接器和强制审查控制，是面向高价值客户补齐信任层的关键。

## 十、落地建议与待验证问题

### 建议的首轮试点

- 选择一个高频、可核查、非资金/非生产变更的流程，例如晨报、竞品周报、收件箱分拣草稿或会议后待办整理。
- 先由 1 个小组使用 2–4 周，避免一开始给每个 Bot 建独立身份后就假定它们安全隔离。
- Enterprise 中先启用连接器白名单、MCP allowlist、网络策略并勾选应用到 MCP；强制 Auto-review；默认关闭本地执行和 Agent Email，确有需要再按人开放。
- 为发送、发布、删除、购买和生产系统变更建立明确人工审批；敏感工作使用独立用户账号和最小权限凭据。
- 配置审计导出、数据保留和离职清理，明确删除 Bot 不等于删除共享计算机数据。
- 以任务周期、成功率、人工改写量、审批次数、每个完成任务的用量与升级频率评估价值，而非只统计消息数。

### 决策前需要实测

- 目标网站、连接器和移动应用在云计算机上是否稳定，CAPTCHA、SSO 和 MFA 的人工介入频率如何？
- 多 Bot 共用登录和文件后，实际权限是否超过业务所需？
- Routine 无人值守时的审批拒绝率、超时率和误放行风险如何？
- 现有套餐的共享周额度能否覆盖高峰使用，追加用量成本是多少？
- 组织对第三方模型子处理、美国驻留、日志导出、保留与删除的具体要求是否满足？
- 新版本带来的能力或默认值变化是否需要变更管理和回归测试？

## 十一、总体评价

Grok Bot 已不只是“给聊天机器人接几个工具”。它把持久云计算机、角色化记忆、连接器、技能、事件触发器、团队入口和企业治理组合成一个通用的托管代理平台。它的产品潜力在于把员工从重复的跨应用工作中解放出来；真正的选型重点也不应停留在演示是否惊艳，而在于能否把权限边界、审批机制、数据流向和成本纳入可审计、可运行的生产流程。

对于愿意管理这些边界、且存在大量可复核重复任务的团队，它值得进行受控试点。对于要求完全本地执行、严格指定底层模型、或希望把每个 Bot 当作独立安全域的组织，现有官方能力与这些目标之间存在直接冲突，需要先验证替代架构或等待产品能力变化。
