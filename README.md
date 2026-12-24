<a id="english"></a>

<p align="right">
  <strong>English</strong> · <a href="./README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/profile-hero-mobile-dark.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/profile-hero-mobile-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg">
    <img src="./assets/profile-hero-light.svg" width="100%" alt="Ted Huang · Enterprise systems and applied AI">
  </picture>
</p>

# Ted Huang

I work in cybersecurity across manufacturing sites and build AI software independently. **When an agent says a software update worked, what would convince you?** I want to compare the change we authorized with what another machine can verify.

I started in 2003, taking product photos and setting up payments for an online music store. Since then I’ve worked on the systems behind an order, from a salesperson’s forecast to the manufacturing plan, shipment and financial records.

[Career and selected work](https://teddashh.github.io/experience/?lang=en) · [Website](https://www.ted-h.com/) · [LinkedIn](https://www.linkedin.com/in/teddashh/) · [Email](mailto:ted@ted-h.com)

## Manufacturing systems and IT leadership

I joined Diamond Wipes International in 2010 as its first dedicated IT employee, supporting two plants and about 100 office users. I went on to supervise four staff serving three plants and 150 users. As IT manager I led the technical design of our ERP. As Director - IT & Organization Development, I advised the owners on technology investments, established measures for board reviews and oversaw marketing and three brand websites.

**Could both plants fill the same order?** When we reimplemented [Microsoft Dynamics NAV](https://teddashh.github.io/experience/?lang=en#nav), I worked with our project manager, an industrial engineer, to map how each plant made the product. We set up plant-specific bills of materials and routings, supported lot holds and recall tracing, and preserved ledger entries dating back to 2007. I also sponsored the [Salesforce program](https://teddashh.github.io/experience/?lang=en#salesforce) that connected sales, service, marketing, production and quality control.

**What should the board see?** I helped build [EUMS](https://teddashh.github.io/experience/?lang=en#eums), which captured readings from over 100 machines in SQL Server and automated daily equipment effectiveness reports. In a separate [Domo rollout](https://teddashh.github.io/experience/?lang=en#domo), I led six departments in choosing fewer than 100 measures from more than 500 proposals. We used them in over 100 dashboards and KPI cards so executives could compare yield, delivery and margins. The reports also supported corporate due diligence.

[New plant](https://teddashh.github.io/experience/?lang=en#plant) · [Warehouse barcodes](https://teddashh.github.io/experience/?lang=en#warehouse) · [Email migration](https://teddashh.github.io/experience/?lang=en#collaboration)

## From consulting to cross-site cybersecurity

I co-founded [OHANATMR](https://teddashh.github.io/experience/?lang=en#ohana) and advised small and midsize businesses on ERP, CRM and secure cloud migrations. I returned to manufacturing in 2021. I wrote a security gap assessment, helped introduce a [SIEM platform](https://teddashh.github.io/experience/?lang=en#enterprise-it) and checked that expected logs arrived. After we introduced Microsoft Intune, I compared enrollment records with the users we intended to cover.

As Assistant Manager, Cybersecurity, I review incidents and application permissions in Microsoft Entra ID. I also [compare Microsoft 365 collaboration options](https://teddashh.github.io/experience/?lang=en#cross-plant) for sites with separate administrators. The person approving access needs to know what an application can actually read or change. That question shapes the tools I build outside work.

## Three projects you can inspect

- **[Control AI Chat](https://teddashh.github.io/cases/Control-AI-Chat/?lang=en)** · What happens to the bill if someone closes the browser halfway through an answer? My TypeScript service checks the prompt and reserves funds before contacting the provider. It records the final charge even if the browser disconnects.
- **[AI-Intune](https://teddashh.github.io/cases/AI-Intune/?lang=en)** · An installer can finish while a machine still uses the old settings. I built a Go service that compares assigned and reported configurations. For software deployments, a second host independently checks the result before a wider rollout.
- **[Training System](https://teddashh.github.io/cases/Training-System/?lang=en)** · A work order calls for 120 units. The cart holds 108. [Try the shift handoff](https://teddashh.github.io/Training-System/demo/?lang=en&course=handover), then apply the same rule to a different order. I record SCORM 2004 course completion and exam performance separately.

## Retrieval and human judgment

For my M.S. in Computer Information Systems at Florida Institute of Technology, I built a browser toolbar that searched YouTube, ESPN, and Google. I proposed handing unanswered questions to a person. Today I’m interested in the evidence that person needs. In the [AI-Sister desktop preview](https://teddashh.github.io/cases/AI-Sister/?lang=en), readers can inspect the source behind a sentence. [Ai-Sister Web](https://ai-sister.com/) lets them compare answers and critiques from multiple models.

I also contribute to [FreeTWAI’s Freedom Platform](https://teddashh.github.io/cases/freedom-platform/?lang=en). I review changes and help publish releases. One of my contributions shows members which actions still need authorization when they preview an agent connection.

## Public projects and collaborations

[Project index](./projects/README.md) · [How to read the case studies](https://github.com/TED-H-com/teddashh/blob/main/docs/portfolio.md)

<!-- projects:start -->
<!-- Generated from hub.json in TED-H-com/ted-h-com.github.io by kit/render_profile.py. -->

29 projects in four groups. Expand a group to see current scope, status, and source code.

<details>
<summary><strong>Manufacturing and IT operations</strong> (5)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Training-System/?lang=en">Training System</a></strong><br><sub>ACTIVE</sub></td>
    <td>A shift supervisor needs to know who can apply the procedure on a new order. I designed the system to track attendance, course completion, and exam results separately.<br><sub><a href="https://github.com/teddashh/Training-System">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/helpdesk-system/?lang=en">Relay Desk</a></strong><br><sub>ACTIVE</sub></td>
    <td>I linked service tickets to equipment records. Support staff can check who has a laptop, review past repairs, and reply to the current user from one screen.<br><sub><a href="https://github.com/teddashh/helpdesk-system">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/ai-security-scanner/?lang=en">ai-security-scanner</a></strong><br><sub>ACTIVE</sub></td>
    <td>Which checks actually ran? I combined reports from existing tools and linked each finding to its source so reviewers can see gaps in coverage.<br><sub><a href="https://github.com/TED-H-com/ai-security-scanner">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Freedom-VPN/?lang=en">Freedom VPN</a></strong><br><sub>ACTIVE</sub></td>
    <td>NetBird handles connections. I added membership management and usage accounting so administrators can reconcile traffic across devices and network exits.<br><sub><a href="https://github.com/TED-H-com/Freedom-VPN">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/idn-homograph-example/?lang=en">IDN Homograph Demo</a></strong><br><sub>NOTES</sub></td>
    <td>I designed a bilingual exercise in which staff compare two similar web addresses and identify the character that changes the domain name.<br><sub><a href="https://github.com/TED-H-com/idn-homograph-example">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>AI applications</strong> (9)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Control-AI-Chat/?lang=en">Control AI Chat</a></strong><br><sub>ACTIVE</sub></td>
    <td>I designed a self-hosted AI chat service with group permissions and spending limits. Each request leaves a record of the policy checks and actual cost.<br><sub><a href="https://github.com/TED-H-com/Control-AI-Chat">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/AI-Sister/?lang=en">AI-Sister</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>When a desktop assistant cites a past decision, how can you check it? I designed a local search that links each cited sentence back to the corresponding screen record.<br><sub><a href="https://github.com/TED-H-com/AI-Sister">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-chat-desktop/?lang=en">Multi-AI Chat Desktop</a></strong><br><sub>STABLE</sub></td>
    <td>An objection can disappear from a final draft. I added snapshots and replay so reviewers can follow how the AI services challenged and revised each answer.<br><sub><a href="https://github.com/TED-H-com/multi-ai-chat-desktop">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-chat/?lang=en">Multi-AI Chat</a></strong><br><sub>ACTIVE</sub></td>
    <td>My Chrome extension coordinates several AI conversations in one side panel. It saves progress between turns so a background restart need not interrupt a review.<br><sub><a href="https://github.com/TED-H-com/multi-ai-chat">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-terminal/?lang=en">Multi-AI Terminal</a></strong><br><sub>PAUSED</sub></td>
    <td>I separated code generation, review, and verification in a local workspace. A reviewer can inspect the patch and test record behind each decision.<br><sub><a href="https://github.com/TED-H-com/multi-ai-terminal">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/ai-brainstorming/?lang=en">AI Brainstorming</a></strong><br><sub>PAUSED</sub></td>
    <td>Authors can leave a proposal with a panel of AI models and return to a written critique. I designed the session records so the discussion remains available for review.<br><sub><a href="https://github.com/TED-H-com/ai-brainstorming">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/claude-idea-review-skill/?lang=en">Claude Idea Review Skill</a></strong><br><sub>UTILITY</sub></td>
    <td>I wrote a Claude Code skill that reviews a proposal from four perspectives. Its report states what to test next and when to stop investing in the idea.<br><sub><a href="https://github.com/TED-H-com/claude-idea-review-skill">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/metamuse-cli/?lang=en">MetaMuse CLI</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>An editor checking a quote needs the surrounding conversation. I linked drafts to imported comments and transcripts in a searchable local archive.<br><sub><a href="https://github.com/TED-H-com/metamuse-cli">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Web_Comfyui/?lang=en">Web ComfyUI</a></strong><br><sub>ACTIVE</sub></td>
    <td>Before submitting a job, creators can see which models and processing steps it needs. I brought those requirements, media, and job history into one ComfyUI console.<br><sub><a href="https://github.com/TED-H-com/Web_Comfyui">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Agent operations</strong> (9)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/AI-Intune/?lang=en">AI-Intune</a></strong><br><sub>ACTIVE</sub></td>
    <td>I designed a management service for computers running AI coding agents. It compares assigned settings with device reports and calls for a separate check before a wider rollout.<br><sub><a href="https://github.com/TED-H-com/AI-Intune">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/bat-agent-connector/?lang=en">Better Agent Dashboard</a></strong><br><sub>ACTIVE</sub></td>
    <td>A project lead can trace a proposed change from discussion to approval and delivery. I connected those records in a shared dashboard for Better Agent Terminal.<br><sub><a href="https://github.com/TED-H-com/bat-agent-connector">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/agentic-smart-home/?lang=en">Agentic Smart Home</a></strong><br><sub>ACTIVE</sub></td>
    <td>I developed a local Home Assistant integration that lists newly discovered devices and leaves the decision to add them with the administrator.<br><sub><a href="https://github.com/TED-H-com/agentic-smart-home">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/TokenMonster/?lang=en">TokenMonster</a></strong><br><sub>PAUSED</sub></td>
    <td>Four coding tools store usage in different formats. I normalized their local records so users can compare token consumption by date, provider, and model.<br><sub><a href="https://github.com/TED-H-com/TokenMonster">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/mcp-memory-server/?lang=en">MCP Memory Server</a></strong><br><sub>PAUSED</sub></td>
    <td>A project decision carries different weight from an open question. I designed a workspace database that keeps them distinct when an AI assistant retrieves earlier records.<br><sub><a href="https://github.com/TED-H-com/mcp-memory-server">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/openclaw-hermes-watcher/?lang=en">openclaw-hermes-watcher</a></strong><br><sub>STABLE</sub></td>
    <td>I added monitoring and approval rules to an existing OpenClaw installation. Hermes proposes updates, and the operator reviews high-risk changes.<br><sub><a href="https://github.com/TED-H-com/openclaw-hermes-watcher">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/bat-cowork/?lang=en">bat-cowork</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>I prototyped a collaboration model where one person directs a coding agent while others comment or propose changes. The desktop client is still in development.<br><sub><a href="https://github.com/TED-H-com/bat-cowork">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/clawd-lobster/?lang=en">Clawd-Lobster</a></strong><br><sub>PAUSED</sub></td>
    <td>I tested how a team could keep design reviews, project memory, and code in sync when switching computers. The experiment used Claude Code and Git.<br><sub><a href="https://github.com/TED-H-com/clawd-lobster">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/agy-openai-shim/?lang=en">agy-openai-shim</a></strong><br><sub>EARLY STAGE</sub></td>
    <td>This local adapter translates chat requests for the Antigravity command line. I added a Python interface to an existing open-source client.<br><sub><a href="https://github.com/TED-H-com/agy-openai-shim">Source ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>Community and experiments</strong> (6)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/freedom-platform/?lang=en">Freedom Platform · FreeTWAI</a></strong><br><sub>ACTIVE</sub></td>
    <td>I help maintain FreeTWAI’s community platform. I clarified which agent permissions were still in preview, fixed links to unlisted guilds, and helped publish a release.<br><sub><a href="https://github.com/FreeTWAI/freedom-platform">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/pdf-helper/?lang=en">PDF Helper</a></strong><br><sub>ACTIVE</sub></td>
    <td>Staff can compare a PDF page before and after each processing step. I designed batch recovery to retry unfinished files while preserving completed work.<br><sub><a href="https://github.com/teddashh/pdf-helper">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/slides-helper/?lang=en">Slides Helper</a></strong><br><sub>ACTIVE</sub></td>
    <td>My presentation editor shows the original slide alongside an AI revision. Authors decide which changes to accept and can restore an earlier version.<br><sub><a href="https://github.com/teddashh/slides-helper">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/freeworkshop-issue-assets/?lang=en">freeworkshop-issue-assets</a></strong><br><sub>UTILITY</sub></td>
    <td>Discord attachment links can expire while a report is still open. I maintain a public archive for screenshots attached to FreeTWAI issues on GitHub.<br><sub><a href="https://github.com/teddashh/freeworkshop-issue-assets">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/zhan-dou-tuo-luo/?lang=en">AI Beyblade X Notes</a></strong><br><sub>NOTES</sub></td>
    <td>I edited AI-Sister discussions into Traditional Chinese practice notes on choosing a three-top lineup under the Beyblade X scoring rules.<br><sub><a href="https://github.com/TED-H-com/zhan-dou-tuo-luo">Source ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/reset-therapy/?lang=en">Reset Therapy</a></strong><br><sub>TOY</sub></td>
    <td>I made a browser game that parodies AI usage limits. Players reset imaginary counters to release a golden dragon.<br><sub><a href="https://github.com/TED-H-com/reset-therapy">Source ↗</a></sub></td>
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

<p align="center"><sub>Public activity compiled with <a href="https://github.com/TED-H-com/github-profile-summary-cards">my fork of github-profile-summary-cards</a>.</sub></p>
