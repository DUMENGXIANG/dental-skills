# 🦷 杜医生的 WorkBuddy 技能库 · Dr. Du's WorkBuddy Skills

> 已安装到 WorkBuddy 的 **35 个 AI 技能（Skills）**，按「口腔临床 / 论文科研 / 学习病历」三类组织。
> 35 AI skills installed in WorkBuddy, organized into three categories. All credits go to the original authors — see `licenses/` and `SOURCES.md`.

## 📂 目录结构 · Structure

### 01-口腔临床与证据 · Dental Clinical & Evidence（10 个）

| 技能 | 用途 | 来源 |
|---|---|---|
| `yayi-dazi` | 中文口腔问诊分流与预评估 | [yayi-dazi](https://github.com/ianisgoingtobebigone/yayi-dazi) |
| `clinical-evidence-reviewer` | 证据体评价（GRADE 分级、指南现状） | [dental-ai-skills](https://github.com/Tuminha/dental-ai-skills) |
| `research-critic` | 单篇论文批判性审读 | dental-ai-skills |
| `dental-evidence-retriever` | 牙科临床证据实时检索 | dental-ai-skills |
| `dental-paper-fetch` | 牙科论文抓取 | dental-ai-skills |
| `dental-statistical-forensics` | 牙科论文统计方法核查 | dental-ai-skills |
| `dental-evidence-report-artifact` | 生成证据报告 | dental-ai-skills |
| `dental-content-creator` | 口腔科普内容创作 | dental-ai-skills |
| `dental-author-disclosures` | 作者利益披露核查 | dental-ai-skills |
| `dental-image-generator` | 牙科图像生成 | dental-ai-skills |

### 02-论文写作与科研 · Paper Writing & Research（20 个）

| 技能 | 用途 | 来源 |
|---|---|---|
| `systematic-review` | 系统综述流程 | [medical-research-skills](https://github.com/aipoch/medical-research-skills) |
| `sample-size-power-calculator` | 样本量与检验效能计算 | medical-research-skills |
| `method-writing` / `discussion-section-architect` / `abstract-trimmer` | 论文章节写作 | medical-research-skills |
| `medical-translation` | 医学翻译 | medical-research-skills |
| `nsfc-grant-writer` | 国自然标书写作 | medical-research-skills |
| `cover-letter-generator` | 投稿信生成 | medical-research-skills |
| `find-paper-references` | 参考文献查找 | medical-research-skills |
| `conference-abstract-adaptor` / `poster-layout-planner` | 会议摘要与海报 | medical-research-skills |
| `literature-review` / `paper-narrative` | 文献综述与叙事线 | [AcademicForge](https://github.com/HughYau/AcademicForge) |
| `figure-composer` / `figure-style` / `scientific-visualization` | 科研图表 | AcademicForge |
| `pdf-explore` | PDF 文献探索 | AcademicForge |
| `research-writing-skill` / `scientific-toolkit-skill` / `office-academic-skill` | 学术全流程聚合技能 | [codex-claude-academic-skills](https://github.com/zLanqing/codex-claude-academic-skills) |

### 03-学习与病历 · Learning & Records（5 个）

| 技能 | 用途 | 来源 |
|---|---|---|
| `anatomy-quiz-master` | 解剖知识自测出题 | medical-research-skills |
| `anki-card-creator` | 记忆卡片生成 | medical-research-skills |
| `clinical-decision-support` | 临床决策支持 | medical-research-skills |
| `medical-scribe-dictation` | 病历口述转写 | medical-research-skills |
| `paper-search` | PubMed/arXiv 等 20+ 源论文检索下载 | [paper-search-mcp](https://github.com/openags/paper-search-mcp) |

## ⚖️ 许可与致谢 · License & Credits

各来源许可原文见 [`licenses/`](./licenses/)，逐技能来源映射见 [`SOURCES.md`](./SOURCES.md)。
`dental-ai-skills`、`medical-research-skills`、`paper-search-mcp`、`codex-claude-academic-skills` 为 MIT 许可；`yayi-dazi` 与 `AcademicForge` 为自定义许可，使用前请阅读其原文。

> 安全说明：安装前已对全部 35 个技能做安全扫描；其中一处外部 `curl | bash` 安装命令已替换为安全提示（见 `scientific-toolkit-skill/references/`）。

## 🚀 如何使用 · Usage

将任意技能目录（含 `SKILL.md`）放入 WorkBuddy 技能目录（`~/.codebuddy/skills/` 或 `~/.workbuddy/skills/`），即可在对话中按需触发。

> ⚠️ 免责声明：技能内容来自开源社区，仅供学习与研究辅助，不构成诊疗建议；临床决策须由具备资质的医师独立作出。

---

**相关项目**：
- [ortho-engine 正畸定量决策引擎](https://github.com/DUMENGXIANG/ortho-engine)（[在线使用](https://dumengxiang.github.io/ortho-engine/)）
- [implant-engine 种植治疗决策树](https://github.com/DUMENGXIANG/implant-engine)（[在线使用](https://dumengxiang.github.io/implant-engine/)）
- [个人主页](https://github.com/DUMENGXIANG)
