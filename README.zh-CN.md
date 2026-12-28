<div align="right">

[English](README.md) | **中文**

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="data-label icon">
<br/>

<h1>DataLabel</h1>

<h3>零服务器人机协同标注框架</h3>

<p><strong>LLM 预标注 · 多标注者一致性分析 · 离线 HTML 界面</strong><br/>
<em>生成独立离线 HTML 标注页面，支持 LLM 预标注、多策略合并与 IAA 一致性评估</em></p>

[![CI](https://github.com/knowlyr/data-label/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/data-label/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-datalabel?color=blue)](https://pypi.org/project/knowlyr-datalabel/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-datalabel?color=green)](https://pypi.org/project/knowlyr-datalabel/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP](https://img.shields.io/badge/MCP-12_Tools%20·%206_Resources%20·%203_Prompts-purple.svg)](#mcp-服务器)
[![Annotation Types](https://img.shields.io/badge/Annotation_Types-5-orange.svg)](#标注类型)
[![LLM Providers](https://img.shields.io/badge/LLM_Providers-3-red.svg)](#llm-辅助标注)

[官网介绍](https://knowlyr.com/opensource/data-label.html) · [安装](#安装) · [快速开始](#快速开始) · [标注类型](#标注类型) · [LLM 辅助标注](#llm-辅助标注) · [MCP 服务器](#mcp-服务器) · [架构](#架构) · [形式化框架](#形式化框架) · [生态系统](#生态系统) · [参考文献](#参考文献)

</div>

---

**DataLabel**（`knowlyr-datalabel`）是零服务器数据标注工具，可生成单个独立 HTML 文件，浏览器直接打开即可离线标注（基于 `localStorage` 断点续标）。支持 5 种标注类型、LLM 预标注与指南生成、多策略合并、可视化仪表盘以及多指标 IAA 一致性分析（Cohen's $\kappa$、Fleiss' $\kappa$、Krippendorff's $\alpha$）。

## 安装

```bash
pip install knowlyr-datalabel
```

<details>
<summary>可选依赖</summary>

```bash
pip install knowlyr-datalabel[mcp]      # MCP 服务器
pip install knowlyr-datalabel[llm]      # LLM 分析 (Kimi/OpenAI)
pip install knowlyr-datalabel[llm-all]  # LLM 分析 (含 Anthropic)
pip install knowlyr-datalabel[all]      # 全部功能
```

</details>

## 快速开始

### CLI

```bash
# 1. 创建独立 HTML 标注界面
knowlyr-datalabel create schema.json tasks.json -o annotator.html

# 2. 可选：先用 LLM 批量预标注
knowlyr-datalabel prelabel schema.json tasks.json -o pre.json -p moonshot

# 3. 浏览器打开 annotator.html 离线完成标注并导出结果

# 4. 合并多标注员结果并计算 IAA
knowlyr-datalabel merge ann1.json ann2.json ann3.json -o merged.json

# 5. 生成离线进度与一致性仪表盘
knowlyr-datalabel dashboard ann1.json ann2.json -o dashboard.html
```

也可以直接从 DataRecipe 分析结果生成标注界面：

```bash
knowlyr-datalabel generate ./analysis_output/my_dataset/
```

<details>
<summary>Schema 格式示例</summary>

```json
{
  "project_name": "我的标注项目",
  "fields": [
    {"name": "instruction", "display_name": "指令", "type": "text"},
    {"name": "response", "display_name": "回复", "type": "text"}
  ],
  "scoring_rubric": [
    {"score": 1, "label": "优秀", "description": "回答完整准确"},
    {"score": 0.5, "label": "一般", "description": "回答基本正确"},
    {"score": 0, "label": "差", "description": "回答错误或离题"}
  ]
}
```

</details>

<details>
<summary>Python SDK</summary>

```python
from datalabel import AnnotatorGenerator, ResultMerger

# 生成标注界面
gen = AnnotatorGenerator()
gen.generate(schema=schema, tasks=tasks, output_path="annotator.html")

# 合并标注结果
merger = ResultMerger()
result = merger.merge(["ann1.json", "ann2.json"], output_path="merged.json", strategy="majority")
print(f"一致率: {result.agreement_rate:.1%}")

# 计算 IAA
metrics = merger.calculate_iaa(["ann1.json", "ann2.json", "ann3.json"])
print(f"Fleiss' κ: {metrics['fleiss_kappa']:.3f}")
print(f"Krippendorff's α: {metrics['krippendorff_alpha']:.3f}")
```

</details>

---

## 核心创新

### 1. 零服务器离线 HTML 标注界面

生成的 HTML 文件内嵌所有样式、脚本与任务数据，标注进度自动保存在 `localStorage`：
- **零运维分发**：直接把单个 HTML 发给标注员即可开工。
- **离线可用**：内网与无网环境下同样正常使用。
- **高效交互**：支持暗黑模式、快捷键（`←` `→`、数字键、`Ctrl+Z` 撤销）、任务侧边栏、分页（25/50/100/200）与搜索过滤，可承载 1,000+ 任务。

### 2. 多指标一致性分析与结果合并

内置 Cohen's $\kappa$（双人）、Fleiss' $\kappa$（多人名义变量）与 Krippendorff's $\alpha$（多人且支持缺失值），输出两两一致矩阵与分歧任务列表：

```bash
knowlyr-datalabel iaa ann1.json ann2.json ann3.json
```

支持 `majority`、`average`、`strict` 三种合并策略（排序采用 Borda 计数、多选支持交集/并集，`strict` 模式下未一致项自动标记 `needs_review`），并配套冲突裁决工具（多数投票、专家优先、最长回答）。

### 3. 可视化分析仪表盘

从标注结果生成同样零依赖、离线可用的 HTML 仪表盘，包含概览卡片、标注员进度条、SVG 标签分布柱状图、Cohen's $\kappa$ 一致性热力图、可搜索分歧表与按天统计趋势图。

---

## 标注类型

通过 Schema 中的 `annotation_config` 配置 5 种主流标注场景：

| 类型 | 标签空间 | 适用场景 |
|:---|:---|:---|
| 评分 (Scoring) | $\mathbb{R}$ | 质量评分、相关性打分 |
| 单选 (Single Choice) | $C$ | 情感分类、意图识别 |
| 多选 (Multi Choice) | $2^C$ | 多标签分类、属性标注 |
| 文本 (Text) | $\Sigma^*$ | 翻译、纠错、改写 |
| 排序 (Ranking) | $S_k$ | 偏好排序、RLHF 比较 |

<details>
<summary>5 种标注类型 JSON 配置详情</summary>

### 1. 评分 Scoring（默认）

```json
{
  "scoring_rubric": [
    {"score": 1, "description": "优秀"},
    {"score": 0.5, "description": "一般"},
    {"score": 0, "description": "差"}
  ]
}
```

### 2. 单选 Single Choice

```json
{
  "annotation_config": {
    "type": "single_choice",
    "options": [
      {"value": "positive", "label": "正面"},
      {"value": "negative", "label": "负面"},
      {"value": "neutral", "label": "中性"}
    ]
  }
}
```

### 3. 多选 Multi Choice

```json
{
  "annotation_config": {
    "type": "multi_choice",
    "options": [
      {"value": "informative", "label": "信息丰富"},
      {"value": "accurate", "label": "准确"},
      {"value": "fluent", "label": "流畅"}
    ]
  }
}
```

### 4. 文本 Text

```json
{
  "annotation_config": {
    "type": "text",
    "placeholder": "请输入翻译...",
    "max_length": 500
  }
}
```

### 5. 排序 Ranking

```json
{
  "annotation_config": {
    "type": "ranking",
    "options": [
      {"value": "a", "label": "结果A"},
      {"value": "b", "label": "结果B"},
      {"value": "c", "label": "结果C"}
    ]
  }
}
```

</details>

---

## LLM 辅助标注

支持三个 LLM Provider：

| Provider | 环境变量 | 默认模型 |
|:---|:---|:---|
| Moonshot (Kimi) | `MOONSHOT_API_KEY` | `moonshot-v1-8k` |
| OpenAI | `OPENAI_API_KEY` | `gpt-4o-mini` |
| Anthropic | `ANTHROPIC_API_KEY` | `claude-sonnet-4-20250514` |

```bash
# 批量预标注
knowlyr-datalabel prelabel schema.json tasks.json -o pre.json -p moonshot
knowlyr-datalabel prelabel schema.json tasks.json -o pre.json -p openai -m gpt-4o-mini --batch-size 10

# 单人质量检查或多人分歧分析
knowlyr-datalabel quality schema.json ann1.json ann2.json -o report.json

# 根据 Schema 与样例自动生成标注指南
knowlyr-datalabel gen-guidelines schema.json -t tasks.json -o guidelines.md -l zh
```

---

## MCP 服务器

```json
{
  "mcpServers": {
    "knowlyr-datalabel": {
      "command": "uv",
      "args": ["--directory", "/path/to/data-label", "run", "python", "-m", "datalabel.mcp_server"]
    }
  }
}
```

### 工具 Tools (12)

| 工具 | 说明 |
|:---|:---|
| `generate_annotator` | 从 DataRecipe 分析结果生成标注界面 |
| `create_annotator` | 从 Schema 和任务创建标注界面 |
| `merge_annotations` | 合并多个标注结果 |
| `calculate_iaa` | 计算标注员间一致性 |
| `validate_schema` | 验证 Schema 和任务数据格式 |
| `export_results` | 导出为 JSON/JSONL/CSV |
| `import_tasks` | 导入任务数据 |
| `generate_dashboard` | 生成进度仪表盘 HTML |
| `llm_prelabel` | LLM 自动预标注 |
| `llm_quality_analysis` | LLM 标注质量分析 |
| `llm_gen_guidelines` | LLM 标注指南生成 |
| `adjudicate` | 冲突裁决 |

### 资源 Resources (6) · 提示词 Prompts (3)

| 资源 | 提示词 |
|:---|:---|
| `datalabel://schemas/{type}` — 5 种 Schema 模板 | `create-annotation-schema` — 引导生成 Schema |
| `datalabel://reference/annotation-types` — 标注类型说明 | `review-annotations` — 分析标注质量 |
| | `annotation-workflow` — 完整工作流引导 |

---

## CLI 参考与 Docker

<details>
<summary>完整命令列表</summary>

| 命令 | 功能 |
|:---|:---|
| `knowlyr-datalabel create <schema> <tasks> -o <out>` | 创建标注界面 |
| `knowlyr-datalabel create ... --page-size 100` | 自定义分页 |
| `knowlyr-datalabel create ... -g guidelines.md` | 附带标注指南 |
| `knowlyr-datalabel generate <dir>` | 从 DataRecipe 结果生成 |
| `knowlyr-datalabel merge <files...> -o <out>` | 合并标注结果 |
| `knowlyr-datalabel merge ... -s majority\|average\|strict` | 指定合并策略 |
| `knowlyr-datalabel iaa <files...>` | 计算标注一致性 |
| `knowlyr-datalabel dashboard <files...> -o <out>` | 生成仪表盘 |
| `knowlyr-datalabel validate <schema> [-t tasks]` | 验证格式 |
| `knowlyr-datalabel export <file> -o <out> -f json\|jsonl\|csv` | 导出转换 |
| `knowlyr-datalabel import-tasks <file> -o <out>` | 导入任务 |
| `knowlyr-datalabel prelabel <schema> <tasks> -o <out>` | LLM 预标注 |
| `knowlyr-datalabel quality <schema> <results...>` | LLM 质量分析 |
| `knowlyr-datalabel gen-guidelines <schema> -o <out>` | LLM 指南生成 |

</details>

<details>
<summary>Docker 运行方式</summary>

```bash
docker build -t knowlyr-datalabel .

docker run --rm -v $(pwd):/data knowlyr-datalabel \
  create schema.json tasks.json -o annotator.html

docker run --rm -v $(pwd):/data knowlyr-datalabel \
  merge ann1.json ann2.json -o merged.json
```

</details>

---

## 架构

```mermaid
graph LR
    S["Schema<br/>定义"] --> P["LLM 预标注<br/>（可选）"]
    P --> G["HTML 生成器<br/>独立文件"]
    G --> B["浏览器<br/>离线标注"]
    B --> R["结果<br/>JSON/JSONL/CSV"]
    R --> Q["质量分析<br/>LLM 分析"]
    R --> M["合并<br/>3 种策略"]
    M --> IAA["IAA 指标<br/>κ / α"]
    M --> D["仪表盘<br/>HTML 报告"]

    style G fill:#0969da,color:#fff,stroke:#0969da
    style M fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style IAA fill:#2da44e,color:#fff,stroke:#2da44e
    style D fill:#e5534b,color:#fff,stroke:#e5534b
    style S fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style P fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style B fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style R fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Q fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

### 标注管线

| 步骤 | 命令 | 产出 |
|:---|:---|:---|
| 1. 生成指南 | `knowlyr-datalabel gen-guidelines schema.json` | `guide.md`（可选） |
| 2. LLM 预标注 | `knowlyr-datalabel prelabel schema.json tasks.json` | `pre.json`（可选） |
| 3. 生成界面 | `knowlyr-datalabel create schema.json tasks.json` | `annotator.html` |
| 4. 分发标注 | 发送 HTML 给标注员 | 浏览器中完成标注 |
| 5. 收集结果 | 标注员导出 JSON/JSONL/CSV | `results_*.json` |
| 6. 质量分析 | `knowlyr-datalabel quality schema.json results_*.json` | `report.json`（可选） |
| 7. 合并分析 | `knowlyr-datalabel merge results_*.json` | `merged.json` + IAA |
| 8. 进度仪表盘 | `knowlyr-datalabel dashboard results_*.json` | `dashboard.html` |

---

## 问题陈述

数据标注流程通常面临三个痛点：

| 根本性问题 | 形式化定义 | 现有工具局限 | DataLabel 的方法 |
|:---|:---|:---|:---|
| **部署壁垒** | 标注平台需要服务器、数据库与运维环境，部署成本高于标注本身 | 重量级标注平台依赖容器栈与后台服务 | 零服务器：生成独立 HTML，浏览器直接打开，离线可用 |
| **冷启动延迟** | 标注员从零开始标注，前期效率低，标注指南编写耗时 | 缺少预标注和指南生成能力 | LLM 预标注 + 自动指南生成，人工从校准而非从零开始 |
| **质量黑箱** | 标注质量缺少量化指标，分歧处理凭经验，一致性 $\kappa$ 未知 | 基础工具不提供 IAA，或仅支持两人比较 | 多指标一致性分析（Cohen's / Fleiss' $\kappa$ / Krippendorff's $\alpha$）+ LLM 分歧分析 + 可视化仪表盘 |

---

## 形式化框架

### 标注模型

标注任务形式化为四元组 $\mathcal{L} = \langle X, Y, A, \phi \rangle$：

| 符号 | 定义 | 说明 |
|:---|:---|:---|
| $X = \{x_1, \ldots, x_n\}$ | 待标注样本集 | 由 Schema 定义字段结构 |
| $Y$ | 标签空间 | $Y \in \{\mathbb{R}, C, 2^C, \Sigma^*, S_k\}$，对应 5 种标注类型 |
| $A = \{a_1, \ldots, a_m\}$ | 标注者集合 | 人工标注者 + LLM 预标注者 |
| $\phi: X \times A \to Y$ | 标注函数 | $\phi(x, a)$ 为标注者 $a$ 对样本 $x$ 的标签 |

### 标注者间一致性 (IAA)

**Cohen's Kappa**（两标注者）：

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$

其中 $p_o$ 为观测一致率，$p_e$ 为随机一致率。$\kappa > 0.8$ 表示高度一致，$\kappa < 0.4$ 表示标注指南需修订。

**Fleiss' Kappa**（多标注者名义变量）：

$$\kappa_F = \frac{\bar{P} - \bar{P}_e}{1 - \bar{P}_e}, \quad \bar{P} = \frac{1}{N} \sum_i P_i, \quad P_i = \frac{1}{n(n-1)} \sum_k n_{ik}(n_{ik} - 1)$$

**Krippendorff's Alpha**（支持缺失数据、多类型量表）：

$$\alpha = 1 - \frac{D_o}{D_e}$$

其中 $D_o$ 为观测不一致度，$D_e$ 为期望不一致度。

### 合并策略

| 策略 | 评分 | 单选 | 多选 | 排序 |
|:---|:---|:---|:---|:---|
| **Majority** | 众数 | 众数 | 交集/并集 | Borda 计数 |
| **Average** | 算术平均 | 众数 | 交集/并集 | Borda 计数 |
| **Strict** | 全一致 | 全一致 | 全一致 | 全一致 |

Strict 模式下未达一致的任务自动标记为 `needs_review`，进入冲突裁决流程。

---

## 生态系统

<details>
<summary>架构图</summary>

```mermaid
graph LR
    Radar["Radar<br/>数据发现"] --> Recipe["Recipe<br/>逆向分析"]
    Recipe --> Synth["Synth<br/>数据合成"]
    Recipe --> Label["Label<br/>数据标注"]
    Synth --> Check["Check<br/>质量验证"]
    Label --> Check
    Check --> Audit["Audit<br/>模型审计"]
    Crew["Crew<br/>协商引擎"]
    Agent["Agent<br/>RL 框架"]
    ID["ID<br/>身份运行时"]
    Crew -.->|能力定义| ID
    ID -.->|身份 + 记忆| Crew
    Crew -.->|轨迹 + 奖励| Agent
    Agent -.->|优化策略| Crew

    style Label fill:#0969da,color:#fff,stroke:#0969da
    style Crew fill:#2da44e,color:#fff,stroke:#2da44e
    style Agent fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style ID fill:#e5534b,color:#fff,stroke:#e5534b
    style Radar fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Recipe fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Synth fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Check fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Audit fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

</details>

| 层 | 项目 | 说明 | 仓库 |
|:---|:---|:---|:---|
| 发现 | **AI Dataset Radar** | 数据集竞争情报、趋势分析 | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| 分析 | **DataRecipe** | 逆向分析、Schema 提取、成本估算 | [GitHub](https://github.com/knowlyr/data-recipe) |
| 生产 | **DataSynth** | LLM 批量合成 | [GitHub](https://github.com/knowlyr/data-synth) |
| 生产 | **DataLabel** | 零服务器标注 · LLM 预标注 · IAA 分析 | 当前项目 |
| 质量 | **DataCheck** | 规则验证、重复检测、分布分析 | [GitHub](https://github.com/knowlyr/data-check) |
| 审计 | **ModelAudit** | 蒸馏检测、模型指纹 | [GitHub](https://github.com/knowlyr/model-audit) |
| 身份 | **knowlyr-id** | 身份系统 + AI 员工运行时 | — |
| 协商 | **ensoul** | 对抗式多智能体协商 · 持久记忆进化 · MCP 原生 | [GitHub](https://github.com/knowlyr/ensoul) |
| 训练 | **knowlyr-gym** | Gymnasium 风格 RL 框架 · 过程奖励模型 · SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

---

## 开发

```bash
git clone https://github.com/knowlyr/data-label.git
cd data-label
pip install -e ".[dev,mcp]"
pytest
```

CI 通过 GitHub Actions 在 Python 3.10–3.13 上自动运行测试。

---

## 参考文献

- **Inter-Annotator Agreement** — Artstein, R. & Poesio, M., 2008. *Inter-Coder Agreement for Computational Linguistics.* Computational Linguistics — IAA 指标的系统性综述
- **Cohen's Kappa** — Cohen, J., 1960. *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement — 两标注者一致性度量
- **Fleiss' Kappa** — Fleiss, J.L., 1971. *Measuring Nominal Scale Agreement Among Many Raters.* Psychological Bulletin — 多标注者一致性推广
- **Krippendorff's Alpha** — Krippendorff, K., 2011. *Computing Krippendorff's Alpha-Reliability.* — 支持缺失数据的通用一致性度量
- **Active Learning** — Settles, B., 2009. *Active Learning Literature Survey.* CS Technical Report, University of Wisconsin-Madison — 主动学习选择策略
- **RLHF** — Christiano, P. et al., 2017. *Deep RL from Human Preferences.* [arXiv:1706.03741](https://arxiv.org/abs/1706.03741) — 人类偏好标注驱动的强化学习

---

## 许可证

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/opensource/data-label.html">DataLabel</a> — 零服务器人机协同标注框架，LLM 预标注与标注者间一致性分析</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
