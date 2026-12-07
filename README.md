<!-- Profile README · last reviewed 2026-12-08 · assets live in ./assets -->
<h1 align="center">Palash More</h1>

<p align="center">
  <img width="300" alt="Palash More" src="assets/palash_more.png" />
</p>

<p align="center">
  <b>Software Developer · .NET Core &amp; SQL Server · Event-driven systems for Tier-1 automotive OEMs</b><br />
  <sub>Nagpur, India · 5+ years at Excellon Software (July 2021 — Present)</sub>
</p>

<p align="center">
  <sub>🛠️ <b>Now (Dec 2026):</b> hardening CentralAuth for multi-tenant SSO · profiling SQL Server hot paths in the DMS · writing up the <a href="writing/sql-execution-plans-halved-page-loads.md">page-load case study</a></sub>
</p>

<p align="center">
  <a href="https://palash-portfolio-delta.vercel.app"><img src="https://img.shields.io/badge/Portfolio-palash--portfolio-512BD4?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=vercel" alt="Portfolio website"></a>
  <a href="https://linkedin.com/in/palash-more"><img src="https://img.shields.io/badge/LinkedIn-palash--more-0A66C2?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=linkedin" alt="LinkedIn profile"></a>
  <a href="mailto:palash123more@gmail.com"><img src="https://img.shields.io/badge/Email-palash123more@gmail.com-EA4335?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=gmail" alt="Email"></a>
</p>

<p align="center">
  <a href="#-about">About</a> ·
  <a href="#-recognition">Recognition</a> ·
  <a href="#-selected-work">Selected work</a> ·
  <a href="#-toolkit">Toolkit</a> ·
  <a href="#-activity">Activity</a> ·
  <a href="#-connect">Connect</a>
</p>

---

<img src="assets/title-about.svg" width="100%" alt="01 About — Hello, I'm Palash.">

<a id="-about"></a>
<img src="assets/about-intro.svg" width="100%" alt="Profile Highlights: Palash More, Software Developer with 5+ Years of Experience at Excellon Software">

<br />

I build and tune the backends behind **Dealer Management Systems (DMS)** and **EV telematics** platforms used by
**Ford, Bajaj, TVS, Altigreen, Lectrix, Matter, CLPL and Moto Drive**. Day to day that means **.NET Core / C#, ASP.NET MVC &amp; Web API,
Entity Framework Core, gRPC and SQL Server**, with **Kafka** carrying events between services and the
**WhatsApp Business API** closing the loop with customers.

