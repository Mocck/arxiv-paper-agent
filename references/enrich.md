# Enrich Guide — Agent 自动补全中文摘要与作者单位

> 本文件是「LLM 补全」步骤的执行说明。`scripts/monitor.py` 只负责检索、查重、下载 PDF、输出结构化 JSON；中文摘要（`summary_cn`）和作者单位（`affiliations`）的补全**由 Agent（Mira / 任意具备 LLM 能力的 agent）读取本指令后自动完成**，不依赖任何特定平台。

## 输入

`monitor.py` 运行后，会在 skill 根目录生成 `new_papers.json`，结构：

```json
{
  "new_count": 5,
  "pending_count": 5,
  "new_papers": [ ... ],
  "papers_to_process": [
    {
      "arxiv_id": "2607.14642",
      "title": "...",
      "authors": "...",
      "abstract": "...",
      "pdf_local_path": "papers/2607.14642.pdf",
      "published": "2026-07-17",
      "affiliations": "",
      "summary_cn": ""
    }
  ]
}
```

- 优先以 `papers_to_process` 作为本次必须处理的论文列表；若不存在，再使用 `new_papers`。
- 若输出包含 `No new papers` 且无 `LLM_SUMMARIZATION_REQUIRED`，说明无待处理论文，直接结束并回复「今日未发现新论文」。

## 对每篇待处理论文，Agent 必须完成两步

### 1）提取作者单位 `affiliations`

- 用 pdfplumber 或 PyMuPDF 读取 PDF（路径见 `pdf_local_path`）**前 2 页**文本。
- 优先使用上标脚注映射（如 ^1、^2 对应单位）。
- 无清晰脚注时，匹配常见机构名（MIT、Stanford、Google、Microsoft、Tsinghua、Peking、ByteDance 等）。
- CamelCase 连写词分词还原：`DepartmentofPoliticalSciences` → `Department of Political Sciences`。
- 合并跨行连字符词：`Repub-` + `licof Korea` → `Republic of Korea`。
- 删除噪音：URL、正文叙述句、公式片段、参考文献片段。
- 若含连续 18+ 个无空格英文字母，必须再次清洗。
- 多个单位用 `;` 分隔，不换行，不保留脚注编号。
- 无法确定时填：`未找到单位信息`。

### 2）生成中文总结 `summary_cn`

- 基于 abstract 生成，**90–150 个中文字符**。
- 必须覆盖：方法核心、主要贡献、关键结果。
- 禁止模板化空话，禁止仅写「提出新型方法」等泛化句。
- 只输出一段自然中文，不使用分点。
- 质量自检：少于 90 字或与其他摘要高度雷同时重写。

## 回填与后处理（Agent 执行）

1. 将 `affiliations` 和 `summary_cn` 按 `arxiv_id` 回填到 `papers_record.xlsx`。
2. 重建网站数据：`cd <SKILL_DIR> && python3 viewer/build_data.py`
3. 同步待处理队列：`cd <SKILL_DIR> && python3 scripts/monitor.py --sync-pending-state`
   - 必须在 Excel 回填后执行；会根据最新 Excel 重建 `pending_llm_ids.txt`，全部完成则清空。

## 输出（供推送使用）

补全完成后，构建飞书 Markdown 日报（格式与推送方式见 `references/feishu-push.md`）。
