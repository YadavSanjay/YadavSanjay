[README.md](https://github.com/user-attachments/files/36398850/README.md)
## Sanjay Yadav

**Applied AI engineering for risk and finance: AI systems whose numbers you can audit.**

I'm a tech lead with 15+ years building market risk, pricing and data platforms for investment banks in New York: FRTB VaR engines, Monte Carlo IRC, equity full revaluation and cloud data platforms on AWS.

I now build AI systems for regulated finance. My work covers agentic workflows over financial data, LLM workloads that run within a fixed cost budget, and an AI-assisted SDLC in which coding agents work under locked tests and humans hold the keys.

[LinkedIn](https://www.linkedin.com/in/sanjay-yadav-nyc) · [Medium](https://medium.com/@sanav4u)

---

### What I've built

Five connected open-source systems. Together they hold about 160,000 lines of Python and more than 9,000 automated tests, built with Claude Code under a locked, test-first process.

```mermaid
flowchart TB
    SEC["SEC EDGAR<br/>Inline XBRL filings"]
    MAC["Central-bank, agency<br/>and house research"]
    MKT["Rates, equity, credit,<br/>options and FX data"]

    subgraph AWS["Deployed on AWS by aws-genai-iac (Terraform, private networking, KMS)"]
        XBRL["<b>XbrlRag</b><br/>Cited, audited answers<br/>over SEC filings"]
        MACRO["<b>MacroRAG</b><br/>Citation-gated<br/>macro shock vectors"]
        FAULT["<b>Faultline</b><br/>QuantLib pricing, VaR/ES,<br/>AI-grounded stress tests"]
        INF["<b>RagInference</b><br/>Shared embed +<br/>rerank service"]
    end

    SEC --> XBRL
    MAC --> MACRO
    MKT --> FAULT
    XBRL -- "fundamentals" --> FAULT
    MACRO -- "shock vectors" --> FAULT
    XBRL -.- INF
    MACRO -.- INF
```

| Project | What it does | Why it matters in a bank |
|---|---|---|
| [**Faultline**](https://github.com/YadavSanjay/faultline) | Prices a 38-trade, multi-asset book with QuantLib (swaps, Bermudan swaptions, CDS, options, bonds, FX). Computes VaR and expected shortfall with Kupiec and Christoffersen backtests, runs 10 correlated stress scenarios and reverse stress tests. LLM agents draft scenarios, and each must pass an evidence-grounding gate. | Stress testing where every shock cites its source and every result is reproducible from a git SHA, a config hash and a market-data snapshot. |
| [**XbrlRag**](https://github.com/YadavSanjay/XbrlRag) | Answers questions over 10-K, 10-Q and 20-F filings for 33 S&P 100 companies. Every figure resolves to an XBRL fact through SQL; the LLM never does the arithmetic. An independent verifier removes unsupported statements. | Measured against sealed, hand-written questions and a frontier model with tools, with "confident but wrong" tracked as its own rate. |
| [**MacroRAG**](https://github.com/YadavSanjay/MacroRag) | Turns central-bank, agency and research publications into stress-scenario shock vectors. A deterministic gate ladder drops any number it can't trace to a dated source passage. | Replaces the undocumented step where an analyst types scenario shocks by hand. |
| [**RagInference**](https://github.com/YadavSanjay/RagInference) | One CPU-only service for embeddings and reranking, shared by every RAG app. | Cut client memory from 4.0 GB to 0.5 GB, with identical scores. |
| [**aws-genai-iac**](https://github.com/YadavSanjay/aws-genai-iac) | Terraform and Terragrunt for the AWS estate that runs all of the above: private networking, KMS, Secrets Manager, Fargate, RDS. | 291 tests verify the live AWS resources after each apply. Parking the estate takes it from about $4 a day to $0.68. |

### How I work with coding agents

[**ClaudeConfig**](https://github.com/YadavSanjay/ClaudeConfig-Public) holds the engineering process around Claude Code:

- **Tests are written from a spec, proven to fail, then locked.** The agent that writes the code can't edit them.
- **The writer isn't the judge.** Reviews run in a fresh context, and a second agent tries to disprove every serious finding.
- **Hard limits live outside the agent.** Agents get read-only GitHub tokens and scoped AWS identities. Humans push and merge.

About 750 pull requests went through this process in seven weeks.

### Now building

- **costbound-agents:** a Python framework that runs single-agent and multi-agent LLM workloads inside a fixed dollar budget per request. Small requests run as they are, with the budget as a safety net. A request that could exceed the budget is planned first: the framework estimates each step's cost, fits the plan to the budget, paces the agent and degrades in a declared order when money runs short. No run ends in a mid-flight cutoff; every run returns an answer and states what was reduced or dropped.

### Writing

- [The LLM Plans, SQL Answers: Building an AI Analyst Whose Numbers You Can Audit](https://medium.com/@sanav4u/xbrlrag-25b8c0ba3a11)
- [85% Correct, According to Whom? Inside the Evaluation of an AI Analyst](https://medium.com/@sanav4u/xbrlrag-evaluation-21a3d4878e1a)
- [Portfolio Stress Testing With Receipts: An AI Scenario Engine Where Every Shock Cites Its Source](https://medium.com/@sanav4u/stress-testing-with-ai-scenario-engine-346d9d5f9b87)
- [My Coding Agent Can't Push, Can't Merge and Can't Rewrite the Tests](https://medium.com/@sanav4u/claudecode-ai-sdlc-financial-services-282d0dc96981)

### Toolkit

- **Domain:** market risk (VaR, ES, FRTB, IRC), stress testing, derivatives pricing, fixed income, equity derivatives
- **AI:** Claude Code, Claude SDK, RAG, MCP, Qdrant hybrid search, LLM evaluation, cost and audit controls
- **Engineering:** Python, Java, Spark, Kafka, PostgreSQL, FastAPI, React
- **Cloud:** AWS (ECS Fargate, EKS, RDS, S3, KMS, IAM), Terraform, Terragrunt, Docker

<sub>Personal projects, shared as-is. Nothing here is investment advice.</sub>
