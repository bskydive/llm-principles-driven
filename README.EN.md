# Configuring Codex/Claude CLI Agents: Practical Experience Organizing Work and the PrinciplesDriven Approach.

[Russian README](./README.RU.md)

## Contents

* [Part 1: The Prose Version](./EN/19.prose.workspace-rules-principles.en.md)
* [Part 2: The Principles](./EN/15.principles.workspace-rules-principles.en.md)
* [Part 3: The Prompt](./EN/17.prompt-audit.workspace-rules-principles.en.md)

## What the Principles Are

This is a condensed account of my experience configuring rules and agents for Codex and Claude, tested through several months of daily use, dozens of personal projects, and a migration between two LLM harnesses. The principles define goals and constraints for an audit; how they are implemented depends on the tasks and workspace.

## How My Principles Differ from Similar Approaches

It comes down to a combination of several features:

- The principles form a separate layer of assessment: they are used to check rules and skills for drift. They are independent of any particular implementation.
- Periodic auditing of the rule corpus against the principles.
- The approach grew out of a personal workspace with isolated projects and agents working in parallel. It contains substantially more documentation and rules than source code maintained by agents.
- The principles emphasize project isolation, coordination of parallel writes, loading instructions on demand, and resuming work from a saved plan. This mitigates agents' main challenges: long-running autonomous work and context rot when working with long contexts.

## Who Might Find the Principles Useful

People who enjoy optimizing the rules for autonomous operation. Those who work extensively with agent skills and keep pushing for reliable behavior, against the odds.

I call my approach PrinciplesDriven. In it, the principles provide a basis for auditing and changing the rule corpus. The approach complements SpecDriven and EvalDriven: it helps optimize rules so that agents complete tasks faster and at lower cost while meeting defined input/output contracts and verifiable criteria for result quality.

I have also found the principles useful for sharing my experience and finding an existing rule corpus or set of principles suited to my tasks more quickly. My experience and rule corpus are now collected in a concise, carefully reviewed form. I know my way around them and can use or discuss them without a learning curve.

## Implementation

