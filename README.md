**English** · [繁體中文](./README.zh-TW.md)

<img src="./assets/profile-cover.svg" width="100%" alt="">

# Ted Huang

**Enterprise IT, manufacturing systems, cybersecurity, and applied AI**

When a production line stopped, supervisors needed to know which machine stopped, for how long, and what that meant for output. My team and I connected more than 100 packaging and filling machines to SQL Server and replaced manual production reporting with automated daily reports on overall equipment effectiveness (OEE).

Today I work in cybersecurity across manufacturing sites and build AI software. I design for questions people need to answer for themselves. What did the model provider receive? Which record supports this sentence? Does the configuration a machine reports match the one I assigned?

[Website](https://www.ted-h.com/) · [Portfolio](https://teddashh.github.io/?lang=en) · [LinkedIn](https://www.linkedin.com/in/teddashh/) · [Email](mailto:ted@ted-h.com)

## Featured projects

| Project | What people can do |
| --- | --- |
| [Training System](https://teddashh.github.io/cases/Training-System/?lang=en) | Practice a shift handoff, then apply the rule to a new order. Supervisors can check attendance, completion, and scores separately. [Try the case](https://teddashh.github.io/Training-System/demo/?lang=en&course=handover) |
| [Control AI Chat](https://teddashh.github.io/cases/Control-AI-Chat/?lang=en) | Assign models and budgets by group, check prompts and replies, and review policy decisions alongside costs. |
| [AI-Sister](https://teddashh.github.io/cases/AI-Sister/?lang=en) | Search local screen text and open the record behind each sentence. With consent, the selected assistant receives matching text and sources. |
| [Relay Desk](https://teddashh.github.io/cases/helpdesk-system/?lang=en) | Trace a repair conversation back to the laptop in question by linking support tickets to the asset record. |
| [AI-Intune](https://teddashh.github.io/cases/AI-Intune/?lang=en) | Compare reported settings with assigned versions. Review an independent verification report before expanding a software rollout. |
| [Freedom Platform](https://teddashh.github.io/cases/freedom-platform/?lang=en) | As a FreeTWAI contributor, I labeled preview features so members can see which agent connections still need authorization. |

I also built [Ai-Sister Web](https://ai-sister.com/) for comparing answers and reviews from several models. The AI-Sister desktop project above focuses on finding and citing records from your own computer.

## Experience and research interests

- **Cybersecurity** · As Assistant Manager, Cybersecurity, I review incidents, identities, application permissions, and endpoint controls across plants. In my software projects, I give operators ways to check permissions, versions, and execution records.
- **Manufacturing systems** · At Diamond Wipes International, I served as IT Manager and later as Director of Organizational Development / Information Technology. I designed the technical architecture for a Dynamics NAV reimplementation that brought together bills of materials, routings, material requirements planning, and lot traceability across plants. We used wireless barcode scanning to record receipts, picks, and inventory transfers.
- **Business intelligence** · I led the Domo rollout. My team used SQL and ETL to combine ERP, Salesforce, and internal data in more than 100 dashboards and KPI cards across finance, operations, sales, HR, marketing, and production. Managers could review downtime, yield, on-time delivery, and margin.
- **Information retrieval and human oversight** · I studied computer science and information engineering at National Central University in Taiwan and earned an M.S. in Computer Information Systems at Florida Institute of Technology. For my capstone, I built a browser toolbar that queried YouTube, ESPN, and Google. I also proposed routing unanswered requests to people. Today I study how readers can trace AI answers back to their sources.

## Public projects and collaborations

[Project index](./projects/README.md) · [How to read the case studies](https://github.com/TED-H-com/teddashh/blob/main/docs/portfolio.md)

<!-- projects:start -->
<!-- Generated from hub.json in TED-H-com/ted-h-com.github.io by kit/render_profile.py. -->

29 projects in four groups. Expand a group to see current scope, status, and source code.

<details>
<summary><strong>Enterprise systems and cybersecurity</strong> (5)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Training-System/?lang=en">Training System</a></strong><br><sub>ACTIVE</sub></td>
    <td>A shift lead finds 108 units on the cart against 120 on the order. This training system lets learners practice the handoff, then tests their judgment on a different order.<br><sub>Python · Django · TypeScript · SCORM 2004 · <a href="https://github.com/teddashh/Training-System">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/helpdesk-system/?lang=en">Relay Desk</a></strong><br><sub>ACTIVE</sub></td>
    <td>Support staff open a ticket from an assigned laptop, reply to its user, and find that conversation in the asset history. Relay Desk also imports inventory from Snipe-IT.<br><sub>TypeScript · PostgreSQL · Redis · Docker · <a href="https://github.com/teddashh/helpdesk-system">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/ai-security-scanner/?lang=en">ai-security-scanner</a></strong><br><sub>ACTIVE</sub></td>
    <td>Reviewers can trace each finding to its source and see which checks finished, failed, or were skipped. The desktop app exports reports in English and Traditional Chinese.<br><sub>Rust · Tauri · React · <a href="https://github.com/TED-H-com/ai-security-scanner">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Freedom-VPN/?lang=en">Freedom VPN</a></strong><br><sub>ACTIVE</sub></td>
    <td>Organizations running their own NetBird network can manage memberships, devices, and usage across exit nodes. Operators supply the infrastructure.<br><sub>Go · TypeScript · NetBird · <a href="https://github.com/TED-H-com/Freedom-VPN">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/idn-homograph-example/?lang=en">IDN Homograph Demo</a></strong><br><sub>STABLE</sub></td>
    <td>A bilingual awareness exercise asks readers to compare two similar web addresses, then explains how Unicode characters can make different names look alike.<br><sub>HTML · CSS · JavaScript · <a href="https://github.com/TED-H-com/idn-homograph-example">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>AI governance and model evaluation</strong> (9)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Control-AI-Chat/?lang=en">Control AI Chat</a></strong><br><sub>ACTIVE</sub></td>
    <td>Administrators assign models by group and set spending limits. The chat service checks prompts and replies against policy and records decisions for auditors.<br><sub>TypeScript · Hono · React · SQLite · Docker · <a href="https://github.com/TED-H-com/Control-AI-Chat">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/AI-Sister/?lang=en">AI-Sister</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>Find an earlier screen by searching text recognized on your computer. In this alpha, a selected AI tool can receive matching text with your permission and cite the source.<br><sub>Tauri 2 · Rust · SQLite · Local OCR · <a href="https://github.com/TED-H-com/AI-Sister">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-chat-desktop/?lang=en">Multi-AI Chat Desktop</a></strong><br><sub>STABLE</sub></td>
    <td>Assign four AI services to draft and review an answer. Desktop snapshots and replay let you inspect the exchanges that led to the final draft.<br><sub>Tauri 2 · React · TypeScript · Rust · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-chat/?lang=en">Multi-AI Chat</a></strong><br><sub>ACTIVE</sub></td>
    <td>A Chrome side panel coordinates four signed-in AI tabs. It saves progress so a browser extension restart can resume the discussion.<br><sub>Chrome MV3 · React · TypeScript · <a href="https://github.com/TED-H-com/multi-ai-chat">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-terminal/?lang=en">Multi-AI Terminal</a></strong><br><sub>PAUSED</sub></td>
    <td>A local coding workspace assigns tasks in stages. The report distinguishes generated code, review decisions, and work that passed verification.<br><sub>TypeScript · React · Node.js · Tauri 2 · <a href="https://github.com/TED-H-com/multi-ai-terminal">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/ai-brainstorming/?lang=en">AI Brainstorming</a></strong><br><sub>PAUSED</sub></td>
    <td>Submit an idea for 5, 12, or 16 rounds of review. A saved link lets you return to the discussion and download the transcript as Markdown.<br><sub>Hono · React · SQLite · OpenRouter · <a href="https://github.com/TED-H-com/ai-brainstorming">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/claude-idea-review-skill/?lang=en">Claude Idea Review Skill</a></strong><br><sub>STABLE</sub></td>
    <td>Claude examines an idea from four perspectives and saves a printable report with a recommendation and a stopping condition.<br><sub>Claude Code skill · Python · <a href="https://github.com/TED-H-com/claude-idea-review-skill">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/metamuse-cli/?lang=en">MetaMuse CLI</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>Search imported comments and transcripts locally, then save a draft with citations that lead back to the original passages.<br><sub>Python · CLI · MCP · SQLite · <a href="https://github.com/TED-H-com/metamuse-cli">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Web_Comfyui/?lang=en">Web ComfyUI</a></strong><br><sub>ACTIVE</sub></td>
    <td>Organize characters, media, and generation jobs in one web console. The public demo shows the controls. Generating media requires a separate ComfyUI installation.<br><sub>Python · ComfyUI · JavaScript · <a href="https://github.com/TED-H-com/Web_Comfyui">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>AI agents and automation</strong> (9)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/AI-Intune/?lang=en">AI-Intune</a></strong><br><sub>ACTIVE</sub></td>
    <td>A separate verifier checks whether a deployment reached the intended state. Operators can compare that verdict with the installation log on Linux, macOS, and Windows.<br><sub>Go · Linux · macOS · Windows · <a href="https://github.com/TED-H-com/AI-Intune">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/bat-agent-connector/?lang=en">Better Agent Dashboard</a></strong><br><sub>ACTIVE</sub></td>
    <td>Project teams can open the original issue, discuss a proposed change, and inspect delivery records from the same web or desktop workspace.<br><sub>Python · Web · Tauri · MCP · <a href="https://github.com/TED-H-com/bat-agent-connector">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/agentic-smart-home/?lang=en">Agentic Smart Home</a></strong><br><sub>ACTIVE</sub></td>
    <td>The local Home Assistant integration lists discovered devices and asks an administrator to review them before adding them through supported setup flows.<br><sub>Python · Home Assistant OS · <a href="https://github.com/TED-H-com/agentic-smart-home">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/TokenMonster/?lang=en">TokenMonster</a></strong><br><sub>PAUSED</sub></td>
    <td>A local dashboard compares token usage across four coding tools. Eleven companion characters unlock as the usage records reach milestones.<br><sub>TypeScript · Electron · Node.js · SQLite · <a href="https://github.com/TED-H-com/TokenMonster">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/mcp-memory-server/?lang=en">MCP Memory Server</a></strong><br><sub>PAUSED</sub></td>
    <td>Keep decisions, resolved issues, and open questions in separate SQLite databases for each workspace. Agents retrieve relevant records through MCP.<br><sub>Python · FastMCP · SQLite · <a href="https://github.com/TED-H-com/mcp-memory-server">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/openclaw-hermes-watcher/?lang=en">openclaw-hermes-watcher</a></strong><br><sub>STABLE</sub></td>
    <td>Hermes proposes changes to an OpenClaw installation. A script monitors the configuration, and high-risk changes require the operator’s approval.<br><sub>Bash · systemd · YAML · <a href="https://github.com/TED-H-com/openclaw-hermes-watcher">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/bat-cowork/?lang=en">bat-cowork</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>This prototype assigns one person to direct a shared task. A browser interface can read the local service. The desktop client remains unfinished.<br><sub>TypeScript · Node.js · Tauri · <a href="https://github.com/TED-H-com/bat-cowork">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/clawd-lobster/?lang=en">Clawd-Lobster</a></strong><br><sub>PAUSED</sub></td>
    <td>An experimental Claude Code toolkit combines four review roles, memory for each workspace, and scheduled Git synchronization between computers.<br><sub>Python · MCP · SQLite · Claude Code · <a href="https://github.com/TED-H-com/clawd-lobster">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/agy-openai-shim/?lang=en">agy-openai-shim</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>A local adapter lets software that uses the OpenAI chat format send a request to the Antigravity command line.<br><sub>Python · Antigravity CLI · systemd · <a href="https://github.com/TED-H-com/agy-openai-shim">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Community software, documents, and learning</strong> (6)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/freedom-platform/?lang=en">Freedom Platform · FreeTWAI</a></strong><br><sub>ACTIVE</sub></td>
    <td>I contribute to FreeTWAI’s shared platform. I labeled preview features for agent permissions and helped publish version 0.14.1.<br><sub>TypeScript · PostgreSQL · <a href="https://github.com/FreeTWAI/freedom-platform">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/pdf-helper/?lang=en">PDF Helper</a></strong><br><sub>ACTIVE</sub></td>
    <td>Reorder pages and prepare booklets in the browser. A local installation adds 40 document tools, including text recognition and Office conversion.<br><sub>JavaScript · Python · Tesseract · <a href="https://github.com/teddashh/pdf-helper">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/slides-helper/?lang=en">Slides Helper</a></strong><br><sub>ACTIVE</sub></td>
    <td>Prepare an outline from source files, review each slide for missing material and layout problems, then rehearse with the same deck.<br><sub>Node.js · JavaScript · SQLite · <a href="https://github.com/teddashh/slides-helper">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/freeworkshop-issue-assets/?lang=en">freeworkshop-issue-assets</a></strong><br><sub>UTILITY</sub></td>
    <td>The FreeTWAI Discord bot stores screenshots for confirmed GitHub issues here so readers can still see them after attachment links expire.<br><sub>GitHub · Discord bot · <a href="https://github.com/teddashh/freeworkshop-issue-assets">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/zhan-dou-tuo-luo/?lang=en">AI Beyblade X Notes</a></strong><br><sub>NOTES</sub></td>
    <td>Traditional Chinese notes use the scoring rules of Beyblade X to explain how to assign three different roles in a match.<br><sub>Markdown · 繁體中文 · <a href="https://github.com/TED-H-com/zhan-dou-tuo-luo">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/reset-therapy/?lang=en">Reset Therapy</a></strong><br><sub>TOY</sub></td>
    <td>A browser parody simulates four AI usage counters. Resetting them releases a golden dragon and leaves real account quotas untouched.<br><sub>HTML · JavaScript · <a href="https://github.com/TED-H-com/reset-therapy">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<p align="right"><a href="https://teddashh.github.io/?lang=en"><strong>All 29 project pages →</strong></a></p>
<!-- projects:end -->

## GitHub activity over the past year

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-narrow-dark.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-medium-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-medium-light.svg">
    <img src="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/en/card-medium-light.svg" width="100%" alt="My GitHub activity over the past 12 months: totals, contributions by week, commits by hour in UTC, and top languages.">
  </picture>
</p>

<p align="center"><sub>Public data only, updated daily by <a href="https://github.com/TED-H-com/github-profile-summary-cards">my fork of github-profile-summary-cards</a>.</sub></p>
