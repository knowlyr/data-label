<div align="right">

**English** | [中文](README.zh-CN.md)

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="data-label icon">
<br/>

<h1>DataLabel</h1>

<h3>Serverless Human-in-the-Loop Annotation Framework with LLM Pre-Labeling and IAA Analysis</h3>

<p><em>Generate self-contained offline HTML labeling interfaces, run LLM pre-labeling, merge multi-annotator outputs, and compute inter-annotator agreement.</em></p>

[![CI](https://github.com/knowlyr/data-label/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/data-label/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-datalabel?color=blue)](https://pypi.org/project/knowlyr-datalabel/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-datalabel?color=green)](https://pypi.org/project/knowlyr-datalabel/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP](https://img.shields.io/badge/MCP-12_Tools%20·%206_Resources%20·%203_Prompts-purple.svg)](#mcp-server)
[![Annotation Types](https://img.shields.io/badge/Annotation_Types-5-orange.svg)](#annotation-types)
[![LLM Providers](https://img.shields.io/badge/LLM_Providers-3-red.svg)](#llm-assisted-annotation)

[Project Page](https://knowlyr.com/en/opensource/data-label.html) · [Installation](#installation) · [Quick Start](#quick-start) · [Annotation Types](#annotation-types) · [LLM Assisted Annotation](#llm-assisted-annotation) · [MCP Server](#mcp-server) · [Architecture](#architecture) · [Formal Framework](#formal-framework) · [Ecosystem](#ecosystem) · [References](#references)

</div>

---

**DataLabel** (`knowlyr-datalabel`) generates standalone, zero-server HTML annotation files that open directly in any browser with offline `localStorage` persistence. It supports 5 annotation types (scoring, single-choice, multi-choice, text, ranking), LLM-assisted pre-labeling and guideline generation, multi-strategy result merging, visual dashboards, and IAA metrics (Cohen's $\kappa$, Fleiss' $\kappa$, Krippendorff's $\alpha$).

## Installation

```bash
pip install knowlyr-datalabel
```

<details>
<summary>Optional dependencies</summary>

```bash
pip install knowlyr-datalabel[mcp]      # MCP server
pip install knowlyr-datalabel[llm]      # LLM analysis (Moonshot / OpenAI)
pip install knowlyr-datalabel[llm-all]  # LLM analysis (including Anthropic)
pip install knowlyr-datalabel[all]      # All extras
```

</details>

## Quick Start

### CLI

```bash
# 1. Generate a standalone HTML labeling interface
knowlyr-datalabel create schema.json tasks.json -o annotator.html

# 2. Optional: pre-label tasks with an LLM before human review
knowlyr-datalabel prelabel schema.json tasks.json -o pre.json -p moonshot

# 3. Open annotator.html in any browser, annotate offline, and export results

# 4. Merge multi-annotator results and compute IAA
knowlyr-datalabel merge ann1.json ann2.json ann3.json -o merged.json

# 5. Generate an offline progress & agreement dashboard
knowlyr-datalabel dashboard ann1.json ann2.json -o dashboard.html
```

Or generate directly from a DataRecipe analysis directory:

```bash
knowlyr-datalabel generate ./analysis_output/my_dataset/
```

<details>
<summary>Schema Example</summary>

```json
{
  "project_name": "My Annotation Project",
  "fields": [
    {"name": "instruction", "display_name": "Instruction", "type": "text"},
    {"name": "response", "display_name": "Response", "type": "text"}
  ],
  "scoring_rubric": [
    {"score": 1, "label": "Good", "description": "Accurate and complete"},
    {"score": 0.5, "label": "Fair", "description": "Partially correct"},
    {"score": 0, "label": "Poor", "description": "Incorrect or off-topic"}
  ]
}
```

</details>

<details>
<summary>Python SDK</summary>

```python
from datalabel import AnnotatorGenerator, ResultMerger

# Generate standalone annotator HTML
gen = AnnotatorGenerator()
gen.generate(schema=schema, tasks=tasks, output_path="annotator.html")

# Merge annotator outputs
merger = ResultMerger()
result = merger.merge(["ann1.json", "ann2.json"], output_path="merged.json", strategy="majority")
print(f"Agreement rate: {result.agreement_rate:.1%}")

# Compute IAA metrics
metrics = merger.calculate_iaa(["ann1.json", "ann2.json", "ann3.json"])
print(f"Fleiss' kappa: {metrics['fleiss_kappa']:.3f}")
print(f"Krippendorff's alpha: {metrics['krippendorff_alpha']:.3f}")
```

</details>

---

## Key Innovations

### 1. Serverless Offline HTML Interface

Each generated HTML file bundles styles, scripts, and task payloads with `localStorage` autosave:
- **Zero deployment**: Send one HTML file to distribute work.
- **Offline ready**: Works without internet access or backend servers.
- **Ergonomics**: Dark mode, keyboard shortcuts (`←`/`→`, number keys, `Ctrl+Z` undo), pagination (25/50/100/200), sidebar navigation, and search filtering for 1,000+ tasks.

### 2. Multi-Metric IAA &amp; Result Merging

Computes Cohen's $\kappa$ (2 raters), Fleiss' $\kappa$ (multiple raters, nominal), and Krippendorff's $\alpha$ (multiple raters, handles missing labels), outputting pairwise matrices and disagreement lists:

```bash
knowlyr-datalabel iaa ann1.json ann2.json ann3.json
```

Supports `majority`, `average`, and `strict` merging (with Borda count for ranking, intersection/union for multi-choice, and `needs_review` flagging for adjudication via majority vote, expert priority, or longest answer).

### 3. Visual Analytics Dashboard

Generates a standalone offline HTML dashboard with overview KPI cards, per-annotator progress bars, SVG label distribution charts, pairwise Cohen's $\kappa$ heatmaps, searchable disagreement tables, and daily activity timelines.

---

## Annotation Types

Configured via `annotation_config` in `schema.json`:

| Type | Label Space | Use Cases |
|:---|:---|:---|
| Scoring | $\mathbb{R}$ | Quality scoring, relevance rating |
| Single Choice | $C$ | Sentiment classification, intent routing |
| Multi Choice | $2^C$ | Multi-label tagging, attribute extraction |
| Text | $\Sigma^*$ | Translation, editing, rewriting |
| Ranking | $S_k$ | Preference ranking, RLHF comparison |

<details>
<summary>JSON configuration for all 5 annotation types</summary>

### 1. Scoring (Default)

```json
{
  "scoring_rubric": [
    {"score": 1, "description": "Good"},
    {"score": 0.5, "description": "Fair"},
    {"score": 0, "description": "Poor"}
  ]
}
```

### 2. Single Choice

```json
{
  "annotation_config": {
    "type": "single_choice",
    "options": [
      {"value": "positive", "label": "Positive"},
      {"value": "negative", "label": "Negative"},
      {"value": "neutral", "label": "Neutral"}
    ]
  }
}
```

### 3. Multi Choice

```json
{
  "annotation_config": {
    "type": "multi_choice",
    "options": [
      {"value": "informative", "label": "Informative"},
      {"value": "accurate", "label": "Accurate"},
      {"value": "fluent", "label": "Fluent"}
    ]
  }
}
```

### 4. Text

```json
{
  "annotation_config": {
    "type": "text",
    "placeholder": "Enter translation...",
    "max_length": 500
  }
}
```

### 5. Ranking

```json
{
  "annotation_config": {
    "type": "ranking",
    "options": [
      {"value": "a", "label": "Response A"},
      {"value": "b", "label": "Response B"},
      {"value": "c", "label": "Response C"}
    ]
  }
}
```

</details>

---

## LLM Assisted Annotation

Supports three LLM providers:

| Provider | Environment Variable | Default Model |
|:---|:---|:---|
| Moonshot (Kimi) | `MOONSHOT_API_KEY` | `moonshot-v1-8k` |
| OpenAI | `OPENAI_API_KEY` | `gpt-4o-mini` |
| Anthropic | `ANTHROPIC_API_KEY` | `claude-sonnet-4-20250514` |

```bash
# Pre-labeling
knowlyr-datalabel prelabel schema.json tasks.json -o pre.json -p moonshot
knowlyr-datalabel prelabel schema.json tasks.json -o pre.json -p openai -m gpt-4o-mini --batch-size 10

# Single-annotator or multi-annotator disagreement analysis
knowlyr-datalabel quality schema.json ann1.json ann2.json -o report.json

# Generate annotation guidelines from schema and sample tasks
knowlyr-datalabel gen-guidelines schema.json -t tasks.json -o guidelines.md -l en
```

---

## MCP Server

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

### Tools (12)

| Tool | Description |
|:---|:---|
| `generate_annotator` | Generate annotator HTML from a DataRecipe analysis directory |
| `create_annotator` | Create annotator HTML from schema and tasks |
| `merge_annotations` | Merge multiple annotation files |
| `calculate_iaa` | Compute inter-annotator agreement |
| `validate_schema` | Validate schema and task payloads |
| `export_results` | Convert/export to JSON, JSONL, or CSV |
| `import_tasks` | Import task data |
| `generate_dashboard` | Generate standalone HTML progress dashboard |
| `llm_prelabel` | Batch LLM pre-labeling |
| `llm_quality_analysis` | LLM quality and disagreement analysis |
| `llm_gen_guidelines` | Generate annotation guidelines with an LLM |
| `adjudicate` | Resolve conflicts across annotators |

### Resources (6) · Prompts (3)

| Resources | Prompts |
|:---|:---|
| `datalabel://schemas/{type}` — 5 schema templates | `create-annotation-schema` — Guided schema creation |
| `datalabel://reference/annotation-types` — Annotation type reference | `review-annotations` — Annotation quality review |
| | `annotation-workflow` — End-to-end workflow guide |

---

## CLI Reference &amp; Docker

<details>
<summary>Full CLI command list</summary>

| Command | Description |
|:---|:---|
| `knowlyr-datalabel create <schema> <tasks> -o <out>` | Create annotator HTML |
| `knowlyr-datalabel create ... --page-size 100` | Custom pagination size |
| `knowlyr-datalabel create ... -g guidelines.md` | Attach annotation guidelines |
| `knowlyr-datalabel generate <dir>` | Generate from DataRecipe output |
| `knowlyr-datalabel merge <files...> -o <out>` | Merge annotation results |
| `knowlyr-datalabel merge ... -s majority\|average\|strict` | Select merge strategy |
| `knowlyr-datalabel iaa <files...>` | Compute IAA metrics |
| `knowlyr-datalabel dashboard <files...> -o <out>` | Generate HTML dashboard |
| `knowlyr-datalabel validate <schema> [-t tasks]` | Validate schema/tasks |
| `knowlyr-datalabel export <file> -o <out> -f json\|jsonl\|csv` | Export format conversion |
| `knowlyr-datalabel import-tasks <file> -o <out>` | Import tasks |
| `knowlyr-datalabel prelabel <schema> <tasks> -o <out>` | LLM pre-labeling |
| `knowlyr-datalabel quality <schema> <results...>` | LLM quality analysis |
| `knowlyr-datalabel gen-guidelines <schema> -o <out>` | LLM guidelines generation |

</details>

<details>
<summary>Docker usage</summary>

```bash
docker build -t knowlyr-datalabel .

docker run --rm -v $(pwd):/data knowlyr-datalabel \
  create schema.json tasks.json -o annotator.html

docker run --rm -v $(pwd):/data knowlyr-datalabel \
  merge ann1.json ann2.json -o merged.json
```

</details>

---

## Architecture

```mermaid
graph LR
    S["Schema<br/>Definition"] --> P["LLM Pre-Label<br/>(Optional)"]
    P --> G["HTML Generator<br/>Self-Contained"]
    G --> B["Browser<br/>Offline Annotation"]
    B --> R["Results<br/>JSON/JSONL/CSV"]
    R --> Q["Quality<br/>LLM Analysis"]
    R --> M["Merge<br/>3 Strategies"]
    M --> IAA["IAA Metrics<br/>κ / α"]
    M --> D["Dashboard<br/>HTML Report"]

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

### Annotation Pipeline

| Step | Command | Output |
|:---|:---|:---|
| 1. Generate guidelines | `knowlyr-datalabel gen-guidelines schema.json` | `guide.md` (optional) |
| 2. LLM pre-labeling | `knowlyr-datalabel prelabel schema.json tasks.json` | `pre.json` (optional) |
| 3. Build interface | `knowlyr-datalabel create schema.json tasks.json` | `annotator.html` |
| 4. Distribute | Share HTML file with annotators | Browser annotation |
| 5. Collect | Export JSON / JSONL / CSV from browser | `results_*.json` |
| 6. Quality analysis | `knowlyr-datalabel quality schema.json results_*.json` | `report.json` (optional) |
| 7. Merge &amp; IAA | `knowlyr-datalabel merge results_*.json` | `merged.json` + IAA |
| 8. Dashboard | `knowlyr-datalabel dashboard results_*.json` | `dashboard.html` |

---

## Problem Statement

Data annotation workflows typically face three structural hurdles:

| Core Problem | Formalization | Limitation of Conventional Setups | DataLabel Approach |
|:---|:---|:---|:---|
| **Deployment Barrier** | Dedicated servers, databases, and hosting overhead exceed the labeling task itself | Heavyweight annotation platforms require container stacks and persistent services | Serverless standalone HTML opened directly in a browser, offline-capable |
| **Cold Start Latency** | Labeling from scratch and writing guidelines manually slow initial batches | No built-in pre-labeling or guideline drafting | LLM pre-labeling + guideline generation so humans review and calibrate |
| **Quality Opacity** | Disagreements are resolved ad hoc with unknown agreement $\kappa$ | Basic tools omit IAA or handle only two annotators | Multi-metric IAA (Cohen's $\kappa$, Fleiss' $\kappa$, Krippendorff's $\alpha$) + disagreement analysis + visual dashboard |

---

## Formal Framework

### Annotation Model

An annotation task is formalized as a 4-tuple $\mathcal{L} = \langle X, Y, A, \phi \rangle$:

| Symbol | Definition | Description |
|:---|:---|:---|
| $X = \{x_1, \ldots, x_n\}$ | Sample set | Structured by schema fields |
| $Y$ | Label space | $Y \in \{\mathbb{R}, C, 2^C, \Sigma^*, S_k\}$ across 5 annotation types |
| $A = \{a_1, \ldots, a_m\}$ | Annotator set | Human annotators + LLM pre-labelers |
| $\phi: X \times A \to Y$ | Labeling function | Label assigned by annotator $a$ to sample $x$ |

### Inter-Annotator Agreement (IAA)

**Cohen's Kappa** (two annotators):

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$

where $p_o$ is observed agreement and $p_e$ is chance agreement ($\kappa > 0.8$ indicates strong agreement; $\kappa < 0.4$ suggests revising guidelines).

**Fleiss' Kappa** (multiple annotators, nominal categories):

$$\kappa_F = \frac{\bar{P} - \bar{P}_e}{1 - \bar{P}_e}, \quad \bar{P} = \frac{1}{N} \sum_i P_i, \quad P_i = \frac{1}{n(n-1)} \sum_k n_{ik}(n_{ik} - 1)$$

**Krippendorff's Alpha** (handles missing data and multiple scales):

$$\alpha = 1 - \frac{D_o}{D_e}$$

where $D_o$ is observed disagreement and $D_e$ is expected disagreement.

### Merging Strategies

| Strategy | Scoring | Single Choice | Multi Choice | Ranking |
|:---|:---|:---|:---|:---|
| **Majority** | Mode | Mode | Intersection / Union | Borda count |
| **Average** | Arithmetic mean | Mode | Intersection / Union | Borda count |
| **Strict** | Unanimous | Unanimous | Unanimous | Unanimous |

In `strict` mode, non-unanimous items are marked `needs_review` for conflict adjudication.

---

## Ecosystem

<details>
<summary>Architecture Diagram</summary>

```mermaid
graph LR
    Radar["Radar<br/>Discovery"] --> Recipe["Recipe<br/>Analysis"]
    Recipe --> Synth["Synth<br/>Generation"]
    Recipe --> Label["Label<br/>Annotation"]
    Synth --> Check["Check<br/>Quality"]
    Label --> Check
    Check --> Audit["Audit<br/>Model Audit"]
    Crew["Crew<br/>Deliberation Engine"]
    Agent["Agent<br/>RL Framework"]
    ID["ID<br/>Identity Runtime"]
    Crew -.->|Capability definition| ID
    ID -.->|Identity + memory| Crew
    Crew -.->|Trajectories + rewards| Agent
    Agent -.->|Optimized policies| Crew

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

| Layer | Project | Description | Repo |
|:---|:---|:---|:---|
| Discovery | **AI Dataset Radar** | Dataset competitive intelligence and trend tracking | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| Analysis | **DataRecipe** | Reverse analysis, schema extraction, cost estimation | [GitHub](https://github.com/knowlyr/data-recipe) |
| Production | **DataSynth** | LLM batch synthesis | [GitHub](https://github.com/knowlyr/data-synth) |
| Production | **DataLabel** | Serverless annotation, LLM pre-labeling, IAA analysis | You are here |
| Quality | **DataCheck** | Rule validation, duplicate detection, distribution analysis | [GitHub](https://github.com/knowlyr/data-check) |
| Audit | **ModelAudit** | Distillation detection, model fingerprinting | [GitHub](https://github.com/knowlyr/model-audit) |
| Identity | **knowlyr-id** | Identity system + AI employee runtime | — |
| Deliberation | **ensoul** | Structured dialectical deliberation, persistent memory, MCP-native | [GitHub](https://github.com/knowlyr/ensoul) |
| Agent Training | **knowlyr-gym** | Gymnasium-style RL framework, process reward models, SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

---

## Development

```bash
git clone https://github.com/knowlyr/data-label.git
cd data-label
pip install -e ".[dev,mcp]"
pytest
```

CI runs on GitHub Actions across Python 3.10–3.13.

---

## References

- **Inter-Annotator Agreement** — Artstein, R. & Poesio, M., 2008. *Inter-Coder Agreement for Computational Linguistics.* Computational Linguistics
- **Cohen's Kappa** — Cohen, J., 1960. *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement
- **Fleiss' Kappa** — Fleiss, J.L., 1971. *Measuring Nominal Scale Agreement Among Many Raters.* Psychological Bulletin
- **Krippendorff's Alpha** — Krippendorff, K., 2011. *Computing Krippendorff's Alpha-Reliability.*
- **Active Learning** — Settles, B., 2009. *Active Learning Literature Survey.* University of Wisconsin-Madison
- **RLHF** — Christiano, P. et al., 2017. *Deep RL from Human Preferences.* [arXiv:1706.03741](https://arxiv.org/abs/1706.03741)

---

## License

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/en/opensource/data-label.html">DataLabel</a> — serverless annotation framework with LLM pre-labeling and inter-annotator agreement analysis</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
