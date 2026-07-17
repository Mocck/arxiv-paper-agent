# Feishu Push & Schedule Guide — 飞书推送与定时任务

> 本文件说明「构建论文日报 → 推送到飞书 → 配置每日定时」这三件事。推送与定时**全部走 Mira 原生能力**（Mira 飞书能力 `lark-im` / `lark-doc` + mira-scheduler），不依赖 Hermes 的 `/cron` 或 `hermes gateway setup`，也不在脚本里直接发请求。

## 1. 构建飞书日报 Markdown

在 agent 完成 `affiliations` 与 `summary_cn` 补全、回填 Excel、重建网站数据之后，读取最新的 `papers_record.xlsx`（或已刷新的 `new_papers.json`）来组织日报。

### 日报格式（严格遵循）

```
📚 **论文日报** | YYYY-MM-DD
共发现 **N** 篇新论文

1. **<标题>**
   - arXiv ID：`<arxiv_id>`
   - 日期：<published>
   - 作者：<authors>
   - 单位：<affiliations>
   - PDF：<pdf 链接>
   - 摘要：<90–150 字中文 summary_cn>

2. ...

PDF 已下载至 papers/，记录已更新至 papers_record.xlsx，网站数据已更新至 viewer/papers_data.json。
```

规则：
- N 用本次实际处理的论文数（`papers_to_process` 长度，或 `new_count`）。
- 每篇必须含：标题、arXiv ID、日期、作者、单位、PDF 链接、中文摘要 7 个字段。
- PDF 链接优先用 arXiv 在线地址 `https://arxiv.org/pdf/<arxiv_id>`，本地路径 `pdf_local_path` 仅作备注。
- 无新论文时，只发一行：`✅ 今日（YYYY-MM-DD）未发现新的 LLM / Agent / AI 论文。`
- 摘要必须是 `references/enrich.md` 产出的自然中文段落，不得为空、不得模板化。

## 2. 推送到飞书（Mira 飞书能力）

按投递目标选择 Mira 内置飞书能力，**不要**写脚本直接调用飞书 OpenAPI：

| 投递目标 | 用什么 | 说明 |
|---|---|---|
| 发到飞书群 / 个人（IM 消息） | Mira 飞书 IM 能力（`lark-im`） | 把上面的日报 Markdown 作为消息正文发送到指定群或个人 |
| 沉淀成一篇飞书文档 | Mira 飞书文档能力（`lark-doc`） | 论文多、需长期归档时，把日报写成飞书 Doc，再把文档链接发到群 |

推送时：
- 消息正文即第 1 节构建好的 Markdown，直接发送，不要再加多余说明。
- 若同一次既要发 IM 又要建 Doc，先建 Doc 拿到链接，再在 IM 消息尾部附文档链接。
- 首次配置时需向用户确认投递目标（群 ID / 个人 / 文档归属），之后定时任务复用该目标。

## 3. 定时任务（mira-scheduler）

用 `mira-scheduler` 建每日定时任务，把「SKILL.md §4 的 Step 1–6 完整工作流」作为任务提示词内容。

要点：
- 频率：一般每日一次（如每天 09:00，按用户时区）。
- 任务内容：让 agent 依次执行 检索下载 → agent 补全 → 回填 Excel → 重建网站数据 → 同步待处理队列 → 构建并推送飞书日报。
- 投递目标：写死在任务内容里（第 2 节确认的群 / 个人 / 文档）。
- **不要**使用 Hermes 的 `/cron add`，也不要在 sandbox 里起常驻进程或监听端口。

### 建议的定时任务提示词骨架

```
每天执行 arxiv-paper-agent 工作流：
1. cd <SKILL_DIR> && python3 scripts/monitor.py
2. 若无新论文，向 <飞书目标> 发送「今日未发现新论文」并结束
3. 若有新论文，读 new_papers.json，对每篇按 references/enrich.md 提取作者单位、生成 90–150 字中文摘要
4. 回填 papers_record.xlsx（按 arxiv_id）
5. cd <SKILL_DIR> && python3 viewer/build_data.py
6. cd <SKILL_DIR> && python3 scripts/monitor.py --sync-pending-state
7. 按 references/feishu-push.md 构建日报并推送到 <飞书目标>
```

## 4. 边界

- 推送只走 Mira 飞书能力；定时只走 mira-scheduler。
- 不在脚本里直接请求任何模型推理端点或飞书 OpenAPI。
- sandbox 不允许常驻监听端口，定时能力交给平台调度。
