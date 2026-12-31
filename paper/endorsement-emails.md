# Endorsement Request Emails（背书请求邮件模板）

> 2026-12-31：周立林教授无 arXiv 论文，不符合背书资格，改走论文引用作者路线。
> arXiv 官方推荐做法：从你引用的论文作者里找背书人。
> ⚠️ 规则：一次只发一封，间隔 2-3 天，arXiv 明确反对群发式求背书。

## 收件人优先级

| 顺序 | 收件人 | 论文 | 邮箱 | 理由 |
|---|---|---|---|---|
| 1 | Charles Packer | MemGPT (arXiv:2310.08560) | cpacker@berkeley.edu | 论文核心对标；Letta 创始人，专注 agent memory |
| 2 | Joon Sung Park | Generative Agents (arXiv:2304.03442) | joonspk@stanford.edu | memory stream 概念直接相关；论文作者邮箱 |
| 3 | Yunfan Gao | RAG Survey (arXiv:2312.10997) | 见 abs 页 [view email] | 综述一作；邮箱需在 arxiv.org/abs/2312.10997 登录后点 "view email" 获取 |

## 发送前必做

1. 从你收到的 arXiv endorsement 邮件里复制**背书链接 + 6 位码**，替换邮件中的 `[ENDORSEMENT LINK]`
2. Overleaf 编译好 PDF（paper/README.md 有步骤），作为附件
3. 用你注册 arXiv 的 Gmail 发送

---

## Email 1 — Charles Packer（首选）

**To**: cpacker@berkeley.edu
**Subject**: Endorsement request: first arXiv submission on agent memory (builds on MemGPT)

Dear Dr. Packer,

I'm Zhengyang Liu, a researcher at FuturX AI. I've just prepared my first arXiv submission — "From Recording to Remembering: A Closed-Loop Memory System for LLM Agents" (cs.AI) — and MemGPT is one of its central references.

My work starts from a gap your paper helps frame: existing systems (MemGPT-style hierarchies, RAG, vector stores) optimize the *read* side of memory, while the *write* side — deciding when to persist knowledge — is left to human prompting or ad-hoc heuristics. In our deployment of three production AI agents, memory stores stayed nearly empty despite full memory tooling; we call this the Recording Trigger Problem. The paper proposes three-layer mandatory memory injection, a four-state memory lifecycle, and an eight-dimension evaluation framework, implemented in an open-source Rust system exposing 23 MCP tools.

As a first-time submitter, arXiv requires an endorsement from an established author. Would you be willing to endorse this submission? It takes about two minutes: open the link below while logged in to your arXiv account and confirm.

[ENDORSEMENT LINK]

The PDF is attached, and the source code is at https://github.com/joevise/besureAI. Of course, no problem at all if you'd rather not — either way, thank you for MemGPT; it directly shaped this work.

Best regards,
Zhengyang Liu
FuturX AI

---

## Email 2 — Joon Sung Park（次选，间隔 2-3 天后发）

**To**: joonspk@stanford.edu
**Subject**: Endorsement request: arXiv submission on when agents write to memory

Dear Prof. Park,

I'm Zhengyang Liu, a researcher at FuturX AI. I've prepared my first arXiv submission — "From Recording to Remembering: A Closed-Loop Memory System for LLM Agents" (cs.AI) — which cites Generative Agents, particularly your memory stream architecture.

Your work demonstrated how retrieval and reflection over a memory stream ground agent behavior. My paper asks the complementary question: what compels an agent to write to memory in the first place? Across three production AI agents, we observed memory stores staying nearly empty despite full tooling — a metacognitive gap we call the Recording Trigger Problem. We address it with three-layer mandatory memory injection, a four-state memory lifecycle, and an eight-dimension evaluation framework, validated in real multi-project deployments (open-source Rust implementation, 23 MCP tools).

As a first-time submitter, arXiv requires an endorsement from an established author. Would you be willing to endorse this submission? It takes about two minutes: open the link below while logged in to your arXiv account and confirm.

[ENDORSEMENT LINK]

The PDF is attached, and the code is at https://github.com/joevise/besureAI. Completely understand if you'd rather not — thank you either way for the generative agents line of work; it directly shaped this paper.

Best regards,
Zhengyang Liu
FuturX AI

---

## Email 3 — Yunfan Gao（末选，前两位都没回再发）

**To**: （在 https://arxiv.org/abs/2312.10997 页面点 [view email] 获取）
**Subject**: Endorsement request: arXiv submission citing your RAG survey

Dear Dr. Gao,

I'm Zhengyang Liu, a researcher at FuturX AI. I've prepared my first arXiv submission — "From Recording to Remembering: A Closed-Loop Memory System for LLM Agents" (cs.AI) — which cites your survey on Retrieval-Augmented Generation.

Your survey maps the read side of LLM memory in depth. My paper identifies a complementary gap on the write side: across three production AI agents, memory stores stayed nearly empty despite full tooling, because nothing compels agents to persist knowledge at the right moment (the Recording Trigger Problem). We propose three-layer mandatory memory injection, a four-state memory lifecycle, and an eight-dimension evaluation framework, implemented in an open-source Rust system with 23 MCP tools.

As a first-time submitter, arXiv requires an endorsement from an established author. Would you be willing to endorse this submission? It takes about two minutes: open the link below while logged in to your arXiv account and confirm.

[ENDORSEMENT LINK]

The PDF is attached, and the code is at https://github.com/joevise/besureAI. No problem at all if you'd rather not — thank you for the survey regardless; it was a key reference.

Best regards,
Zhengyang Liu
FuturX AI
