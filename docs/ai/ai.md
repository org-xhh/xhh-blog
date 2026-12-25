# AI

## Prompt

提示词基础模板

> 通用结构：`角色 + 任务目标 + 技术栈 / 环境 + 业务需求 + 代码规范 & 细节要求 + 输出格式 + 约束限制`

1. **角色**：指定 AI 身份（后端工程师 / 前端开发 / 架构师 / 测试工程师 / 代码审计专家）
2. **任务目标**：核心要做什么（写接口、修复 bug、重构函数、写单元测试、解释代码、设计数据库表）
3. **技术栈 / 运行环境**：语言、框架、版本、包管理器、运行平台（Vue2 + uni-app、Node.js 20、MySQL8、微信小程序原生、ECharts 5）
4. **业务需求**：业务逻辑、入参、出参、边界场景（分页、异常报错、权限校验）
5. **代码规范 & 细节要求**：命名风格、注释、错误处理、性能要求、是否兼容旧版本
6. **输出格式**：代码块、markdown、流程图、SQL、测试用例、注释文档、分步思路
7. **约束限制**：禁止内容（代码简洁、不要引入第三方库、禁止使用废弃 API、不要省略异常捕获）

资源：https://www.prompt123.cn/

## LLM 

大语言模型(Large Language Model)，通过 Prompt 接收指令，生成文本或结构化内容。

LangChain 是面向 LLM 的应用开发框架，统一封装调用各类大模型，同时支持提示词管理、会话记忆、向量检索、工具调用、Agent 编排，用来快速构建复杂 AI 应用。

调用 LLM 的方式一（直接使用 `openai` SDK）：

![alt text](image-21.png)

调用 LLM 的方式二（LangChain `ChatOpenAI`（Model Class））：

调用 LLM 的方式三（LangChain `initChatModel`（统一工厂函数））：

| Model Class | initChatModel |
| ---- | ---- |
| ![alt text](image-15.png) | ![alt text](image-16.png) |

---
| 对比 | ChatOpenAI（Model Class） | initChatModel（工厂函数） |
| ---- | ------------------------- | ------------------------- |
| 所属NPM包 | `@langchain/openai` | `langchain`（主包）；根据`modelProvider`自动加载对应适配器包 |
| 导入方式 | 需要手动`import {ChatOpenAI} from "@langchain/openai"` | 仅导入`initChatModel`，无需手动导入各类模型类 |
| 创建方式 | 同步 `new ChatOpenAI()`，**不需要await** | 异步函数，**必须await** |
| 底层实例 | 直接创建 `ChatOpenAI` | 根据`modelProvider`自动实例化对应模型类<br>• `modelProvider:"openai"` → `new ChatOpenAI()`（依赖包`@langchain/openai`，OpenAI兼容协议）<br>• `modelProvider:"alibaba_tongyi"` → `new ChatAlibabaTongyi()`（依赖包`@langchain/community`，DashScope原生协议） |
| 对接协议 | DashScope OpenAI兼容模式：<br>`/compatible-mode/v1/chat/completions` | ✅`openai`：兼容模式<br>✅`alibaba_tongyi`：DashScope原生协议`/api/v1/services/aigc/text-generation/generation` |
| 密钥字段 | `apiKey`，需要配置`baseURL` | `openai`：`apiKey`+`baseUrl`<br>`alibaba_tongyi`：`alibabaApiKey`，**不需要baseUrl** |
| modelProvider 参数| 无这个参数，直接 new 对应类 | 可选；模型 (gpt/claude) 可省略；qwen 等模型必须显式填写，或使用`provider:model`格式|
| 切换模型厂商 | 换厂商需要修改import和new代码，改动量大 | 修改`modelProvider`，上层`.invoke()`/`.stream()`代码不变 |
| 参数能力 | 支持ChatOpenAI适配器全部参数 | 通用参数统一；各适配器独有参数受限制 |


