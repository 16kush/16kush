<h1 align="center">Hi, I'm Kush 👋</h1>

<p align="center">
  Software Engineer at Odoo · Java, Python &amp; Agentic AI<br>
  I build Java 21 tooling for payment systems and agentic AI workflows that hunt bugs, review code and keep coding agents in check.
</p>

<p align="center">
  <a href="https://16kush.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/16kush">LinkedIn</a> ·
  <a href="https://leetcode.com/16kush">LeetCode</a>
</p>

## Payments engineering in Java

Four open-source Java 21 projects for the parts of moving money that break quietly: duplicate requests, mismatched ledgers, malformed payment messages and unsafe dead-letter replays. Each one is built on invariants it checks, with green CI and real numbers in its README.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/16kush/idemcheck"><img src="assets/Idemcheck.png" alt="idemcheck: 8 copies, a crash after the commit, exactly 1 side effect"></a>
      <h3><a href="https://github.com/16kush/idemcheck">idemcheck</a></h3>
      Checks that a service books <b>exactly once</b>. Fires duplicate requests at the same time, crashes it before or after the DB commit, the Kafka ack or the HTTP response, retries, then counts side effects.
      <ul>
        <li>Catches 5 classic bugs in its demo service: missing unique key, check-then-act race, <code>@Transactional</code> self-call, key reuse, dual write without an outbox.</li>
        <li>Seeded, replayable failures with a redacted timeline.</li>
        <li>JDBC and Kafka fault proxies, JUnit 5 extension, Spring Boot example on Postgres + Kafka in Testcontainers.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/16kush/recon-core"><img src="assets/ReconCore.png" alt="recon-core: two streams, a watermark window, match or break"></a>
      <h3><a href="https://github.com/16kush/recon-core">recon-core</a></h3>
      Streaming two-stream reconciliation where <b>arrival order cannot change the result</b>.
      <ul>
        <li>Exact, tolerance and capped 1:N / N:1 split matching inside event-time watermark windows.</li>
        <li>Per-currency conservation and completeness invariants; money as minor units, never <code>double</code>.</li>
        <li>1M entries in a 256 MB heap at ~1.5M entries/s (JMH); Postgres checkpoints, OpenTelemetry metrics.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/16kush/iso20022-kit"><img src="assets/Iso20022Kit.png" alt="iso20022-kit: pacs.008, hardened parse, 15 rules"></a>
      <h3><a href="https://github.com/16kush/iso20022-kit">iso20022-kit</a></h3>
      Validates and <b>semantically diffs</b> ISO 20022 payments (<code>pacs.008</code>, <code>pacs.009</code>, <code>pain.001</code>).
      <ul>
        <li>XXE-hardened parser and 15 public invariant rules.</li>
        <li>Diff that ignores volatile fields, PII redaction, AssertJ assertions.</li>
        <li>Picocli CLI with text, JSON and SARIF output for CI. 72 tests, no Docker.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/16kush/dlq-gate"><img src="assets/DlqGate.png" alt="dlq-gate: plan, hash lock, canary"></a>
      <h3><a href="https://github.com/16kush/dlq-gate">dlq-gate</a></h3>
      A pre-flight gate for <b>Kafka dead-letter replays</b>: nothing is re-sent until a reviewed plan says it is safe.
      <ul>
        <li>Read-only plan checks payloads against the <b>target</b> JSON Schema and breaks retry loops from Spring Kafka's existing DLT headers.</li>
        <li>Replays are locked to the reviewed plan's hash, rate-capped with Resilience4j, and stopped if a canary batch bounces back.</li>
        <li>Postgres (Flyway) ledger with an honest at-least-once crash window; end-to-end tests on KRaft Kafka and Postgres in Testcontainers.</li>
      </ul>
    </td>
  </tr>
</table>

## Agentic AI: what I'm building now

I use Claude Code, Gemini CLI and agy every day, and most of my side work is about making them reliable: give each agent a narrow job, make it back its claims with evidence, and keep secrets and destructive commands out of reach.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/16kush/agentic-workbench"><img src="assets/AgenticWorkbench.png" alt="agentic-workbench: hunter, verifier and archivist agents"></a>
      <h3><a href="https://github.com/16kush/agentic-workbench">agentic-workbench</a></h3>
      Patterns from my daily setup across Claude Code, Gemini CLI and agy, made generic:
      <ul>
        <li><b>Hunt → verify → archive</b>: 7 tiered subagents (<code>fast</code> / <code>balanced</code> / <code>reasoning</code>) with depth-1 delegation and JSON schemas.</li>
        <li><b>Blind-review council</b>: models rank anonymised answers (Borda + <code>E → A</code> order flip), and every cited <code>path:line</code> is verified on disk.</li>
        <li><b>Cross-vendor second opinions</b>, redacted and reconciled against the code.</li>
        <li><b>Code-enforced guardrails</b>: one permission policy compiled for three CLIs, a pre-tool command guard that sees through subshells and wrappers, 3-level secret/PII redaction, and AppArmor OS sandboxing.</li>
        <li><b>Context &amp; evals</b>: 17+ progressive-disclosure skills, trigger/contract evals, 100k/150k statusline budget hooks, per-turn auto-commit, and <code>ast-grep</code> rules.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/16kush/agent-session-manager"><img src="assets/AgentSessionManager.png" alt="Agent Session Manager: sessions list with demo data"></a>
      <h3><a href="https://github.com/16kush/agent-session-manager">Agent Session Manager</a></h3>
      A local console to search, observe and clean up Claude, Gemini and agy sessions: live sessions, transcripts, token usage, skills and plans.
      <br><br>
      FastAPI and Pydantic backend, Git/worktree &amp; port monitors, 115 pytest and 37 JS tests, and CI on GitHub Actions (Python 3.11 to 3.14).
    </td>
  </tr>
