# Support Engineering Work Samples

Write-ups from real support and QA work at StrategyForge, a trading journal that imports trades from brokerage accounts through SnapTrade, an API aggregator. Most of the hard problems live in that pipeline, between what the vendor documents and what a broker actually sends.

Each write-up is one case: what was reported, how I reproduced it, what the logs and API responses proved, what went to development, and what I told the customer. Every log line, API response and code snippet is real; account identifiers are removed.

Also here: **[Designing an Agentic Hedge Fund](#ai-system-design)**, an AI system design with a working paper-trading bot behind it.

---

### [The Account Balance Was Wrong on Every Trade](Debugging%20an%20API%20Integration%20at%20StrategyForge.pdf)

A user's trade history showed the same account balance on all 32 trades, and it was the wrong number. Reproduced with the user watching the logs, traced through two API responses and the vendor's documentation to a bug in our sync, and sent to development with the evidence: the only fix is a running balance computed from the transaction history.

### [I Asked for May and Got August](date-range-that-fetched-the-wrong-period.pdf)

A sync for May returned trades from August, with no error. SnapTrade's own request log showed we were sending a day count instead of the dates. Two defects on our side, a third caught while testing the fix, and a vendor limit found in their documentation that no fix on our side can get past.

### [A Trade Worth $11 That Reported $8,241](fractional-quantities-corrupting-pnl.pdf)

Found by reading the raw broker payload instead of the vendor's documentation. Three defects in three layers, sent to development as one bug because fixing any one alone replaces one wrong number with another. Testing the fix found two more problems hiding each other, and the same defect in the CSV upload path.

### [Three Tickets, One Cause](the-function-that-was-never-called.pdf)

Three tickets that looked unrelated. Two were one duplicate check that both missed real duplicates and threw away real trades, while the correct check sat in the code with nothing calling it. Checked against the vendor's field definitions and a competitor's re-sync policy before the recommendation went to development. The third was a raw HTML error page shown to the user.

### [The Logs Were Leaving Things Out](logs-that-lied-by-omission.pdf)

A log line that should have been there was not, and the first conclusion was wrong. The hosting platform drops everything past 500 lines a second and says so in the log. Two recommendations: per-item logging behind a switch, and a build stamp on every boot.

### [Test Cases: Broker Import and Sync](qa-test-cases-broker-import.pdf)

Scripted and boundary cases for the broker sync, run against a real connection on staging: the 24-hour window at its edges, a second sync in the same period, and several accounts under one broker login. Three of the five failed and are tracked in Jira.

---

## AI System Design

<a href="agentic-hedge-fund/README.md"><img src="agentic-hedge-fund/images/banner.svg" alt="Designing an agentic hedge fund" width="100%"></a>

### [Designing an Agentic Hedge Fund](agentic-hedge-fund/README.md)

A 12-agent design that mixes Claude, GPT and Grok, with fact checking, a red team and hard risk limits in plain code. Six agents are already placing paper trades on fixed rules, and the first AI model is connected to score their ideas without being able to touch a trade. The page says what is running and what is still design.

---

**Trent Dozier** · [linkedin.com/in/trent-dozier](https://linkedin.com/in/trent-dozier) · trentmdozier@gmail.com