---
https://docs.langchain.com/oss/javascript/langchain/models


## Skills

- https://skills.sh/： Vercel 发布的可视化的 AI Skills 平台

- agent-skills： Agent 技能库（vercel‑labs/agent‑skills，github 仓库，一堆 SKILL.md 技能文件）
```
npx skills add vercel-labs/agent-skills --skill react-best-practices -g

GitHub真实源码页：
https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices

skills.sh预览页：
https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

- 区分2个仓库
```
vercel‑labs/agent‑skills → 前端规范类

vercel‑labs/skills → 底层基础技能 fs/shell/find‑skills等
```

- 终端搜索社区技能
```
npx skills find "关键词"
```

- 安装整套agent‑skills
```
npx skills add vercel‑labs/agent‑skills -g
```
默认目录： `.agents/skills`，Cursor、Windsurf、Cline、OpenAI Codex **原生自动扫描读取**；

claude code 原生不会扫描，如需给 claude code 使用可加 `-a "*"`分发副本： **npx skills add xxx-skill -a claude-code**

- 安装技能两种等价语法
```
npx skills add <owner/repo> --skill <skill> -g
```
```
npx skills add <owner/repo@skill> -g
```

- find-skills 技能发现神器(元技能，AI 对话内自动调用搜索市场)
```
Source: https://github.com/vercel-labs/skills.git

Details: https://skills.sh/vercel-labs/skills
```
```
npx skills add https://github.com/vercel-labs/skills --skill find-skills -g
```
触发场景：当你说 "有没有处理 docx 的技能" 时自动激活，搜索技能市场

- frontend-design 前端界面设计神器
```
Source: https://github.com/anthropics/skills.git

Details: https://skills.sh/anthropics/skills
```
```
npx skills add anthropics/skills --skill frontend-design -g
```
触发场景：当你说 "做一个五一促销活动的HTML页面" 时自动激活该技能（强调视觉风格、排版、色彩和动效）

- 查看已安装的全部技能
```
npx skills list
```
不带 ‑g：列出项目本地 + 全局；
带 -g：仅过滤输出全局已安装技能。

- 检查更新
```
npx skills check 
```

- 更新所有技能
```
npx skills update
```

### 使用 openskills 管理技能

```
openskills install anthropics/skills -g
```
默认目录： `.claude/skills`，Claude Code 原生会**直接扫描此文件夹自动加载技能**。


如果携带 `--universal` 目录则为 `.agent/skills`；
该目录不会被 AI 原生扫描；每次增删技能都必须执行 sync；
扫描本机装好的技能，更新项目根目录的 `AGENTS.md` 文件：
```
openskills sync -y
```

列出已安装的技能：
```
openskills list
```


## MCP

模型上下文协议(Model Context Protocol)

统一接入外部工具

[Qoder CN 配置 Figma MCP](./qoder.md)

[Cursor 配置 Figma MCP](./cursor.md)

[Codex 配置 Figma MCP](./codex.md)

[GitHub Copilot 配置 Figma MCP](./githubcopilot.md)


## AGENTS.md
该文件在项目根目录，为 AI Agent 项目指令，供 Cursor、Qoder、GitHub Copilot 等读取；

优先级：IDE原生rules > AGENTS.md；子目录可就近放置AGENTS.md。
```
# AGENTS.md
- 回答或注释优先使用中文
- 思考过程也用中文

## 项目基础信息
- 技术栈：Vue3 + TypeScript + Vite
- 包管理器：pnpm
- UI 组件库：Vant2
- 样式方案：SCSS
- 别名：`@` -> `src/`

## 目录约定
- src/components：通用组件
- src/pages：页面业务代码
- src/api：接口请求
- src/utils：工具函数
- src/store：状态管理
- dist / node_modules：产物，禁止修改