</table>

**Open-source agent skills for Odoo developers** (on my work account, [@kush-odoo](https://github.com/kush-odoo)):

- [**odoo-skills**](https://github.com/kush-odoo/odoo-skills): bug analysis against git history, dead-code scanners, senior design review, Owl 3 migration specs, and a services-apps expert that relearns itself from the current code. [Guided tour](https://kush-odoo.github.io/odoo-skills/).
- [**odoo-test-guideline**](https://github.com/kush-odoo/odoo-test-guideline): when to add, extend or skip a test and at which level, built from a read of ~63,000 Odoo tests and tours, and evaluated on real cases (4/4 with the skills on the case that separates them, 0/4 without). Comes with `odoo-test-check` scripts that lint changed tests and rank slow ones. [Summary page](https://kush-odoo.github.io/odoo-test-guideline/artifact.html).

## Journey

| When | Chapter |
| --- | --- |
| **2026** | **Payments engineering in Java.** [idemcheck](https://github.com/16kush/idemcheck) (exactly-once testing under duplicates and crashes), [recon-core](https://github.com/16kush/recon-core) (streaming reconciliation, 1M entries in 256 MB) [iso20022-kit](https://github.com/16kush/iso20022-kit) (ISO 20022 validation and semantic diff) and [dlq-gate](https://github.com/16kush/dlq-gate) (safe Kafka dead-letter replays). |
| **2025 – now** | **Agentic engineering.** Open-source [Odoo agent skills](https://github.com/kush-odoo/odoo-skills) with evals (4/4 vs 0/4 on the deciding case). A hunt → verify → archive bug pipeline on 7 tiered subagents, browser QA driven by plain-language flow files, and guardrails as code across 3 CLIs: one permission policy, a command guard, AppArmor sandboxing and secret redaction. |
| 2024 – now | **Software Engineer, Odoo.** 15+ partners in 5+ countries: Odoo 14→17 migration (300+ users), PostgreSQL query tuning (up to 85% lower server load), bank payment API integration (IMPS/NEFT/RTGS), 20+ OWL customisations, and linear-programming stock optimisation (70% storage cost cut). Now on the core services apps: Planning, Field Service, Helpdesk, Timesheets and Project. |
| 2023 | **Applied ML.** [Aushadhi Buddy](https://github.com/16kush/Aushadhi-Buddy) (medical chatbot), [driver drowsiness detection](https://github.com/16kush/Driver-Drowsiness-Detection), [brain tumour detection](https://github.com/16kush/Chittis-Brain-Tumor-Detection). |
| 2022 | **Web and ML foundations.** [Avinya](https://github.com/16kush/Avinya) (peer-to-peer learning platform), IBM AI Engineering certificate. |
| 2020 – 2024 | **B.E. in Information & Communication Technology**, Adani University. |

## Skills

**Agentic AI & context engineering:** multi-agent workflows · Claude Code · Gemini CLI · 7 tiered subagents · 17+ progressive-disclosure skills · pre-tool hooks & policy compiler · AppArmor sandboxing · LLM trigger & contract evals · 3-level redaction · context-budget & auto-commit lifecycle · cross-model verification

**Java & payments engineering:** Java 21 · Spring Boot · Kafka · PostgreSQL & Flyway · JUnit 5, AssertJ & Testcontainers · idempotency & transactional outbox · fault injection & seeded replay · streaming reconciliation · Kafka DLQ replay safety · Resilience4j · ISO 20022 · JMH · OpenTelemetry & Micrometer

**Backend & databases:** Python · Odoo ORM · PostgreSQL (query tuning & migrations) · MongoDB · Redis · SQL reporting · FastAPI · Pydantic · Payment APIs (IMPS/NEFT/RTGS) · REST & SOAP APIs

**Frontend:** JavaScript · OWL · React · HTML & CSS

**Cloud, testing & tooling:** Pytest · Playwright · GitHub Actions · Docker · AWS (EC2, Lambda) · Kubernetes · Jenkins · Power BI · ast-grep · Git · Linux

**Data, optimization & ML:** NumPy · Pandas · PyTorch · TensorFlow · scikit-learn · XGBoost · OpenCV · NLP · Linear programming · Apache Spark

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=16kush&show_icons=true&hide_border=true&theme=default" alt="GitHub stats">
</p>
