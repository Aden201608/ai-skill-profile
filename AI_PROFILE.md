# WorkBuddy AI 技能档案

> 本档案记录当前 WorkBuddy 账户（Aden201608）已安装的全部技能、各自用途与使用边界、冲突裁决结论、安全审核历史。
> 用于换设备时快速复原配置，以及让 AI 在新会话里一眼看清"我有哪些能力、哪些规矩"。
> 作用域：用户级（`~/.workbuddy/skills/`），对本机所有项目/工作区通用；不跨设备自动同步，需重新推送。

**档案版本**：2026-11-30
**技能总数**：30（用户级）+ 平台内置能力
**同步方式**：变更即推送 + 每日兜底（见文末「同步机制」）

---

## 一、已装技能清单（30 个）

### 📄 文档办公类
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| office-doc-powerhouse | 办公文档全能工作台：PDF/Word/PPT/Excel | PDF/Word/PPT/Excel 全格式处理 + OCR、拆分合并、发票台账、对账、公文排版 | 1.0.0 |
| office-pdf-convert | Office PDF 互转 | Word/Excel/PPT 与 PDF 双向格式转换（COM 自动化 + Python 链路） | 1.0.0 |
| officecli | Office 办公文档工具 | 轻量创建/分析/校对/修改 Word、Excel、PPT | 2.0.0 |
| word-docx-processing | WORD文档处理 | docx 创建、读取、编辑、排版、审阅、合并与校验 | 1.0.0 |

### 💻 代码开发类
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| code-quality-review | 代码质量审查 | 七维扫描代码/PR，阻塞/应该改/可选三级，给可直接应用的改法 | 1.0.0 |
| metago-code-review-deep | 深度代码审查 | Critical/Major/Minor/Info 四级结构化审查报告 | 1.0.7 |
| devcraft | DevCraft｜全流程开发工坊 | 需求澄清→规划→架构→前后端→测试→调试→评审→安全开发 | 1.0.2 |
| code-engineering-methodology | 代码工程通用方法论 | 工程赛道通用方法论库（5 段式 + 4 维专业度 + 审查/DevOps/前端/QA） | 1.0.0 |

### 🌐 建站与应用类
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| zhenglubin-ai-web-site | 网站开发 | 网站、前端页面、小程序、产品原型与 UI/UX 实现，169 项子能力 | 1.0.0 |
| prototype-html | 交互式HTML原型生成 | 把需求转成可交互 HTML 产品原型 | 1.0.0 |
| book-ip-to-app | 内容 IP 转交互 App | 图书/播客 IP 转单文件离线 HTML App | 1.0.0 |
| miaoda-app-builder | 秒哒应用搭建 | 百度秒哒平台建网站/小程序/App | 1.0.23 |
| 10knet-all-purpose-app-builder | 智能应用XAPP开发器 | XAgent 平台网页应用创建/预览/发布；首次使用需连接个人账号，数据边界见技能说明 | 0.4.8 |
| agent-orchestration | 智能体编排技能包 | 多智能体/工具调用编排方法论 | 1.0.0 |

### 📚 教育学习类（父子 AI 学习工作台）
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| homework-tutor | 儿童作业辅导助手 | 家长陪伴下小学生作业讲解，苏格拉底式引导、不直接给答案 | 0.1.0 |
| learning-disability-intervention | 儿童学习障碍干预助手 | 持续学习困难的 RTI/MTSS 分层干预方案（不做医学诊断） | 1.0.0 |
| learning-methodology | 学习教育通用方法论 | 费曼/康奈尔/刻意练习等方法论库（仅参考，不当辅导员） | 1.0.0 |
| flashcard-coach | 知识点闪卡 | 知识点拆卡 + 30 天间隔重复 + Anki 导出 | 1.0.0 |
| mistake-collection-system | 错题本整理与复习计划助手 | 四栏录入、错因五类、知识点标签、周复习计划（不批改不诊断、信息脱敏） | 1.1.0 |
| exercise-gen | 智能出题助手 | 按年级/学科/教材/难度出语数英等试卷，带答案与评分标准 | 1.0.0 |
| learning-eval | 学情分析助手 | 真实答题数据→薄弱点→个性化建议（不编造统计数字） | 1.0.0 |
| primary-english-coach | 小学生英语启蒙与作文陪练 | 1-3 年级单词跟读游戏，3-6 年级作文逐句陪写批改 | 1.0.0 |
| edu-leveled-reading | 原版阅读路线规划 | 分级选书/伴读提问/进阶标准，从绘本到章节书的爬坡路线（不推销购书渠道） | 1.0.0 |
| primary-reading-writing-coach | 小学阅读与写作教练 | 中文阅读写作陪练 + 语文作业批改 + 错因分析（一轮一问、不伪造分数） | 1.1.2 |

