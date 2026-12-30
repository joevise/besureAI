# arXiv 提交指南（2026-12-30 更新）

> 背景：论文《From Recording to Remembering: A Closed-Loop Memory System for LLM Agents》
> 写作完成于 2026-07-20，此前**从未真正提交过 arXiv**（卡在 endorsement 环节，原计划找吴明辉背书未落实）。
> 本次为首次提交，背书人改为周立林教授。

## 提交格式说明

- arXiv 提交的是 **LaTeX 源码**（不是编译好的 PDF）：上传 zip，arXiv 服务器自己编译
- 本论文参考文献（`\bibitem`）和 TikZ 图全部**内联在 main.tex**，无需 .bbl、无需图片文件，单文件即可编译
- 打包：`zip -j besure-paper-arxiv.zip main.tex references.bib`（已打好，24K）
- PDF 预览/送审用：Overleaf 编译（见 paper/README.md），或等 arXiv 提交后的自动预览

## Step 0 — 账号

1. 若无账号：https://arxiv.org/register （用 elttilz@gmail.com 即可）
2. **2026-01-21 新政策**：机构邮箱不再自动获得提交资格，新作者一律需要个人背书 → 周教授这条路是必须的

## Step 1 — 拿背书码（周立林教授）

1. 登录 arxiv.org → **Start New Submission** → 走到分类步骤，选 **cs.AI**
2. arXiv 检测到无背书资格 → 系统发 **endorsement request 邮件**到注册邮箱，含 6 位背书码 + 请求链接
3. 把码/链接 + 论文 PDF 发给周教授（消息模板见下）
4. 周教授打开链接（或在 endorsement 表单输入码）→ 确认愿意背书 → 完成
5. 回到提交流程继续

**背书人资格要求**：必须是在 cs endorsement domain 内的 established author
（近 3 个月~5 年内在 arXiv 有论文、且登记为作者）。
⚠️ 提交前先和周教授确认他有近年 arXiv cs 论文；可在其论文页面底部点
"Which authors of this paper are endorsers?" 验证。

## Step 2 — 填表提交

| 字段 | 填写内容 |
|---|---|
| 上传文件 | besure-paper-arxiv.zip |
| Title | From Recording to Remembering: A Closed-Loop Memory System for LLM Agents |
| Authors | Zhengyang Liu（必须与 PDF 完全一致）|
| Abstract | 从 main.tex 复制纯文本 |
| Primary category | cs.AI |
| Cross-list | cs.CL |
| License | arXiv.org perpetual, non-exclusive（或 CC BY 4.0）|
| Comments | 可填 `Code: https://github.com/joevise/besureAI` |
| Report number / journal ref / DOI | 留空 |

提交后 arXiv 自动编译 → 1-2 个工作日审核上线（可能 on hold 要求补充说明）。

## 给周教授的消息模板

> 周教授好，我写了一篇关于 LLM Agent 长期记忆系统的论文《From Recording to Remembering:
> A Closed-Loop Memory System for LLM Agents》，拟提交到 arXiv cs.AI。
> 按 arXiv 规则，首次提交需要一位已发表作者背书。附件是论文 PDF，如方便请您帮忙，
> arXiv 会发您一个背书链接（我转给您一个 6 位码），在页面确认即可，约 2 分钟。
> 给您添麻烦了，感谢！

## PDF 论文元信息

- 作者署名：Zhengyang Liu, FuturX AI, elttilz@gmail.com
- 英文全文 8342 词；4 张 TikZ 图、5 张表、19 篇参考文献
- 已知在 Overleaf pdfLaTeX 编译通过（2026-07-20 调试记录）