These principles can be used as:
* a foundation for creating skills and rules for personal use
* a `constitution` artifact within a more complex framework of specifications and skills [Github Spek kit](https://github.com/github/spec-kit/tree/main)
* a standalone audit skill and an extension of the [Fission-AI/OpenSpec](https://github.com/Fission-AI/openspec) framework’s rules

## TODO

* review and fix english translation
* make live audit report evidence

## How to ask questions

* [linkedin](https://www.linkedin.com/in/stepanovv)
* [telegram](https://t.me/stepanovv_ru)


## Additional Links

### Context Problems

* [Why Large Context Windows Do Not Work](https://habr.com/ru/articles/1041926/)
* [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot)
* [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/html/2307.03172)
* [Context Length Alone Hurts LLM Performance Despite Perfect Retrieval](https://arxiv.org/html/2510.05381v1)
* [Intelligence Degradation in Long-Context LLMs: Critical Threshold Determination](https://arxiv.org/html/2601.15300v1)
* [Dense Contexts Are Difficult Contexts: Lexical Density as a Hidden Factor in LLM Degradation](https://www.alphaxiv.org/ru/abs/2606.06203)
* [What is the Lost in the Middle Problem in LLMs and How to Fix](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms)

### Rule Evaluation

* [promptfoo](https://www.promptfoo.dev/docs/intro/) - Open-source CLI/library for evals, prompt/model comparisons, red teaming, and CI/CD
* [LangSmith](https://docs.langchain.com/langsmith/evaluation) - Datasets, experiments, tracing, run comparisons, and online/offline evaluators
* [Braintrust](https://www.braintrust.dev/docs) - Evals, prompt evaluation, production monitoring, quality/cost/latency tracking
* [TruLens](https://www.trulens.org/) - Evaluation and observability for LLM/RAG applications
* [Arize Phoenix](https://phoenix.arize.com/) / [Galileo](https://www.galileo.ai/) / [Langfuse](https://langfuse.com/) - LLM observability, tracing, evals, and monitoring
* [OpenAI Evals](https://developers.openai.com/api/docs/guides/evals) - Documentation for an evaluation platform whose deprecation has been announced. Status and timelines are listed in [deprecations](https://developers.openai.com/api/docs/deprecations). The vendor recommends migrating to promptfoo.

### Similar Principle Collections and Ready-Made Rule Corpora


| Article or Tool | Similarities to the Principles | Main Difference |
|-------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Nick Tune - Coding Agent Development Workflows](https://nick-tune.me/blog/2026-01-07-coding-agent-development-workflows/)  January 7, 2026 | Principles are separated from a particular implementation: teams choose tools and the rules for using them. Shared conventions serve as a single source for different agents and review tools. The process improves in response to discovered errors; subagents help limit context. | The main focus is the development process and the quality of its results, through to a completed PR. The article does not present a separate systematic audit of the instruction corpus against principles, with assessments of descriptions, application, and unverified aspects. |
| [Synaptic Labs - Principle-Driven AI Collaboration](https://www.synapticlabs.ai/blogs/pact-framework-code-phase-guide)  June 18, 2025 | Principles are explicitly communicated to the agent; decomposition, result verification, iterative improvement, and engineering constraints are used. | The principles primarily describe the quality of generated code: component responsibilities, dependencies, error handling, and other conventions. They are included directly in implementation assignments. |
| [Superpowers](https://github.com/obra/superpowers) | Plans, delegation to subagents, result verification, and skill loading. Testing the skills themselves against scenarios before and after a change is especially close to this approach. | A ready-made set of skills and development processes; principles are tied to specific working methods, including design approval, TDD, and reviews. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | The project “constitution” sets principles for subsequent stages. The `analyze` command checks consistency among the specification, plan, and tasks, detecting gaps and contradictions. | This is a direct counterpart to the principles, but it primarily checks development documentation for an individual feature. The principles have a broader audit subject: general and project rules, skills, hooks, and their combined effect. [Spec Kit Documentation](https://github.github.io/spec-kit/reference/agentic-sdd.html) |
| [GSD Core](https://github.com/open-gsd/gsd-core) | Decomposition into phases and plans, parallel work, subagents with separate contexts, and state persistence. It has its own design and workflow conventions. | A ready-made product development process. The principles describe GSD's structure and operation; my document focuses on auditing the workspace rule corpus. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Intent, requirements, design, and tasks are saved in Markdown; completed changes are archived. This aligns well with the requirement to preserve decision rationales outside the conversation. | The approach centers on the lifecycle of a requirements change. Agent coordination and rule quality assessment are not its primary purpose. |
| [Beads](https://github.com/gastownhall/beads) | Persistent task memory, dependencies, selection of work ready for execution, and state handoff between sessions. | Instead of Markdown plans and a roadmap, it uses a dedicated tracker built on Dolt. It addresses task state storage but does not, by itself, define audit principles. |
| [MCP Agent Mail](https://github.com/Dicklesworthstone/mcp_agent_mail) | Messages between agents and advisory file reservations reduce conflicts in parallel work. | Reservations are tied to an agent and an expiration time. Under the principles, the owner is a session, and TTL expiration alone does not authorize takeover. Reservations also do not block arbitrary filesystem writes. |
| [12-Factor Agents - HumanLayer](https://github.com/humanlayer/12-factor-agents) | Context control, explicit state, stopping and resuming, small specialized agents, and moving suitable logic into ordinary code. | Principles for building agent applications and harnesses. My text concerns configuring rules in an existing harness CLI environment. |
| [Advanced Context Engineering - HumanLayer](https://www.humanlayer.dev/blog/advanced-context-engineering) | Research → plan → execution; subagents isolate search context and return summaries; decisions are saved before a context change. | The main focus is working with complex existing codebases. Human review of research and plans plays a major role. |

### More Complex Alternatives

This section collects AppServer+MCP+harness combinations that work with codex. Directions for future work.

| Repository | Created / Updated | Main Capabilities and Limitations |
|-------------|----------------------------|------------------------------------|
| [aresyn/codex-control-plane-mcp](https://github.com/aresyn/codex-control-plane-mcp) | 2026-06-17 / 2026-09-09 | Provides asynchronous operations, approvals, Plan Mode, protection against duplicate submission, state persistence in SQLite, diagnostics, and compaction management.
| [j-pollack/codex-app-server-mcp](https://github.com/j-pollack/codex-app-server-mcp) | 2026-08-31 / 2026-08-31 | A pool of parallel Codex agents through a single App Server; nonblocking launch, collection of group results, steering, resume/fork, approvals, and bounded event output. In-memory worker registry. |
| [wyrd-company/async-codex-mcp](https://github.com/wyrd-company/async-codex-mcp) | 2026-05-29 / 2026-10-18 | Connection to an already running App Server, asynchronous tasks, JSON session records on disk, questions and notifications through callback tools, and integration with Claude Code. Interactive App Server requests are not supported: its own callback questions do not replace all types of approvals. |
| [redmikarimo/codex-supervisor-mcp](https://github.com/redmikarimo/codex-supervisor-mcp) | 2026-07-31 / 2026-08-14 | Launch, monitoring, steering, interruption, and reading saved conversations; explicit approvals for commands and files; Linux instructions. Event buffers and pending requests are held in memory. |
| [xihuai18/codex-mcp](https://github.com/xihuai18/codex-mcp) | 2026-02-16 / 2026-04-03 | Four MCP tools, asynchronous sessions, event polling, permission management, and fork; App Server and a fallback `codex exec` mode. Interactive approvals are unavailable in exec mode; |
| [zai-one/codex-mcp](https://github.com/zai-one/codex-mcp) | 2026-08-05 / 2026-09-26 | SQLite jobs, schedules, retries, goals and budgets, approvals, compact, an audit trail, and worktree lanes. The repository is archived. Suitable for studying the architecture or creating a fork. |
