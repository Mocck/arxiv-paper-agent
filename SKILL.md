---
name: arxiv-paper-agent
description: 每日自动监控 arXiv 上 LLM / Agent / AI 领域的新论文，下载 PDF、由 agent 补全中文摘要与作者单位，并把论文日报推送到飞书。适用场景：用户想订阅/追踪某个研究方向的 arXiv 新论文、生成每日论文日报、把论文摘要推送到飞书群或个人。USE WHEN 用户提到「arxiv 论文监控 / 订阅论文 / 每天推送论文 / 论文日报 / 追踪某研究方向的新论文」。可通过修改 search_keywords.txt 切换任意研究主题。
---

# arxiv-paper-agent —— arXiv 论文每日监控与飞书推送

> 一句话：`monitor.py` 负责「检索 → 查重 → 下载 PDF → 输出待处理 JSON」，agent 负责「读 PDF 补全中文摘要 + 作者单位 → 回填 Excel → 构建飞书消息」，最后走 Mira 飞书能力推送、走 mira-scheduler 定时。

## 0. 这个 skill 干什么

- 每天按关键词监控 arXiv 新论文（默认主题：LLM / Agent / AI）
- 自动下载 PDF、维护本地 Excel 记录（`papers_record.xlsx`）、维护阅读网站数据（`viewer/papers_data.json`）
- 由 **agent（Mira）自动完成** LLM 补全：读 PDF 前两页提取作者单位、基于 abstract 生成中文摘要
- 生成论文日报 Markdown，**推送到飞书**
- 定时能力交给 **mira-scheduler**，不依赖 Hermes

> 本 skill 已从原 Hermes 项目改造为平台无关内核 + Mira 适配。`monitor.py` / `viewer/` 是纯 Python，不绑定任何 agent 平台。

## 1. 何时触发

- 「帮我订阅 arxiv 上 XX 方向的论文」「每天给我推 arxiv 新论文」「做一个论文日报推到飞书」
- 「追踪 LLM / Agent / AI 领域的新论文」
- 用户想改监控主题：「把监控主题改成 XXX」→ 只需改 `search_keywords.txt`

## 2. 目录结构

```
arxiv-paper-agent/
├── SKILL.md                    # 本文件
├── search_keywords.txt         # arXiv 检索式（改主题只动这里）
├── scripts/
│   └── monitor.py              # 检索/查重/下载/输出 JSON/同步待处理队列
├── viewer/
│   ├── build_data.py           # 由 Excel 重建 papers_data.json
│   ├── run_viewer.py           # 本地起阅读网站（仅本地手动运行）
│   └── index.html / app.js ... # 阅读网站前端
└── references/
    ├── enrich.md               # agent 补全（作者单位 + 中文摘要）指令契约
    └── feishu-push.md          # 飞书推送 + mira-scheduler 定时指引

运行时在根目录生成：papers/(PDF)、papers_record.xlsx、new_papers.json、
crawled_ids.txt、pending_llm_ids.txt
```

## 3. 依赖

首次使用先装 Python 依赖：

```bash
pip install openpyxl requests pdfplumber --user --break-system-packages
```

## 4. 标准工作流（每次运行 / 每次定时触发都走这套）

### Step 1 · 检索并下载
```bash
cd <SKILL_DIR> && python3 scripts/monitor.py
```
判断输出：
- 含 `No new papers` 且无待处理 → 今日无新论文，回复「✅ 今日（YYYY-MM-DD）未发现新的 LLM / Agent / AI 论文。」并推送到飞书，结束。
- 含 `LLM_SUMMARIZATION_REQUIRED` → 进入 Step 2。

### Step 2 · agent 补全（作者单位 + 中文摘要）
读取根目录 `new_papers.json`，对 `papers_to_process`（不存在则用 `new_papers`）中的每篇论文，**由 agent 亲自完成**（务必先 Read `references/enrich.md` 的字段契约）：
1. 用 pdfplumber / PyMuPDF 读 `pdf_local_path` 指向 PDF 的前两页，提取 `affiliations`
2. 基于 `abstract` 生成 90–150 字中文 `summary_cn`
> 这一步不调用外部 LLM API，由当前 agent（Mira）直接产出，符合平台不外发模型请求的约束。

### Step 3 · 回填 Excel
把每篇的 `affiliations` 和 `summary_cn` 按 `arxiv_id` 回填到 `papers_record.xlsx`。

### Step 4 · 重建网站数据
```bash
cd <SKILL_DIR> && python3 viewer/build_data.py
```

### Step 5 · 同步待处理队列
```bash
cd <SKILL_DIR> && python3 scripts/monitor.py --sync-pending-state
```
（必须在 Excel 回填后执行，会重建 `pending_llm_ids.txt` 并刷新 `new_papers.json`。）

### Step 6 · 构建飞书日报并推送
按 `references/feishu-push.md` 构建 Markdown 日报，用 Mira 飞书能力（lark-im 发群/私聊，或 lark-doc 生成文档）推送。日报格式：
```
📚 **论文日报** | YYYY-MM-DD
共发现 **N** 篇新论文
[每篇：标题 / arXiv ID / 日期 / 作者 / 单位 / PDF 链接 / 90-150 字中文摘要]
```

## 5. 改监控主题

只改 `search_keywords.txt`（arXiv `search_query` 语法）。当前默认：
```
%28abs:"large language model"+OR+abs:LLM+OR+abs:"AI agent"+OR+abs:"language model"%29+AND+%28cat:cs.CL+OR+cat:cs.AI+OR+cat:cs.LG+OR+cat:cs.MA%29
```
- `%28 %29` = 括号分组，`+` = 空格，`OR`/`AND` = 布尔连接
- `cat:` = arXiv 分类过滤（cs.CL 计算语言学 / cs.AI / cs.LG 机器学习 / cs.MA 多智能体），用来把主题收窄到目标领域、去掉跨学科噪声
- 换主题示例（多模态）：`%28abs:multimodal+OR+abs:"vision language"%29+AND+%28cat:cs.CV+OR+cat:cs.CL%29`

## 6. 定时任务（mira-scheduler）

把「Step 1–6 完整工作流」作为任务内容，用 `mira-scheduler` 创建每日定时任务（例如每天 09:00），投递目标设为指定飞书群/个人。不要用 Hermes 的 `/cron`。

## 7. 错误处理

| 现象 | 处理 |
|---|---|
| `ModuleNotFoundError: openpyxl/requests/pdfplumber` | 先执行 §3 安装依赖 |
| arXiv 请求超时 / 429 | 等待重试（脚本内置 `REQUEST_INTERVAL`），重试不超过 3 次 |
| PDF 打不开 / 前两页无单位信息 | `affiliations` 填「未找到单位信息」，不要编造 |
| 检索结果混入无关领域 | 收窄 `search_keywords.txt` 的 `cat:` 分类或用 `abs:` 精确短语 |
| 中文摘要过短/雷同 | 按 `references/enrich.md` 质检规则重写 |

## 8. 边界

- 本 skill 只做「arXiv 检索 + agent 补全 + 飞书推送」；不负责 Hermes/GitHub Pages 发布。
- LLM 补全由当前 agent 完成，**禁止**在脚本里直接请求任何模型推理端点。