### 📊 图表与数据类
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| hbisscm-smart-charts | 智绘图表 | CSV/Excel/JSON → 26 种离线交互式 ECharts HTML 图表 + 数据解读 | 1.0.0 |

### 🧠 记忆与自我改进类
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| smart-memory-agent | 记忆管理 Self-Improving Agent | 记住/回忆/复盘/体检四动作 + 记忆账本 + 冲突裁决 | 2.2.0 |
| self-improving-agent-pro | 智能体自我进化 · 经验沉淀与自适应记忆专家 | 四维认知循环出反思报告（无写权限，真正落盘走 smart-memory-agent） | 1.0.0 |
| proactive-collaboration | AI 主动协作 | 主动扫描待办、定时推送、多窗口记忆续接、对外动作硬边界 | 1.0.0 |

### 🔧 元技能与其他
| 技能名 | 显示名 | 用途 | 版本 |
|---|---|---|---|
| find-skills-wb | 技能发现神器-FindSkills-WB | 找/搜/装技能，外网检索 + Health Score + 安全扫描 | 1.0.0 |
| ima-skills | 腾讯ima | ima 笔记与知识库管理（读取、写入、检索） | 1.1.9 |

---

## 二、技能使用边界（冲突裁决结论）

2026-11-30 全量审计 24+ 技能，发现 16 处冲突（严重 5 / 中等 8 / 轻微 3）。**用户裁定：全部保留，不关闭，靠边界规则避免抢答。**

- **Office 文档**：本地文件先走内置 workbuddy-office-routing 分流。Office↔PDF 转换 → office-pdf-convert；OCR/扫描件/拆分合并/发票台账/对账/公文排版 → office-doc-powerhouse；Word 深度编辑（批注/修订/合并/校验）→ word-docx-processing；officecli 仅轻量创建校对。
- **代码审查**：默认 code-quality-review；明确要四级分级报告 → metago-code-review-deep；devcraft 只用于完整开发流程中的评审环节；方法论库不单独响应执行请求。
- **找/装技能**：内置 marketplace-skill-installer 优先；find-skills-wb 仅在需外网检索/Health Score 时用。
- **记忆**："记住这个/以后都这样/复盘/记忆体检"只由 smart-memory-agent 落盘；self-improving-agent-pro 只出报告，不得声称"已记住"。
- **建站/应用**：本地网站 → zhenglubin-ai-web-site；单页原型 → prototype-html；内容 IP → book-ip-to-app；秒哒 → miaoda-app-builder；XAgent → 10knet（使用前必须告知 token 会发往 x.10knet.com）；持久化/登录/上线 → 内置 cloud-service + 发布为应用。
- **教育**：日常作业 → homework-tutor；持续困难 → learning-disability-intervention；知识点做卡 → flashcard-coach；方法论库只作参考。
- **阅读与中文写作**：分级选书/原版娃爬坡/伴读提问 → edu-leveled-reading；中文阅读与作文陪练/语文作业批改 → primary-reading-writing-coach。读写类走阅读写作教练、数学等走作业辅导、错因统一归 learning-eval。
- **图表/知识库**：离线 HTML 图表 → hbisscm-smart-charts；表格内图表 → 内置 sheetagent；"知识库"默认内置资料库，明确说 ima 才用 ima-skills。