| | |
|:---|:---|
| 💼 **Role** | Software Developer at [Excellon Software Pvt. Ltd.](https://www.excellonsoft.com/), Nagpur — July 2021 → Present |
| 🚗 **Domain** | Automotive DMS (sales, service, inventory, CRM) and EV telematics across 5+ concurrent product lines |
| 🎯 **Specialties** | High-concurrency microservices · SQL Server performance tuning · Kafka event streaming · gRPC · WhatsApp automation |
| 🎓 **Education** | BE, Computer Engineering — Bapurao Deshmukh College of Engineering, Sewagram (2017–2021, CGPA 8.13/10) |
| 📜 **Certifications** | JavaScript Ultimate (Udemy, 2025) · Google Cloud Computing (IIT Bombay, 2020) · Python (Udemy, 2019) |
| 🏆 **Honors** | Multitasker Award · Extra Mile Award — Excellon Software |

<details>
<summary><b>🧭 How I work</b></summary>
<br />

- **Measure before refactoring.** Execution plans, wait stats and real traffic shapes decide what gets optimized, not intuition.
- **Decouple with events, not calls.** Transactional writes publish to Kafka; downstream services (notifications, telemetry, sync) consume independently.
- **Ship small, ship verified.** Unit tests, automated checks and peer review on every module, which is how the 99% bug-free delivery rate holds across releases.
- **Own the whole slice.** Schema, stored procedure, API, UI and deployment for a feature, so nothing falls between teams.

</details>

---

<img src="assets/title-recognition.svg" width="100%" alt="02 Recognition — Proof, on the record.">

<a id="-recognition"></a>
<img src="assets/impact-motif.svg" width="100%" alt="Verified Impact & Metrics: Multitasker Award, Tier-1 OEM Scope, 5+ Years, 50% Speedup, 99% Bug-Free, 90% Automation, 8.13 CGPA">

<br />

| Milestone | What it took |
|:---|:---|
| 🏆 **Multitasker &amp; Extra Mile Award** | Delivered across 5+ concurrent product tracks ahead of deadline without dropping quality. |
| ⚡ **50% faster page loads** | Profiled SQL Server execution plans, rewrote hot stored procedures and reworked backend caching. [Read the write-up →](writing/sql-execution-plans-halved-page-loads.md) |
| 🛡️ **99% bug-free module delivery** | Unit tests, automated verification and architectural peer review on every release. |
| ⚙️ **90% of manual operations automated** | Transactional DB → Kafka event pipelines → WhatsApp Business API customer notifications, end to end. |
| 🚗 **Tier-1 OEM production scope** | CDMS, sales pipelines and EV telemetry platforms live for Ford, Bajaj, TVS, Altigreen, Lectrix, Matter, CLPL and Moto Drive. |

---

<img src="assets/title-work.svg" width="100%" alt="03 Selected work — Products, not assignments.">

<a id="-selected-work"></a>
<a href="https://github.com/palashmore/DWPTS">
  <img src="assets/project-dwpts.svg" width="100%" alt="DWPTS: Daily Work Planning, Capacity Management & Observability Platform">
</a>

<p align="center">
  <a href="https://dwpts.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-dwpts.vercel.app-512BD4?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=vercel" alt="Live Demo"></a>
  <a href="https://github.com/palashmore/DWPTS"><img src="https://img.shields.io/badge/Repository-DWPTS-238636?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=github" alt="Repository"></a>
  <a href="https://dwpts.onrender.com/swagger/index.html"><img src="https://img.shields.io/badge/API_Docs-OpenAPI_Swagger-009688?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=swagger" alt="API Docs"></a>
</p>
<p align="center"><sub>ASP.NET Core 8 · Angular 18 · PostgreSQL 16 · Redis 7 · Kafka · SignalR · Docker · GitHub Actions CI + security scan</sub></p>

<a href="https://github.com/palashmore/stockpulse-orderblock-dashboard">
  <img src="assets/project-stockpulse.svg" width="100%" alt="StockPulse: Real-Time Stock Market Dashboard with Order Block Analysis">
</a>

<p align="center">
  <a href="https://stockpulse-orderblock-dashboard.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-stockpulse.vercel.app-0284C7?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=vercel" alt="Live Demo"></a>
  <a href="https://github.com/palashmore/stockpulse-orderblock-dashboard"><img src="https://img.shields.io/badge/Repository-StockPulse-238636?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=github" alt="Repository"></a>
</p>
<p align="center"><sub>React 19 · NSE / Nifty 50 order-flow, Smart Money Concepts order blocks and options-chain OI buildup · Dockerized</sub></p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/palashmore/centralauth"><b>CentralAuth</b></a><br />
      <sub>Centralized OAuth 2.1 / OpenID Connect identity provider on Supabase Auth: single sign-on, PKCE, zero-trust app isolation across web, mobile and backend clients</sub><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=stack&message=TypeScript%20%7C%20Supabase%20%7C%20OAuth%202.1&labelColor=3178C6&color=111827" alt="stack TypeScript Supabase OAuth 2.1" /><br /><br />
      <a href="https://centralauth.vercel.app"><img src="https://img.shields.io/badge/Live-centralauth.vercel.app-10b981?style=flat-square&logo=vercel&logoColor=white" alt="Live"></a>
      <a href="https://github.com/palashmore/centralauth"><img src="https://img.shields.io/badge/Repository-centralauth-238636?style=flat-square&logo=github&logoColor=white" alt="Repository"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/palashmore/lunaflow"><b>LunaFlow</b></a><br />
      <sub>Privacy-first menstrual health PWA: cycle forecasting with uncertainty intervals, sub-10-second daily logging, supply tracking and clinical reports</sub><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=stack&message=TypeScript%20%7C%20PWA&labelColor=3178C6&color=111827" alt="stack TypeScript PWA" /><br /><br />
      <a href="https://lunaflow-cyan.vercel.app"><img src="https://img.shields.io/badge/Live-lunaflow.vercel.app-10b981?style=flat-square&logo=vercel&logoColor=white" alt="Live"></a>
      <a href="https://github.com/palashmore/lunaflow"><img src="https://img.shields.io/badge/Repository-lunaflow-238636?style=flat-square&logo=github&logoColor=white" alt="Repository"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/palashmore/home-expence"><b>Home Expense</b></a><br />
      <sub>Multi-household financial management with staff payroll, push notifications, RBAC and 450+ audit checks</sub><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=stack&message=Node.js%20%7C%20Vanilla%20JS%20%7C%20PWA&labelColor=339933&color=111827" alt="stack Node.js Vanilla JS PWA" /><br />
      <sub>scrypt auth · durable sync via GitHub Gist · 9 test suites</sub><br /><br />
      <a href="https://home-expence-pink.vercel.app"><img src="https://img.shields.io/badge/Live-home--expence.vercel.app-10b981?style=flat-square&logo=vercel&logoColor=white" alt="Live"></a>
      <a href="https://github.com/palashmore/home-expence"><img src="https://img.shields.io/badge/Repository-home--expence-238636?style=flat-square&logo=github&logoColor=white" alt="Repository"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/palashmore/nofollow-web"><b>NoFollow Web</b></a><br />
      <sub>Local-only desktop tool that drives your own logged-in browser to find Instagram non-followers and cancel pending requests; pauses on any platform warning, never retries</sub><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=stack&message=JavaScript%20%7C%20Browser%20automation&labelColor=F7DF1E&color=111827" alt="stack JavaScript Browser automation" /><br /><br />
      <a href="https://github.com/palashmore/nofollow-web"><img src="https://img.shields.io/badge/Repository-nofollow--web-238636?style=flat-square&logo=github&logoColor=white" alt="Repository"></a>
    </td>
  </tr>
</table>

<sub>
Also: <a href="https://github.com/palashmore/kafkaConsumerProject">kafkaConsumerProject</a> (Kafka consumer-group reference) ·
<a href="https://github.com/palashmore/Palash-portfolio-">Palash-portfolio-</a> (portfolio site) ·
<a href="https://github.com/palashmore?tab=repositories">all repositories →</a>
</sub>

---

<img src="assets/title-toolkit.svg" width="100%" alt="04 Toolkit — The tools I reach for.">

<a id="-toolkit"></a>
<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Languages &amp; Core Frameworks</strong><br /><br />
      <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
      <img src="https://img.shields.io/badge/.NET_Core_/_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Core" />
      <img src="https://img.shields.io/badge/ASP.NET_MVC-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET MVC" />
      <img src="https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="Entity Framework" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
    </td>
    <td width="50%" valign="top">
      <strong>Backend &amp; API Architecture</strong><br /><br />
      <img src="https://img.shields.io/badge/ASP.NET_Web_API-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="ASP.NET Web API" />
      <img src="https://img.shields.io/badge/REST_APIs-009688?style=flat-square&logo=fastapi&logoColor=white" alt="REST APIs" />
      <img src="https://img.shields.io/badge/gRPC_Services-244c5a?style=flat-square&logo=google&logoColor=white" alt="gRPC" />
      <img src="https://img.shields.io/badge/SignalR_WebSockets-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="SignalR" />
      <img src="https://img.shields.io/badge/OAuth_2.1_/_OIDC-EB5424?style=flat-square&logo=auth0&logoColor=white" alt="OAuth 2.1 / OIDC" />
      <img src="https://img.shields.io/badge/LINQ-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="LINQ" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Frontend &amp; UI Engineering</strong><br /><br />
      <img src="https://img.shields.io/badge/Angular_18-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular" />
      <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
      <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA" />
      <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
      <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    </td>
    <td width="50%" valign="top">
      <strong>Databases &amp; Caching</strong><br /><br />
      <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
      <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
      <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Messaging &amp; Integration</strong><br /><br />
      <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
      <img src="https://img.shields.io/badge/WhatsApp_Business_API-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp Business API" />
      <img src="https://img.shields.io/badge/OpenAPI_/_Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="OpenAPI / Swagger" />
    </td>
    <td width="50%" valign="top">
      <strong>Cloud, DevOps &amp; Tooling</strong><br /><br />
      <img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white" alt="Azure DevOps" />
      <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
      <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
      <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render" />
    </td>
  </tr>
</table>

---

<a id="-activity"></a>
### 📊 Activity
<!-- Stats cards use the public github-readme-stats instance, which rate-limits. To self-host: deploy https://github.com/anuraghazra/github-readme-stats to Vercel with a PAT_1 secret, then replace github-readme-stats.vercel.app below with your domain. -->

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=palashmore&show_icons=true&hide_rank=true&hide_border=true&border_radius=12&bg_color=0D1117&title_color=A78BFA&text_color=adbac7&icon_color=512BD4&custom_title=GitHub%20Activity" height="165" alt="GitHub stats for palashmore" />
  &nbsp;&nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=palashmore&layout=compact&hide_border=true&border_radius=12&bg_color=0D1117&title_color=A78BFA&text_color=adbac7&langs_count=6&hide=hack,css,html" height="165" alt="Top languages for palashmore" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=palashmore&theme=transparent&hide_border=true&ring=512BD4&fire=512BD4&currStreakLabel=512BD4&sideLabels=adbac7&dates=adbac7&currStreakNum=adbac7&sideNums=adbac7" height="165" alt="GitHub streak stats for palashmore" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=palashmore&theme=github_dark" width="100%" alt="Contribution activity graph for palashmore" />
</p>

<p align="center">
  <a href="https://github.com/palashmore"><img src="https://ghchart.rshah.org/512BD4/palashmore" width="100%" alt="Contribution calendar for palashmore" /></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/palashmore/palashmore/output/github-snake.svg" width="100%" alt="Contribution snake for palashmore" />
</p>

---

<img src="assets/title-connect.svg" width="100%" alt="05 Connect — Let's build something exceptional.">

<a id="-connect"></a>
<p align="center">
  Open to backend, platform and data-heavy problems: .NET services, SQL performance, event pipelines, integrations.<br />
  Fastest reply is email; LinkedIn works too.
</p>

<p align="center">
  <a href="mailto:palash123more@gmail.com"><img src="https://img.shields.io/badge/Email_me-palash123more@gmail.com-EA4335?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=gmail" alt="Email"></a>
  <a href="https://linkedin.com/in/palash-more"><img src="https://img.shields.io/badge/LinkedIn-palash--more-0A66C2?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=linkedin" alt="LinkedIn profile"></a>
  <a href="https://palash-portfolio-delta.vercel.app"><img src="https://img.shields.io/badge/Portfolio-palash--portfolio-512BD4?style=for-the-badge&labelColor=0D1117&logoColor=white&logo=vercel" alt="Portfolio website"></a>
</p>

<img src="assets/footer-signature.svg" width="100%" alt="Palash More">