## 编码规范
1. 优先使用 TS，尽量避免 `any`，优先定义 interface / type
2. 组件命名大驼峰，文件命名小驼峰
3. 接口请求统一放到 src/api，禁止页面内直接写axios请求
4. 样式使用 scoped，尽量复用全局变量，不写硬编码颜色
5. 代码尽量拆分，单个文件不要过长

## 项目命令
- 启动开发：`pnpm dev`
- 构建打包：`pnpm build`
- 代码检查：`pnpm lint`

## NEVER 禁止规则
- 禁止使用内联样式，除非需要动态计算
- 禁止修改 node_modules、dist 目录 和 .lock 文件
- 禁止随意修改 package.json 依赖版本
- 禁止删除已有业务逻辑，如需删除先注释并说明
- 禁止引入未在项目中使用的新依赖，新增依赖必须先询问
- 禁止直接写死接口地址，统一使用环境变量

## 协作约定
- 代码变更尽量小范围提交，一次只解决一个问题
- 修改代码后，简要说明改动点
```

### DESIGN.md
本文件供AI读取，定义项目UI、组件、数据设计规范，配合AGENTS.md使用。
```
# DESIGN.md

## 主题色
- primary: #1677ff
- danger: #f53f3f
- text: #333
- background: #fff

## 间距规范
- base: 8px
- sm: 16px
- md: 24px
- lg: 32px

## 字体
- font-sm：12px 小字
- font-base：14px 正文
- font-lg：16px 标题

## 组件设计原则
1. 组件职责单一，一个组件只做一件事
2. 组件props尽量使用interface定义，避免松散类型
3. 通用组件不要写死业务逻辑，通过props控制业务差异
4. 样式优先使用CSS变量，禁止大量硬编码色值