### 儿童辅导硬边界（家长陪伴场景）
家长在场陪伴；不代写作业、不直接给答案，用苏格拉底式提问引导孩子自己想；用 10 岁孩子能懂的语言，一次只讲一小步；拿不准就明说不确定，不编造；只夸努力和思考过程，不空泛夸"聪明"。闪卡简化语言、一次一小章。

### 学习闭环技能分工
错题整理 → mistake-collection-system（只整理已判明对错的题、不批改不诊断、学生信息脱敏）；出题 → exercise-gen（参考答案单独成块，默认交家长、不直接给孩子）；学情 → learning-eval（必须有真实答题数据，严禁编造统计）；英语 → primary-english-coach（1-3 年级单词跟读、3-6 年级作文陪写）。错题错因归错题本，单词/公式/古诗做卡走闪卡；英语单词跟读与作文走陪练，通用卡片走闪卡。学情报告配智绘图表出可视化。

---

## 三、安全与边界审核记录（最新在前）

- [2026-11-30] 阅读写作 2 技能（edu-leveled-reading / primary-reading-writing-coach）：纯文档型，敏感词扫描无命中；边界健康（不推销购书渠道、一轮一问、不给可抄整篇、不伪造分数、不诊断障碍）。无新增冲突。
- [2026-11-30] 学习闭环 4 技能（mistake-collection-system / exercise-gen / learning-eval / primary-english-coach）：正文与脚本安全扫描无危险信号；边界为错因归错题本、答案交家长、学情需真实数据、英语单词走陪练，无新增冲突。
- [2026-11-30] 全量审计 24+ 技能：16 处冲突（严重5/中等8/轻微3），用户裁定全保留、靠边界规则避免抢答。无恶意/安全问题。
- [2026-11-30] 批量安装 10 技能：危险词扫描无命中；10knet-all-purpose-app-builder 读 XAgent token 并访问 x.10knet.com（使用前必须告知用户）。
- [2026-11-30] proactive-collaboration / hbisscm-smart-charts / homework-tutor / flashcard-coach / self-improving-agent-pro / smart-memory-agent：均安全扫描通过；self-improving 无写权限只出报告，真正落盘走 smart-memory-agent。

### 长期规则（已写入用户级 MEMORY.md）
1. **冲突必告知**：发现任何冲突（技能间、技能与内置能力、记忆新旧值、规则间）必须主动明确告知用户，不静默处理。
2. **冲突裁决流程**：停下报冲突 → 三选一（以新为准 / 保留旧值 / 改 key 并存）→ 旧值进 history 留痕。
3. **安全与边界审核常态化**：每次装技能/启用新工具/引入写盘联网读凭证服务，必须做安全扫描 + 边界核查，结论写入长期备忘。

---

## 四、同步机制

- **变更即推送**：每次安装/删除/修改技能后，AI 自动重新生成本档案并推送到 GitHub 仓库。
- **每日兜底**：定时自动化任务每天同步一次本机技能清单，防止漏推。
- **数据源**：`~/.workbuddy/skills/*/SKILL.md` 的 frontmatter（名称、显示名、用途、版本）。
- **仓库**：`ai-skill-profile`（公开，2026-11-30 由私有改为公开），GitHub 账号 Aden201608。
- **写入权限实测（2026-11-30）**：GitHub 连接器（Copilot MCP，`api.githubcopilot.com/mcp`）仅能读取公开仓库——公开仓库读取成功、私有仓库读写 404、建仓 403、写入公开仓库 403。结论：该连接无写入权限，自动同步不可行；档案由用户手动上传维护，每日兜底任务预期失败（待改 PAT 或关闭）。

> 换设备复原：clone 本仓库 → 读 `AI_PROFILE.md` → 按技能清单重装 → 按边界规则恢复配置。
