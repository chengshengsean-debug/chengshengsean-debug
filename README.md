## 你好，我是盛成 (Sheng Cheng) 👋

**数据分析 / AI 应用开发** · University of Leeds 数据科学硕士（MSc Data Science） · 前中国电信 AI 数据分析实习生

用数据回答业务问题，用大模型搭出能落地的应用。城乡规划本科背景，擅长把空间与业务视角带进数据分析。

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28) ![statsmodels](https://img.shields.io/badge/statsmodels-4051B5) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000) ![Milvus](https://img.shields.io/badge/Milvus-00A1EA?logo=milvus&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white)

### 📌 代表项目

| 项目 | 做了什么 | 关键结果 / 亮点 | 技术栈 |
|---|---|---|---|
| **[Yelp 评论数据分析](https://github.com/chengshengsean-debug/yelp-review-analytics)** | 对 526 万条评论、17 万商户做 EDA + NLP，回答平台关心的业务问题 | 发现前 10% 用户贡献 68% 的评论；单店差评集中在收费与排队而非菜品；修复了精英用户分组颠倒的数据 bug | pandas · seaborn · folium · NLTK |
| **[Cookie Cats A/B 实验](https://github.com/chengshengsean-debug/cookie-cats-ab-test)** | 9 万玩家的完整 A/B 实验分析：SRM 检查、z 检验、Bootstrap、功效/MDE、Hash 分流 | 关卡门槛后移使 7 日留存显著下降 0.82pp（p=0.002），建议不上线 | SciPy · statsmodels |
| **[车险理赔概率预测](https://github.com/chengshengsean-debug/insurance-claim-prediction)** | 59.5 万保单、正负比 1:26 的不平衡分类，为 89 万保单输出理赔概率与风险分层 | 发现并修正原方案“先 SMOTE 再交叉验证”的数据泄露（AUC 虚高 0.855→真实 0.627）；高风险 10% 保单理赔率为平均 2.0 倍 | XGBoost · imbalanced-learn · scikit-learn |
| **[MCP 多工具 ReAct 智能体](https://github.com/chengshengsean-debug/mcp-react-agent)** | 通义千问 + LangGraph ReAct Agent，通过 MCP 统一接入天气、文件、地图等工具，全栈交付 | 新增工具零改动主链路；会话隔离经 50 并发请求验证；19 个离线端到端测试 + CI | LangGraph · MCP · FastAPI · Vue 3 |
| **[Milvus RAG 知识库问答](https://github.com/chengshengsean-debug/milvus-rag-qa)** | 多格式私有文档入库与问答，回答带可点击的引用溯源 | 云端/本地双向量降级 + 熔断；置信度拦截降低幻觉；中英文整句切分 | Milvus · Flask · Vue 3 |

### 💼 经历
- **中国电信 · AI 数据分析实习**：用户分群、流失分析（SQL / Python）
- **University of Leeds · MSc Data Science**（在读）
- **安徽建筑大学 · 城乡规划 本科**

### 📫 联系方式
📧 chengsheng.sean@gmail.com · 🔎 正在寻找 **数据分析 / AI 应用开发** 相关岗位（2027 年回国）

<sub>English: MSc Data Science student at the University of Leeds, ex-China Telecom AI data-analysis intern. Looking for data analyst / AI application engineer roles in China from 2027. The four projects above are documented in English and Chinese.</sub>
