<h2 align="left">盛成 · Sheng Cheng</h2>

**数据分析 / AI 应用开发** · 利兹大学城市数据科学与分析硕士（QS 77，2027.09 毕业） · 安徽建筑大学城乡规划本科（GPA 前 5%）

让数据回答业务问题，让 AI 应用在真实业务中可控、可靠地运行。

[![Portfolio](https://img.shields.io/badge/作品集-chengshengsean--debug.github.io-1f6f8b?style=flat-square)](https://chengshengsean-debug.github.io)
[![Email](https://img.shields.io/badge/Email-chengsheng.sean%40gmail.com-8a4b2a?style=flat-square)](mailto:chengsheng.sean@gmail.com)
![Status](https://img.shields.io/badge/实习-立即到岗%20·%206%20个月-2f7d4f?style=flat-square)

---

### 💼 实习经历

**中国电信 · AI 数据分析师** · 2026.07 – 2026.09

- **存量用户价值洞察与精准经营**：基于千万级融合套餐用户多维行为数据，用 SQL 完成跨表关联与特征提取，构建价值分层模型、多层级筛选漏斗与风险过滤规则引擎，输出可执行的营销名单与经营建议
- **离网用户流失原因分析**：整合派单记录、协议状态与语音 / 流量 / 宽带使用数据，基于 Python 构建月度离网分析流程与流失原因标签体系
- **AI 智能陪练平台**：基于 TeleAgent 大模型，负责知识切片与向量化、RAG 检索增强、多轮对练数据与 Prompt 编排，参与能力评估评分体系设计

### 🤖 AI 应用开发项目

| 项目 | 做了什么 | 结果 | 技术栈 |
|---|---|---|---|
| [AI 学习伙伴](https://github.com/chengshengsean-debug/ai-agent-course-tutor) · [Demo](https://chengshengsean-debug.github.io/demos/tutor/) | LangGraph 问答状态图：有据回答 / 改写重检 / 主动拒答三条路径，CoursePack 课程包与学习者掌握度模型 | 后端 161 项测试通过，QA 评估 4/4；修复测试替身掩盖的无界重生成缺陷 | LangGraph · Chroma · FastAPI · React |
| [MiniClaw Agent Harness](https://github.com/chengshengsean-debug/miniclaw-agent-harness) · [Demo](https://chengshengsean-debug.github.io/demos/miniclaw/) | 不依赖 Agent 框架的终端 Agent 运行时：显式状态机、能力声明式权限、沙箱副本 + /apply、Checkpoint 恢复 | 516 项测试通过，离线评测 10/10，运行时仅依赖 httpx | Python · httpx · SSE |
| [MCP 多工具 ReAct Agent](https://github.com/chengshengsean-debug/mcp-react-agent) · [Demo](https://chengshengsean-debug.github.io/demos/mcp-agent/) | 通义千问 + LangGraph ReAct，通过 MCP 接入天气、文件、地图工具；自研 2 个 MCP Server | 新增工具不改主链路；50 并发会话隔离；19 项端到端测试 | LangGraph · MCP · FastAPI · Vue 3 |
| [Milvus RAG 知识库问答](https://github.com/chengshengsean-debug/milvus-rag-qa) · [Demo](https://chengshengsean-debug.github.io/demos/rag-kb/) | 多格式私有文档按内容识别解析，云端 + 本地双向量与熔断降级，相似度阈值拦截低质量召回 | 回答可点击溯源到页码 / 行号；18 项 pytest | Milvus · Flask · Vue 3 |

### 📊 数据分析 / 建模项目

| 项目 | 做了什么 | 结果 | 技术栈 |
|---|---|---|---|
| [Cookie Cats A/B 实验](https://github.com/chengshengsean-debug/cookie-cats-ab-test) · [Demo](https://chengshengsean-debug.github.io/demos/ab-test/) | 9 万玩家关卡门槛实验：SRM、z 检验 + Newcombe CI、Bootstrap、Mann-Whitney U、功效 / MDE | 7 日留存下降 0.82pp（p = 0.002），建议不上线 | SciPy · statsmodels |
| [车险理赔概率预测](https://github.com/chengshengsean-debug/insurance-claim-prediction) | 59.5 万保单、正负比 1:26 的不平衡分类；折内目标编码，10 折 XGBoost 与概率校准 | 识别「先 SMOTE 后交叉验证」泄露，留出集 AUC 0.627；风险最高 10% 理赔率为均值 2.0 倍 | XGBoost · scikit-learn |
| [Yelp 平台多维数据分析](https://github.com/chengshengsean-debug/yelp-review-analytics) | 526 万条评论分块读取，从供给、内容、用户、时间、单店口碑五个维度分析 | 前 10% 用户贡献 68% 评论；修复 elite 字段导致的分组颠倒 | pandas · NLTK · folium |
| [重庆岸线生态敏感性](https://github.com/chengshengsean-debug/chongqing-shoreline-sensitivity) | 本科 ArcGIS 研究的 Python 复现：7 因子 AHP 栅格叠加 + 300 次权重扰动 | 平均像元稳定度 0.76；因子方向修正后 83% 像元改变等级 | GeoPandas · Rasterio |

### 🛠 技术栈

- **数据分析**：SQL · Python（pandas / NumPy）· R · A/B 测试 · 假设检验 · 用户分群 · 留存与流失分析 · Tableau / Power BI
- **AI 应用开发**：LangGraph · ReAct · MCP · RAG（Milvus / Chroma）· Prompt 工程 · 离线评测 · FastAPI / Flask · Vue 3 / React
- **空间分析**：ArcGIS / QGIS · GeoPandas · 核密度 · 空间自相关

---

<sub>English: MSc Urban Data Science & Analytics at the University of Leeds (graduating Sept 2027), ex-China Telecom AI data analyst intern. Looking for data analytics / AI application development internships — available now for 6 months. Portfolio: <a href="https://chengshengsean-debug.github.io">chengshengsean-debug.github.io</a></sub>