## 数据接口约定
- 列表返回统一结构：{ code, data: { list: [], total }, msg }
- 时间字段统一使用 timestamp 时间戳
- 枚举统一放在 src/constants/enums.ts
```

备注：两个文件都会加载进上下文消耗token。

## 国产AI大模型
| 模型名称 | 开发主体 | 代表性最新模型 | 简要介绍 |
| ---- | ---- | ---- | ---- |
| 通义千问（Qwen） | 阿里巴巴 | Qwen4-Max、Qwen4-35B-A3B | 阿里最新旗舰 Qwen4-Max，原生多模态、百万上下文；开源版 Qwen4-35B-A3B 面向开发者，长文本、代码、Agent 均衡，阿里云百炼提供服务入口 |
| GLM 系列 | 智谱 AI（Z.ai） | GLM-5.4、GLM-5.3-Flash | 采用 Loop Transformer 架构，主打泛 Coding、视觉编程、3D 与视频创作，原生多模态、百万上下文，面向开发者与企业服务 |
| Kimi 系列 | 月之暗面（Moonshot AI） | K3.1 Pro、K3.2 Flash | 标志性超长上下文，K3.1 Pro 面向复杂高难度任务；K3.2 Flash 主打高性价比高频文档处理、Agent 子任务，支持图文视频输入 |
| DeepSeek 系列 | 深度求索 | DeepSeek-V4.1-Flash、DeepSeek-R1 | 数学、代码、Agent 推理突出；V4.1-Flash 为新一代多模态 MoE 旗舰，百万上下文，计算机操作、项目构建能力强，开源友好、开发者热度高 |
| 混元大模型（Hunyuan） | 腾讯 | Hy4、Hy4-Flash | 腾讯新一代 MoE 旗舰，支持视觉理解、Computer Use、长程 Agent；深度融合微信、腾讯云、企业办公生态 |
| 豆包大模型（Seed） | 字节跳动 | Seed 系列旗舰 | 字节 Seed 团队自研，通用对话、多模态、代码、Agent 能力均衡，火山方舟开放 API |
| MiniMax 系列 | 稀宇科技 MiniMax | Space-Bunny（M3.1-Flash 预览版）、MiniMax M4 | Space-Bunny 即匿名预览版太空兔，后正式定名 M3.1-Flash；语音、多模态、视频生成、Agent 能力突出，开放 API，出海较早 |
| MiMo | 小米 | MiMo V2.6 Pro | 小米自研，服务小米终端、IoT、设备端多模态智能场景 |
| 文心大模型（ERNIE） | 百度 | ERNIE 5.5 Flash Preview、ERNIE 5.0 | 百度全栈自研，依托千帆、飞桨；ERNIE 5.5 Flash 百万上下文，兼顾推理速度与成本，多模态、Agent、企业知识落地成熟 |
| 盘古大模型 | 华为 | 盘古 5.0 | 昇腾全栈配套，侧重政企、工业、科学计算、行业多模态落地 |
| 星火大模型 | 科大讯飞 | 星火 X2.6 | 端云一体架构，全国产算力训练，百万上下文；语音、多语种、教育、政企、端侧智能体是优势方向 |
| 百川大模型（Baichuan） | 百川智能 | Baichuan 3 系列 | 通用基座，长文本能力突出，适合私有化部署、企业知识库场景 |
| 日日新（SenseNova） | 商汤科技 | SenseNova 多模态旗舰 | 视觉、图像、视频理解与生成是强项，面向行业视觉 AI 方案 |
| Yi（零一万物） | 零一万物 | Yi 3 系列 | 开源路线，通用推理、代码均衡，面向开发者生态 |
| 书生（Intern）系列 | 上海人工智能实验室 | Intern-S2、InternVL3.5、Sage 系列 | 科研背景强，侧重科学多模态推理、长程 Agent；Sage 面向新一代交互、端侧方向，开源社区活跃 |
| 阶跃（Step）系列 | 阶跃星辰（StepFun） | Step-5 | 阶跃新一代旗舰基座，面向编程、软件工程、专业知识、智能体任务，MoE 架构，综合推理与任务执行效率优秀 |
| 可灵（Kling） | 快手 | Kling 视频大模型 | 主打视频生成多模态模型，动态画面生成能力突出 |

## 国外AI大模型
| 模型名称 | 开发主体 | 代表性最新模型 | 简要介绍 |
| ---- | ---- | ---- | ---- |
| GPT 系列 | OpenAI（美国） | GPT‑6.3 Astra、o4‑mini、GPT‑OSS | 国际标杆闭源旗舰，原生多模态、视频音频输入、计算机操作、Agent 能力强；GPT‑OSS 为开源版本，适合开发者二次开发 |
| Claude 系列 | Anthropic（美国） | Claude Opus 5.6、Claude Sonnet 5.6 | 主打长上下文、严谨推理、文档深度分析、前端可视化与代码仿真，安全对齐能力突出 |
| Gemini 系列 | Google DeepMind（美国） | Gemini 4 Carbon、Gemini 4 Neon、Gemma 开源系列 | 谷歌自研多模态大模型，深度结合搜索、Google 生态；Gemma 面向开源社区，适合本地部署 |
| Grok 系列 | xAI → SpaceXAI → SpaceXSI（美国） | Grok 4.7 | 风格活泼，实时信息能力强，原生对接 X（Twitter），适合时事、创意、对话类场景 |
| Meta 大模型系列 | Meta AI（美国） | Muse Wonder、Llama 4 系列 | 开源生态极强，Llama 广泛被社区二次微调；Muse 为新一代闭源 API 旗舰，兼顾 Agent、多模态 |
| Mistral 系列 | Mistral AI（法国） | Mistral Large 4、Devstral | 欧洲头部，兼顾高性能开源权重与商用 API，速度快、性价比高，代码与推理表现均衡 |
| Command 系列 | Cohere（加拿大） | Command R+、Aya 多语言系列 | 企业检索增强 RAG 与多语种是强项，Aya 系列支持大量小语种 |
| Amazon Nova 系列 | Amazon（美国） | Nova Pro、Nova Lite | 亚马逊自研，深度集成 AWS 云生态，面向企业业务、知识库、多模态应用 |
