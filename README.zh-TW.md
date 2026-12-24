[English](./README.md) · **繁體中文**

<img src="./assets/profile-cover.svg" width="100%" alt="">

# Ted Huang

**企業資訊、製造系統、資安治理與 AI 應用**

在工廠，生產主管每天都要知道哪一台機器停了、停了多久、產量受了多少影響。我和團隊把 100 多台包裝機與充填機的生產資料接進 SQL Server，每天自動產出設備綜合效率（OEE）報表，取代人工報工。

現在我負責跨廠資安，也開發 AI 軟體。我在意的是使用者能不能自己核對結果。服務商收到了哪些文字？一段回答引用了哪份紀錄？一台電腦回報的設定和管理員指派的版本是否一致？

[個人網站](https://www.ted-h.com/zh_TW) · [專案作品集](https://teddashh.github.io/?lang=zh-TW) · [LinkedIn](https://www.linkedin.com/in/teddashh/) · [聯絡我](mailto:ted@ted-h.com)

## 代表作品

| 專案 | 實際用途 |
| --- | --- |
| [Training System](https://teddashh.github.io/cases/Training-System/?lang=zh-TW) | 學員先練習交班，再換一張工單應試。主管可分別查看出席、完課與成績。[試做交班案例](https://teddashh.github.io/Training-System/demo/?lang=zh&course=handover) |
| [Control AI Chat](https://teddashh.github.io/cases/Control-AI-Chat/?lang=zh-TW) | 依群組分配可用模型與預算，檢查提問和回覆，留下政策與費用紀錄。 |
| [AI-Sister](https://teddashh.github.io/cases/AI-Sister/?lang=zh-TW) | 在本機搜尋畫面文字，從回答逐句回查出處。獲得同意後，指定的助理可接收符合的文字與來源。 |
| [Relay Desk](https://teddashh.github.io/cases/helpdesk-system/?lang=zh-TW) | 把工單和設備連在一起。服務台人員能從一台筆電的履歷找到過去的報修對話。 |
| [AI-Intune](https://teddashh.github.io/cases/AI-Intune/?lang=zh-TW) | 比對設定版本，並由另一台主機驗證部署結果，供管理員決定是否擴大部署。 |
| [自由工坊](https://teddashh.github.io/cases/freedom-platform/?lang=zh-TW) | 我參與 FreeTWAI 社群平臺開發，標示代理連線的預覽範圍，讓會員看得出哪些操作仍需授權。 |

我也開發了 [Ai-Sister Web](https://ai-sister.com/)，讓多個模型針對同一個問題各自作答、相互審查。上表的 AI-Sister 是另一個專案，專門協助使用者找回桌面上的紀錄。

## 工作經歷與研究方向

- **企業資安**　擔任資安副理，負責跨廠事件研判、身分與應用程式權限審查、端點管理。把審查時需要回答的問題寫進軟體，讓操作人員可以核對權限、版本和執行紀錄。
- **製造系統**　在 Diamond Wipes International 歷任資訊經理及組織發展與資訊技術總監。我負責 Dynamics NAV 重新導入的技術架構，整合跨廠物料清單、製程路線、物料需求規劃與批號追溯，並用無線條碼記錄收貨、揀料與移倉。
- **商業智慧**　主導 Domo 導入，團隊以 SQL 和 ETL 串接 ERP、Salesforce 與內部資料庫，為財務、營運、業務、人資、行銷和生產六個部門建置合計 100 多份儀表板與指標卡，供主管檢視停機、良率、準時交貨與毛利。
- **資訊檢索與人機協作**　就讀國立中央大學資訊工程學系，後於佛羅里達理工學院取得電腦資訊系統碩士學位。我的畢業專題實作了可查詢 YouTube、ESPN 與 Google 的瀏覽器工具列，也提出讓人員接手未解問題的設計。現在我研究如何讓讀者沿著 AI 的引用回查原始資料。

## 公開專案與協作

[專案清單](./projects/README.md) · [如何閱讀案例與圖解](https://github.com/TED-H-com/teddashh/blob/main/docs/portfolio.md)

<!-- projects:start -->
<!-- Generated from hub.json in TED-H-com/ted-h-com.github.io by kit/render_profile.py. -->

這裡收錄 29 個專案。展開下方四個分類，可查看專案用途、進度與原始碼。

<details>
<summary><strong>企業系統與資訊安全</strong> (5)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Training-System/?lang=zh-TW">Training System</a></strong><br><sub>持續開發</sub></td>
    <td>工單寫了 120 件，推車上只有 108 件。學員先練習怎麼交班，再用另一張工單測驗，判斷哪些貨可以放行。<br><sub>Python · Django · TypeScript · SCORM 2004 · <a href="https://github.com/teddashh/Training-System">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/helpdesk-system/?lang=zh-TW">Relay Desk</a></strong><br><sub>持續開發</sub></td>
    <td>服務台人員可以從已配發的筆電建立工單、回覆使用者，日後再從設備履歷查到對話。也可匯入 Snipe-IT 的資產資料。<br><sub>TypeScript · PostgreSQL · Redis · Docker · <a href="https://github.com/teddashh/helpdesk-system">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/ai-security-scanner/?lang=zh-TW">ai-security-scanner</a></strong><br><sub>持續開發</sub></td>
    <td>審查人員可以追溯每項發現的來源，並分辨哪些檢查已完成、失敗或略過。桌面程式可匯出英文與繁體中文報告。<br><sub>Rust · Tauri · React · <a href="https://github.com/TED-H-com/ai-security-scanner">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Freedom-VPN/?lang=zh-TW">Freedom VPN</a></strong><br><sub>持續開發</sub></td>
    <td>自架 NetBird 網路的組織可以管理會員與裝置，並彙整不同出口節點的用量。主機和網路環境由營運者提供。<br><sub>Go · TypeScript · NetBird · <a href="https://github.com/TED-H-com/Freedom-VPN">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/idn-homograph-example/?lang=zh-TW">IDN Homograph Demo</a></strong><br><sub>穩定</sub></td>
    <td>中英雙語資安教材。讀者先比較兩個外觀近似的網址，再了解不同的 Unicode 字元為什麼看起來一樣。<br><sub>HTML · CSS · JavaScript · <a href="https://github.com/TED-H-com/idn-homograph-example">原始碼 ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>AI 治理與模型評估</strong> (9)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Control-AI-Chat/?lang=zh-TW">Control AI Chat</a></strong><br><sub>持續開發</sub></td>
    <td>管理員依群組開放模型並設定預算。系統按政策檢查提問與回答，記錄每次處理結果，供稽核人員查閱。<br><sub>TypeScript · Hono · React · SQLite · Docker · <a href="https://github.com/TED-H-com/Control-AI-Chat">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/AI-Sister/?lang=zh-TW">AI-Sister</a></strong><br><sub>早期階段</sub></td>
    <td>用本機辨識的文字找回先前的畫面。這個測試版在取得同意後，才會把相關文字交給你選的 AI 工具，讓回答附上出處。<br><sub>Tauri 2 · Rust · SQLite · Local OCR · <a href="https://github.com/TED-H-com/AI-Sister">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-chat-desktop/?lang=zh-TW">Multi-AI Chat Desktop</a></strong><br><sub>穩定</sub></td>
    <td>讓四個 AI 服務分工起草、互評，再從桌面版儲存的快照與重播紀錄，查看定稿前每一輪討論。<br><sub>Tauri 2 · React · TypeScript · Rust · <a href="https://github.com/TED-H-com/multi-ai-chat-desktop">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-chat/?lang=zh-TW">Multi-AI Chat</a></strong><br><sub>持續開發</sub></td>
    <td>透過 Chrome 側邊面板協調四個已登入的 AI 分頁。擴充功能會儲存進度，重新啟動後可以接續討論。<br><sub>Chrome MV3 · React · TypeScript · <a href="https://github.com/TED-H-com/multi-ai-chat">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/multi-ai-terminal/?lang=zh-TW">Multi-AI Terminal</a></strong><br><sub>暫停開發</sub></td>
    <td>在本機分階段指派程式開發工作。報告分開標示模型產出的程式、審查決定與已通過驗證的工作。<br><sub>TypeScript · React · Node.js · Tauri 2 · <a href="https://github.com/TED-H-com/multi-ai-terminal">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/ai-brainstorming/?lang=zh-TW">AI Brainstorming</a></strong><br><sub>暫停開發</sub></td>
    <td>提交構想後，可選擇 5、12 或 16 輪審查。保留連結就能回來查看討論，並下載 Markdown 紀錄。<br><sub>Hono · React · SQLite · OpenRouter · <a href="https://github.com/TED-H-com/ai-brainstorming">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/claude-idea-review-skill/?lang=zh-TW">Claude Idea Review Skill</a></strong><br><sub>穩定</sub></td>
    <td>Claude 從四個角度檢視構想，再把建議與停止條件整理成可列印的報告。<br><sub>Claude Code skill · Python · <a href="https://github.com/TED-H-com/claude-idea-review-skill">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/metamuse-cli/?lang=zh-TW">MetaMuse CLI</a></strong><br><sub>早期階段</sub></td>
    <td>在本機搜尋匯入的留言與逐字稿，把草稿和引用來源一起保存，方便逐段查證。<br><sub>Python · CLI · MCP · SQLite · <a href="https://github.com/TED-H-com/metamuse-cli">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/Web_Comfyui/?lang=zh-TW">Web ComfyUI</a></strong><br><sub>持續開發</sub></td>
    <td>從同一個網頁管理角色、素材與生成工作。公開示範可試用操作介面，實際生成需要另外安裝 ComfyUI。<br><sub>Python · ComfyUI · JavaScript · <a href="https://github.com/TED-H-com/Web_Comfyui">原始碼 ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>AI 代理與自動化</strong> (9)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/AI-Intune/?lang=zh-TW">AI-Intune</a></strong><br><sub>持續開發</sub></td>
    <td>由另一台主機驗證部署是否符合指定狀態。管理員可比對驗證結果與 Linux、macOS、Windows 電腦的安裝紀錄。<br><sub>Go · Linux · macOS · Windows · <a href="https://github.com/TED-H-com/AI-Intune">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/bat-agent-connector/?lang=zh-TW">Better Agent Dashboard</a></strong><br><sub>持續開發</sub></td>
    <td>團隊能從網頁或桌面版查閱原始問題、討論修改建議，並核對交付紀錄。<br><sub>Python · Web · Tauri · MCP · <a href="https://github.com/TED-H-com/bat-agent-connector">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/agentic-smart-home/?lang=zh-TW">Agentic Smart Home</a></strong><br><sub>持續開發</sub></td>
    <td>本機整合會列出 Home Assistant 探索到的裝置。管理員確認後，才透過支援的原生設定流程加入裝置。<br><sub>Python · Home Assistant OS · <a href="https://github.com/TED-H-com/agentic-smart-home">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/TokenMonster/?lang=zh-TW">TokenMonster</a></strong><br><sub>暫停開發</sub></td>
    <td>在本機儀表板比較四種程式開發工具的 token 用量。使用紀錄達到里程碑時，可逐步解鎖 11 個陪伴角色。<br><sub>TypeScript · Electron · Node.js · SQLite · <a href="https://github.com/TED-H-com/TokenMonster">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/mcp-memory-server/?lang=zh-TW">MCP Memory Server</a></strong><br><sub>暫停開發</sub></td>
    <td>每個工作區使用獨立的 SQLite 資料庫，保存決策、已解決的問題與待辦議題。AI 代理透過 MCP 查詢相關紀錄。<br><sub>Python · FastMCP · SQLite · <a href="https://github.com/TED-H-com/mcp-memory-server">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/openclaw-hermes-watcher/?lang=zh-TW">openclaw-hermes-watcher</a></strong><br><sub>穩定</sub></td>
    <td>Hermes 提出 OpenClaw 調整建議，監控程式定期核對設定。高風險變更須經管理員核准。<br><sub>Bash · systemd · YAML · <a href="https://github.com/TED-H-com/openclaw-hermes-watcher">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/bat-cowork/?lang=zh-TW">bat-cowork</a></strong><br><sub>早期階段</sub></td>
    <td>這個原型讓一人主導一項協作任務。瀏覽器可以讀取本機服務，桌面版仍在開發中。<br><sub>TypeScript · Node.js · Tauri · <a href="https://github.com/TED-H-com/bat-cowork">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/clawd-lobster/?lang=zh-TW">Clawd-Lobster</a></strong><br><sub>暫停開發</sub></td>
    <td>實驗性的 Claude Code 工具組，整合四種審查角色、各工作區的記憶，以及電腦之間的 Git 定時同步。<br><sub>Python · MCP · SQLite · Claude Code · <a href="https://github.com/TED-H-com/clawd-lobster">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/agy-openai-shim/?lang=zh-TW">agy-openai-shim</a></strong><br><sub>早期階段</sub></td>
    <td>本機轉接程式讓採用 OpenAI 聊天格式的工具，透過 Antigravity 命令列送出請求。<br><sub>Python · Antigravity CLI · systemd · <a href="https://github.com/TED-H-com/agy-openai-shim">原始碼 ↗</a></sub></td>
  </tr>
</table>

</details>

<details>
<summary><strong>社群軟體、文件工具與學習筆記</strong> (6)</summary>

<table width="100%">
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/freedom-platform/?lang=zh-TW">Freedom Platform · FreeTWAI</a></strong><br><sub>持續開發</sub></td>
    <td>我參與自由工坊的共同開發，標明哪些代理權限仍在預覽階段，也協助發布 0.14.1 版。<br><sub>TypeScript · PostgreSQL · <a href="https://github.com/FreeTWAI/freedom-platform">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/pdf-helper/?lang=zh-TW">PDF Helper</a></strong><br><sub>持續開發</sub></td>
    <td>在瀏覽器重新排列頁面、製作小冊子。本機安裝版提供 40 種文件工具，包含文字辨識與 Office 格式轉換。<br><sub>JavaScript · Python · Tesseract · <a href="https://github.com/teddashh/pdf-helper">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/slides-helper/?lang=zh-TW">Slides Helper</a></strong><br><sub>持續開發</sub></td>
    <td>從素材整理大綱，逐頁核對必要內容與版面，再用同一份簡報演練。<br><sub>Node.js · JavaScript · SQLite · <a href="https://github.com/teddashh/slides-helper">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/freeworkshop-issue-assets/?lang=zh-TW">freeworkshop-issue-assets</a></strong><br><sub>工具倉庫</sub></td>
    <td>自由工坊的 Discord 機器人把已確認要提交的 GitHub 議題截圖存放在這裡。原附件連結過期後，讀者仍能看到圖片。<br><sub>GitHub · Discord bot · <a href="https://github.com/teddashh/freeworkshop-issue-assets">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/zhan-dou-tuo-luo/?lang=zh-TW">AI 教你打陀螺</a></strong><br><sub>筆記</sub></td>
    <td>從戰鬥陀螺 Beyblade X 的計分規則出發，分析三顆陀螺在一場比賽裡各自適合的角色。<br><sub>Markdown · 繁體中文 · <a href="https://github.com/TED-H-com/zhan-dou-tuo-luo">原始碼 ↗</a></sub></td>
  </tr>
  <tr>
    <td valign="top"><strong><a href="https://teddashh.github.io/cases/reset-therapy/?lang=zh-TW">重置 Therapy</a></strong><br><sub>小玩具</sub></td>
    <td>瀏覽器小遊戲模擬四組 AI 用量。按下重置會放出金龍，實際帳戶的額度不會改變。<br><sub>HTML · JavaScript · <a href="https://github.com/TED-H-com/reset-therapy">原始碼 ↗</a></sub></td>
  </tr>
</table>

</details>

<p align="right"><a href="https://teddashh.github.io/?lang=zh-TW"><strong>全部 29 個專案介紹頁 →</strong></a></p>
<!-- projects:end -->

## 過去一年的 GitHub 活動

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-narrow-dark.svg">
    <source media="(prefers-color-scheme: light) and (max-width: 1100px)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-narrow-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-medium-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-medium-light.svg">
    <img src="https://ted-h-com.github.io/github-profile-summary-cards/teddashh/zh-TW/card-medium-light.svg" width="100%" alt="我過去 12 個月的 GitHub 動態：總數、每週貢獻、Commit 時段（UTC）和主要語言。">
  </picture>
</p>

<p align="center"><sub>只用公開資料，每天自動更新，圖是我 fork 的 <a href="https://github.com/TED-H-com/github-profile-summary-cards">github-profile-summary-cards</a> 畫的。</sub></p>
