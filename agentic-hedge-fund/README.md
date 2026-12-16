<img src="images/banner.svg" alt="Designing an agentic hedge fund. AI models argue about the trade. Plain code decides what is allowed." width="100%">

This is my design for a trading operation run by 12 specialized agents. AI models do the research and argue about the trade. Plain code holds the risk limits and the broker key, so no model can place an order by itself.

**[What is real today](#what-is-real-today)** · **[AI skills](#ai-skills-behind-the-design)** · **[How it works](#the-system-at-a-glance)** · **[Models](#why-i-mix-models)** · **[Data and MCP](#data-and-tools-apis-and-mcp)** · **[Checks](#how-the-work-gets-checked)** · **[Risk](#risk-limits-and-who-decides)** · **[Build plan](#build-plan)**

## What is real today

| Running | Connected and tested | Designed |
| :-- | :-- | :-- |
| Six agents placing paper trades in a simulated $20,000 account, on fixed rules | Claude Opus 5.5, set to score each morning's trade ideas | The rest of the mixed-model team, the full cross-checks and the path to real money |

I am building a long-term record of the paper trades to test whether the approach is profitable. No performance is claimed here, because that record is still being built and the full system has not traded.

**The first AI model.** Claude Opus 5.5 is set to read each morning's day and swing ideas and log whether it would take the trade, the odds of reaching the first target, and why. It cannot place, block or change a trade. It also never sees the grade my rules gave the idea, so its opinion is independent. In its first test it passed on an idea my rules had graded an A, and that kind of disagreement is what I am now tracking.

Separately, I built StrategyForge, a trading journal with AI analysis, using AI-assisted development. It supports MCP, a shared standard for connecting AI models to outside tools and data. The journal works out which of a trader's setups make money and which lose it.

## AI skills behind the design

Trading is the example here. The same skills apply in any job that uses AI.

| Skill | How this design uses it | The same skill in everyday work |
| :-- | :-- | :-- |
| **Breaking work into clear tasks** | 12 agents, each with one job and a set handoff | Splitting a report into research, draft and review |
| **Choosing the right tool** | Top models for judgment, cheaper ones for volume, plain code where the answer must be exact | Not using the most expensive model to sort email |
| **Checking AI output** | Numbers are traced to a source, and a model from another company argues the other side | Verifying facts before a document reaches a customer |
| **Connecting AI to real data** | Live sources through APIs and MCP, not a model's memory | Answers drawn from the company's own records |
| **Limiting what AI can do** | No model can place an order, and a person sets the limits | Keeping private data and final approvals with people |
| **Testing whether AI helps** | Models must beat a version that runs without them | Measuring results before rolling a tool out |

## The system at a glance

Five agents gather, three decide, three control the money and one audits. An idea can be dropped at any step. It becomes an order only after passing the fact checker, the red team and the risk gate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/agents-dark.svg">
  <img src="images/agents-light.svg" alt="Diagram of the 12 agents. Five research agents feed a portfolio manager, fact checker and red team. Their plan goes to a risk gate, execution and reconciler, which are plain code. An auditor reports to the human owner, who sets the limits." width="100%">
</picture>

Agents pass each other structured records, not chat. A plan with a missing stop or an unsourced number fails before another agent spends time on it.

<details>
<summary><b>All 12 agents: what each one does and what it runs on</b></summary>
<br>

Splitting the work this way follows how trading firms are staffed, an approach also tested in the [TradingAgents](https://arxiv.org/abs/2412.20138) research.

| Agent | Its one job | Runs on | In my paper bot |
| :-- | :-- | :-- | :-- |
| **Scanner** | Finds stocks trading $200M+ a day. Longs sit above a rising 200-day average, shorts are the reverse | Code | Yes |
| **Fundamentals and events** | Reads filings, earnings, news and the calendar for each name | Fable 5.2 | Yes, rules only |
| **Market conditions** | Says which setups are working now and what would change that | Opus 5.5 | Yes, rules only |
| **Technical analyst** | Marks levels, trend and where the idea is proven wrong, using my own chart rules | Code, then Opus 5.5 | Yes, rules only |
| **Social tone** | Reports what traders are saying on X and how fast it is shifting | Grok 4.7 | No |
| **Portfolio manager** | Turns the research into an if/then plan: entry, stop, target, size | Fable 5.2 | Yes, rules only |
| **Fact checker** | Traces every number in the plan back to a source | Haiku 5.5, then code | No |
| **Red team** | Makes the strongest case against the trade | GPT-6.3 Astra | No |
| **Risk gate** | Applies the hard limits. It can shrink or reject a trade, never enlarge one | Code | Yes, reward-to-risk check |
| **Execution** | Sends the order and confirms the stop is in place | Code | Simulated fills |
| **Reconciler** | Compares our record of positions with the broker's | Code | No |
| **Auditor** | Reviews finished trades and drafts findings for me to sign | Grok 4.7 | Journaling only |

</details>

## Why I mix models

The agent that proposes a trade and the agent that attacks it come from different companies. Models from the same provider tend to make the same mistakes, so a model is a weak judge of its own family's work.

| Model | Job here | Why this one | Price per 1M tokens, in / out |
| :-- | :-- | :-- | --: |
| **[Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/overview)** | Portfolio manager, fundamentals | Built for long, multi-step reasoning, with room for full filings | $8 / $40 |
| **[GPT-6.3 Astra](https://developers.openai.com/api/docs/models)** | Red team | Comparable top tier from a different company | $8 / $40 |
| **[Grok 4.7](https://docs.grok.com/developers/grok-4-7)** | Social tone, auditor | Searches X directly, and belongs to neither side of the trade debate | $2 / $6 |
| **Claude Opus 5.5** | Idea scoring (connected now), market conditions, chart context | Half the top-tier price for analysis that repeats all day | $4 / $20 |
| **Claude Haiku 5.5** | Pulling claims out for fact checking | Simple, high-volume work | From $0.10 / $0.50 |

These are starting picks. In a [50-day live test of 21 models](https://www.arxiv.org/abs/2511.03628), a high chatbot ranking did not predict better trading. So each model has to win its seat on my own scored trade ideas, and I lock the version until a replacement beats it on the same set.

## Data and tools: APIs and MCP

The design uses MCP where a model needs to ask its own questions, and direct API calls where code must run the same request the same way every time. Claude, GPT and Grok can all work from the same MCP connections.

Access is cut down to the job. Alpaca's MCP server turns on every tool by default, including order entry, but it can be limited to chosen toolsets. Research agents get market data and news only. The key that can place orders lives with the execution code, where no model can read it.

<details>
<summary><b>Every data source, how it connects and what it is checked against</b></summary>
<br>

| What it supplies | Main source | Connection | Checked against |
| :-- | :-- | :-- | :-- |
| Stock and options prices | [Massive](https://github.com/massive-com/mcp_massive), formerly Polygon.io | API for code, MCP for research | Alpaca market data |
| Filings and financials | [SEC EDGAR](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | API, free and no key needed | Massive fundamentals |
| News and company events | [Bigdata.com](https://bigdata.com) | MCP | The company's own release or 8-K |
| Rates and inflation | FRED | API | Massive Treasury and inflation data |
| Social posts | X, through Grok's search tool | Built into Grok | Never counts as confirmation by itself |
| Account and orders | [Alpaca](https://github.com/alpacahq/alpaca-mcp-server) | API for execution, limited MCP for research | Reconciler, after every fill |
| Trade history and results | StrategyForge | MCP | Broker records |

</details>

## How the work gets checked

In the full design, every trade has to survive four different kinds of check: a second data source, a second model, fixed rules in code, and a comparison with the broker. They fail in different ways, which is the point.

| What goes wrong | What catches it | What the system does |
| :-- | :-- | :-- |
| A price is wrong or stale | Two feeds disagree, or the timestamp is too old | Blocks new trades in that stock |
| A model makes up a number | Fact checker finds no matching source | Sends the plan back |
| The trade logic is weak | Red team's objection goes unanswered | Drops the idea and logs why |
| Every model is wrong together | Risk gate, which does not care who agrees | Caps the loss at the set limit |
| A fake headline or hidden instruction gets in | Outside text is treated as data, and research agents have no order tools | Costs a bad idea at worst, not an order |
| An AI provider goes down | Health check on every agent | Stops new trades. Stops already at the broker stay live |
| Our records do not match the broker | Reconciler | Halts new orders and alerts me |

**Agreement is not proof.** [One study of more than 350 models](https://icml.cc/virtual/2025/poster/44225) found that on one leaderboard, two models gave the same wrong answer 60% of the time when both were wrong. Agreement between Fable and Astra is useful evidence, but it is never permission to trade. The red team also works blind: it gets the plan and the evidence but not the portfolio manager's reasoning, so it cannot simply go along.

**Thinking and acting stay separate.** A [2026 survey of AI trading agents](https://arxiv.org/pdf/2611.40358) describes a test where an agent with direct control accepted all 36 unauthorized-action attacks. The version that split analysis from authority accepted none.

**Everything is recorded.** The full design saves every decision with its inputs, sources, model version, checks, approvals and broker fill. If a trade goes wrong, I can trace what each agent knew at the time.

## Risk limits and who decides

The limits are written in code, and only I can change them. I will adjust them once there are results to judge them by.

| Limit | Value | When it is hit | Status |
| :-- | :-- | :-- | :-- |
| Reward to risk at the first target | At least 1.5 to 1 | Trade rejected | In my paper bot |
| Risk on one trade | 0.5% to 1% of the account ($100 to $200), set by the trade's grade | Size cut to fit | In my paper bot |
| Total open risk | 3% ($600) | No new trades | In my paper bot |
| Loss in one day | 2% ($400) | No new trades until the next session | Proposed |
| Drop from the account's high | 10% ($2,000) | Full halt until I review it | Proposed |

The limits already in the bot apply to its day and swing trades.

Three decisions always stay with a person: changing a limit, moving to the next stage, and restarting after a full halt. The design also gives me a stop button that cancels open orders without asking any model.

## Build plan

The system earns more freedom one stage at a time, and the AI models have to beat my rules-only version before they can influence a trade.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/stages-dark.svg">
  <img src="images/stages-light.svg" alt="Five stages: rules only (running now), models watch (starting now), models take part, small real money, supervised autonomy" width="100%">
</picture>

| Stage | What changes | What it must prove to move on |
| :-- | :-- | :-- |
| **1. Rules only** (running now) | Six agents paper trade on fixed rules. Day and swing trades are tracked separately | 100 closed paper trades with complete records |
| **2. Models watch** (starting now, alongside stage 1) | Models score the same ideas but cannot affect a trade. The first one, Claude Opus 5.5, is connected | Their picks beat the rules on 100 new ideas, after costs |
| **3. Models take part** | All 12 agents run on paper | Three months ahead of the rules version, inside every limit, with each failure drill passed |
| **4. Small real money** | I approve every order | Live fills and results stay close to paper |
| **5. Supervised autonomy** | Orders inside the limits go through without me | Reviewed monthly. A broken limit sends it back a stage |

All scoring happens on new market days, not old ones. Models have already read about the past, which makes backtests look better than they are. The [2026 survey](https://arxiv.org/pdf/2611.40358) reports that AI trading agents lost 51% to 62% of their risk-adjusted return (Sharpe ratio) once tested past their training cutoff. [Another study](https://arxiv.org/html/2505.07078v5), using data from 2000 to 2024, found that earlier claims of AI outperformance shrank sharply across more stocks and longer periods.

So the goal of stage 2 is an honest answer, even if that answer is that the simple rules win.

---

*This plan covers my own account. Managing other people's money would bring legal and registration requirements that are outside this paper. Model versions, prices and data connections were checked on December 15, 2026. Nothing here is investment advice.*

**Trent Dozier** · [Back to all work samples](../README.md)
