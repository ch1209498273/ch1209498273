# 芦金宇 · AI 产品 / 项目与大模型解决方案交付

> **“市面上的培训系统回答‘这次培训做了吗’，我们回答‘这个分数后来被谁改过，依据是什么’。”**
> **“大多数 RAG 的问题不是答不出来，是答得太像真的；规则确定性的事情，绝不下放给概率模型。”**

天津大学计算机工学硕士 ｜ 软考中级·系统集成项目管理工程师 ｜ CPA 专业阶段 3 科通过（战略 / 经济法 / 审计）

- **企业级核心交付底座**：曾任职 **中国移动集团信息技术中心**（3 年半），负责计费、订单、CRM 等核心系统需求统筹与生产发布，累计组织 **120+ 次生产版本发布**，变更成功率保持 **99.5% 以上**。
- **医疗 AI 从 0 到 1 云端落地**：2026 年 3 月起主导两套医疗 AI 应用架构设计与腾讯云全栈交付，覆盖 **14 家中心、350+ 医护人员**。
- **行业技术沉淀**：[CSDN 认证人工智能领域专家](https://blog.csdn.net/ch1209498273?type=blog)（289 篇原创文章，全网访问量 **163 万+**）。
- **求职状态**：在职看全职机会（AI 产品经理 / AI 项目与解决方案交付），确认录用后可按约办理交接到岗。

---

## 两个正在云端演进的核心 AI 系统

### 1. [keryo-training-showcase](https://github.com/ch1209498273/keryo-training-showcase) · 血透中心医护培训考核平台

> **技术栈**：Java 17 · Spring Boot 3.2 · Vue 3 · MySQL 8.4 (V104) · Redis

- **AI 命题与四道服务端硬闸**：把 5 个模型工具砍成 2 个（`search_fragments` / `get_fragment_full`），将结构校验、逐字引用比对、敏感词与适用范围校验、批次题型配比校验收归服务端代码执行；含人工复核单组命题由 40–60 分钟缩至 **5 分钟以内**（Agent 单题 ≈ ¥0.0016，调用量降 35%）。
- **全链路审计与最新演进（2026-11 ~ 12）**：完成 **V91–V104 库表平滑迁移**与“改分三红线”审计（AI 建议分与人工复核分分列存储、库层触发器禁删审计日志）；上线双口径达标率看板与 AI 观测看板（279 次调用按用途拆账），并推进配套讲义 **v2 逐页讲稿对齐与 TTS 草稿音频预生成**。
- **可运行参考实现**：[`eval/`](https://github.com/ch1209498273/keryo-training-showcase/blob/main/eval/README.md) 附四道硬闸与整批降级实现，[`audit/`](https://github.com/ch1209498273/keryo-training-showcase/blob/main/audit/README.md) 附哈希链篡改检测实现。

<img src="assets/keryo_platform_architecture_202612.png" alt="血透中心医护培训考核平台全栈架构与四道硬闸" width="100%">

---

### 2. [medical-rag-assistant-showcase](https://github.com/ch1209498273/medical-rag-assistant-showcase) · 血液净化临床循证决策支持系统 (CDSS / RAG)

> **技术栈**：React 19 · TypeScript · FastAPI · Qdrant · BGE-M3 / Reranker · SQLite · Nginx

- **证据约束与产品克制**：将 8 册专科规程重构为 **1,200+ 条可溯源切片**，物理隔离未生效在途草案；确立“有据作答、资料不足拒答、纠正错误前提”三态边界；固定 30 题实验拒绝“以敢编换多答”果断回滚。
- **Claims-first 核验与云端演进（2026-11 ~ 12）**：已部署 **Prompt 健康闸门与 1% 灰度框架**，线上启用 **Claims-first 逐条声明核验、Evidence Judge 证据裁判**与工作草稿呈现（Claims-first 发布批次工程 UAT **1,779 项检查 100% PASS**）；快路径与提示词缓存削减 **62% 输入 Token 开销**。
- **可运行参考实现**：[`eval/`](https://github.com/ch1209498273/medical-rag-assistant-showcase/blob/main/eval/README.md) 附逐 claim 核验与边界门禁的脱敏实现。

<table>
  <tr>
    <td width="50%"><img src="assets/rag_system_architecture_202612.png" alt="CDSS 系统架构" width="100%"></td>
    <td width="50%"><img src="assets/rag_boundary_matrix_202612.png" alt="来源层级与引用核验正交矩阵" width="100%"></td>
  </tr>
</table>

---

## 开源生态与跨端产品矩阵

| 项目 | 定位与技术形态 | 最新进展与核心实绩 |
| :--- | :--- | :--- |
| **[ds-animations](https://github.com/ch1209498273/ds-animations)** | 《数据结构》交互算法动画课件（全 8 章 60 模块） | **v3.27 已云端托管上线**；单文件零依赖、**1,009 项正确性断言**逐帧通过 |
| **血管通路穿刺仿真实操课件** | 专科临床技能仿真训练（B 超引导 · 17 工位演练） | **12-01 视觉 v2 升级并上线在线管理版**；50 互动关卡 / 193 步 / 34 fps 仿真成像 |
| **[XiTing · 息屏听剧](https://github.com/ch1209498273/XiTing)** | 独立开源 Android 工具（Kotlin / GitHub Actions CI） | **v6.2.1**；拆解竞品打造 **1.3 MB、零联网权限、防误触重锁、来电撤幕** |
| **[ai-lesson-prep](https://github.com/ch1209498273/ai-lesson-prep)** | 大学教师备课全流程 AI 技能包（MIT 开源） | 课表截图 → 授课表 → 教案 → 讲稿课件全链路生成 |

---

## 我的产品判断

- **单一指标的提升如果伴随端到端下降，它不是提升，是把问题往下游推。**
- **工具不是越多越 Agent；动作空间越大，越难收敛、越难审计、越贵。**
- **用户永远不该看到“尚未验证”的答案；引用命中不等于结论由原文推出，更不等于适用于当前患者。**
- **一个不能被追问的数字，是负资产。**（先冻结评测集，再迭代；真实计量缺失宁可如实披露，绝不估算补齐。）

---

## 联系与交流

📮 **1209498273@qq.com** ｜ 📱 **17695964911** ｜ 📍 **武汉**（看全职机会，可按约到岗）
