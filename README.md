# Boardroom OS

**A 25-agent AI board of directors that stress-tests your startup idea — and tells you whether to build, pivot, research more, or kill it.**

Most "AI feedback" on ideas is a cheerleader. It agrees with you, lists some generic pros and cons, and sends you off feeling good. That's worthless. Real decisions get made when smart people with different incentives argue, demand evidence, try to kill the idea, and only *then* agree on something.

Boardroom OS is a set of prompt-based operating systems that turn any capable LLM into exactly that: an executive board of 25 specialists who debate each other — a CEO, a CFO, an adversary whose only job is to destroy your idea, a first-principles thinker, a VC partner, a regulatory expert, a futurist — coordinated by a constitution that forces tension, evidence, and a single final verdict.

No SDK. No install. No API wrapper. Just Markdown you paste into the model you already use.

---

## Why this exists

The default failure mode of idea validation is **confirmation**. You bring an idea, the tool finds reasons it's great, and you build the wrong thing for six months.

Boardroom OS inverts that. Its supreme rule:

> The goal is not to prove the idea is right. The goal is to find the truth — even if the conclusion is to kill the idea.

It does this through eight mandatory phases, including a **Controlled Destruction** phase where three agents are *required* to answer one question: *"Why will this idea fail?"* — and a **Reconstruction** phase that asks *"How do we make this 10x better?"*

---

## How it works

The system runs your idea through eight phases:

| Phase | What happens |
|-------|--------------|
| 1 — Understanding | Summarize the idea; surface explicit and implicit assumptions and information gaps |
| 2 — Individual analysis | Each agent evaluates independently: strengths, weaknesses, risks, opportunities, score |
| 3 — Debate | Agents agree, disagree, refute, defend — minimum 3 rounds |
| 4 — Controlled destruction | Adversarial + First Principles + Disruption try to kill it |
| 5 — Reconstruction | Rebuild the strongest possible version of the idea |
| 6 — Feasibility | Market, product, tech, data, security, ops, growth, scale, regulatory, financial |
| 7 — Investment committee | VC Partner + Private Equity + Investor answer: *"Would we invest?"* |
| 8 — Synthesis | The Board Synthesizer consolidates everything into one decision |

Output: an executive summary, a 0–10 scorecard across 12 dimensions, a risk matrix, an opportunity matrix, a recommended MVP, and a single final decision — **BUILD · PIVOT · RESEARCH MORE · KILL** — justified by evidence, not opinion.

The constitution lives in [`boardroom/00_BOARDROOM_OS.md`](boardroom/00_BOARDROOM_OS.md). Read it first — it's the law the agents obey.

---

## Quickstart

You bring your own model and your own key. Works with Claude, ChatGPT, Gemini, or anything that accepts a long system prompt.

**Option A — Claude Projects / Custom GPT / Gemini Gem (recommended)**

1. Create a new Project (Claude), Custom GPT (OpenAI), or Gem (Gemini).
2. Paste [`boardroom/00_BOARDROOM_OS.md`](boardroom/00_BOARDROOM_OS.md) as the system / project instructions.
3. Add the agent files from [`agents/`](agents/) as project knowledge / files.
4. Send your idea. The board runs.

**Option B — Single prompt**

Paste the constitution, then paste the agents you want at the table, then your idea, in one message:

```
[contents of boardroom/00_BOARDROOM_OS.md]

[contents of the agent files you want — at minimum the CEO, the Adversarial,
 the First Principles, the VC Partner, and the Board Synthesizer]

IDEA: <describe your idea in 3–5 sentences>
Run the full Boardroom OS process and give me the final decision.
```

**Tip:** For a fast read, run with the 5 core agents above. For a real verdict, load all 25.

> ⚠️ The agents tell you to *research before concluding* on market, competition, pricing, regulation, and funding. Use a model with web access (or paste in your own research) so it validates instead of inventing.

---

## The board (25 agents)

**Executive Board** — CEO, CFO, CTO, CPO, CMO, Investor, Adversarial
**Growth** — Go-to-Market, Growth, Enterprise Sales, Customer Research
**Technology** — AI Strategist, Platform Architect, Security, Data Strategist
**Venture Capital** — Network Effects, Private Equity, First Principles, M&A, VC Partner, Board Synthesizer
**Futures & Disruption** — Futurist, Regulatory, Disruption, System Dynamics

Each agent is a self-contained operating system: identity, mission, what it evaluates, mandatory questions, red flags, how it behaves in debate, and a 0–10 scoring rubric. Open any file in [`agents/`](agents/) to see one.

---

## Design principles

- **Truth over consensus.** Agreement that isn't backed by evidence is noise.
- **Evidence over opinion. First principles over tradition.**
- **No empty praise, no fast agreement, no repeated arguments.** Agents must disagree when warranted and change their mind only when convinced by stronger evidence.
- **No single agent has absolute authority.** Anyone can be challenged.
- **The board is allowed to kill your idea.** That's the point.

---

## A note on language

The constitution and agent prompts are written in **Brazilian Portuguese** — that's the original, battle-tested wording. They work well in any language model regardless of the language you ask your question in; the model will respond in whatever language you use. An English translation of the agents is on the roadmap. PRs welcome.

---

## Want it as a live product?

Boardroom OS is the open kernel. If you'd rather watch the board debate **live, turn by turn** — with scores updating in real time, a risk heatmap, a downloadable verdict (PDF), and your idea portfolio tracked over time — there's a hosted version that runs the whole thing for you, no setup, no keys:

👉 **[pitchjury.com](https://pitchjury.com)**

The framework here is free forever. The product is for when you want the experience.

---

## Contributing

Issues and PRs welcome — especially: new specialist agents, sharper scoring rubrics, English translations, and example debate transcripts. Keep the supreme rule in mind: agents exist to find the truth, not to flatter the idea.

## License

[MIT](LICENSE) — use it, fork it, build on it.
