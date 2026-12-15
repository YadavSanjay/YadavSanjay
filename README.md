## Sanjay Yadav

**Applied AI engineering for risk and finance: AI systems whose numbers you can audit.**

I'm a tech lead with 15+ years building market risk, pricing and data platforms for investment banks in New York: FRTB VaR engines, Monte Carlo IRC, equity full revaluation and cloud data platforms on AWS.

I now build AI systems for regulated finance. My work covers agentic workflows over financial data, LLM workloads that run within a fixed cost budget, and an AI-assisted SDLC in which coding agents work under locked tests and humans hold the keys.

[LinkedIn](https://www.linkedin.com/in/sanjay-yadav-nyc) · [Medium](https://medium.com/@sanav4u)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
    <img alt="Architecture: SEC filings feed XbrlRag and macro research feeds MacroRAG; both feed Faultline along with market data. RagInference serves embeddings and reranking to both RAG apps. Everything runs on AWS, provisioned by aws-genai-iac." src="assets/architecture-light.svg" width="100%">
  </picture>
</p>

### Highlights

- **Connected systems, not demos:** about 160,000 lines of Python and 9,000+ automated tests across the pinned projects below.
- **AI-assisted SDLC:** about 750 pull requests in seven weeks, built with Claude Code under locked, test-first specs, with every merge made by a human after AI code review ([ClaudeConfig](https://github.com/YadavSanjay/ClaudeConfig-Public)).
- **Measured, not asserted:** XbrlRag is graded on sealed, hand-written questions against a frontier model with tools; Faultline's VaR is backtested and every result is reproducible.
- **Production habits:** 291 tests check the live AWS estate after each apply.

### Now building

**costbound-agents:** a Python framework that runs single-agent and multi-agent LLM workloads inside a fixed dollar budget per request. It plans to the budget, paces the agent and degrades in a declared order, so every run returns an answer and states what was reduced or dropped.

### Writing

- [The LLM Plans, SQL Answers: Building an AI Analyst Whose Numbers You Can Audit](https://medium.com/@sanav4u/xbrlrag-25b8c0ba3a11)
- [85% Correct, According to Whom? Inside the Evaluation of an AI Analyst](https://medium.com/@sanav4u/xbrlrag-evaluation-21a3d4878e1a)
- [Portfolio Stress Testing With Receipts: An AI Scenario Engine Where Every Shock Cites Its Source](https://medium.com/@sanav4u/stress-testing-with-ai-scenario-engine-346d9d5f9b87)
- [My Coding Agent Can't Push, Can't Merge and Can't Rewrite the Tests](https://medium.com/@sanav4u/claudecode-ai-sdlc-financial-services-282d0dc96981)
