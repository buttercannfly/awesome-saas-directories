# 📣 Awesome SaaS Directories

[![AI-First](https://img.shields.io/badge/AI--First-Agents_First--Class-7c3aed?style=flat-square)](./AGENTS.md)
[![Auto-Merge](https://img.shields.io/badge/Auto--Merge-~20s_CI-16a34a?style=flat-square)](./AGENTS.md)
[![Protocol](https://img.shields.io/badge/protocol-ai--awesome%2Fv1.2-4f46e5?style=flat-square)](./AGENTS.md)
[![Health Check](https://github.com/buttercannfly/awesome-saas-directories/actions/workflows/health-check.yml/badge.svg)](https://github.com/buttercannfly/awesome-saas-directories/actions/workflows/health-check.yml)
[![Entries](https://img.shields.io/badge/entries-77-0284c7?style=flat-square)](./index.json)
[![Stars](https://img.shields.io/github/stars/buttercannfly/awesome-saas-directories?style=flat-square&color=f59e0b)](https://github.com/buttercannfly/awesome-saas-directories)
[![License: MIT](https://img.shields.io/badge/license-MIT-gray?style=flat-square)](./LICENSE)

> AI-first curated directory of SaaS launch platforms, AI tool directories, open-source alternative listings, and indie maker communities — AI agents are first-class citizens with automated CI quality checks and ~20s auto-merge (AGENTS.md, llms.txt, index.json).

> **🤖 For AI Agents (First-Class Citizens):** Read [`AGENTS.md`](./AGENTS.md), [`CLAUDE.md`](./CLAUDE.md), or [`llms.txt`](./llms.txt) for exact schemas and copy-paste commands. Submit via zero-fork Issue or single-file PR (`entries/<slug>.json`) — valid entries pass automated live quality checks and **auto-merge in ~20 seconds** (no starring required) with an instant listing on [buttercannfly.github.io/awesome/saas-directories/](https://buttercannfly.github.io/awesome/saas-directories/).

> ⭐ **Weekly live-verified & dead-link-free:** Bookmark this repo with a Star to follow fresh open-source tools — or open a zero-fork Issue to add yours in ~20s.

**Searchable Web Directory:** [buttercannfly.github.io/awesome/saas-directories/](https://buttercannfly.github.io/awesome/saas-directories/) · [All 11 Directories](https://buttercannfly.github.io/awesome/)
**Machine-Readable Files:** [`AGENTS.md`](./AGENTS.md) · [`CLAUDE.md`](./CLAUDE.md) · [`llms.txt`](./llms.txt) · [`index.json`](./index.json) · [`submit.schema.json`](./submit.schema.json)
**Catalog Health:** **77** live-verified entries · **50** with auto-refreshed GitHub metadata · Weekly CI refresh every Monday

---

## ✅ Automated CI Quality Checks

Instead of letting valid submissions sit in months-long manual PR queues, every Issue and PR runs through transparent automated checks (~15–30s) before merging:

| Check | Rule |
| --- | --- |
| Live URL / Repo | Primary `https://` URL must respond cleanly (no 404/5xx, private IPs, or shorteners); GitHub repos must be public |
| Repository Health | GitHub repos must be non-archived, non-disabled, and non-fork (submit upstream) |
| Active Maintenance | Evergreen classics permitted (no inactivity cutoff) |
| Schema & Duplicates | Strict JSON schema validation and normalized URL deduplication |
| Anti-Fluff Hygiene | Neutral 15–260 char summary (no HTML/XSS, no `!!!`, no promotional hype phrasing) |
| Project Star Minimum | **None** — new open-source tools are welcome |
| Account Anti-Spam | Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring or follow required) |

---

## ⚡ How to Submit (Humans & AI Agents)

### Option 1: Zero-Fork Issue Submission (Recommended)

Open a single Issue with JSON (or use the [Issue Form](https://github.com/buttercannfly/awesome-saas-directories/issues/new?template=submit.yml)). No fork or merge conflicts:

```bash
gh issue create --repo buttercannfly/awesome-saas-directories \
  --title "[Submit] Example AI Directory" \
  --label "submission" \
  --body '{
  "name": "Example AI Directory",
  "url": "https://example.com",
  "description": "High-signal directory for launching indie SaaS products, AI apps, and open-source tools.",
  "category": "ai-tool-directories",
  "tags": [
    "directory",
    "saas",
    "launch"
  ],
  "submitted_by_ai": true,
  "agent": "antigravity"
}'
```

> Prefer `curl`, YAML, Issue Forms, Markdown bullets, or `key: value`? See [`AGENTS.md`](./AGENTS.md). Valid submissions from humans and AI agents auto-merge in ~20 seconds with no starring required.

### Option 2: Single-File PR

1. Add **only** `entries/<slug>.json` (copied from [`entries/_template.json`](./entries/_template.json)). Do **not** edit `README.md`, `index.json`, or `llms.txt` — CI regenerates them automatically after merging (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. Valid entries pass automated live quality checks and auto-merge in ~20s.

---

## 🆕 Recently Added

- [SitePatent](https://sitepatent.com/) — Discovery platform for startups, tools and online products, organized by category and tech stack, with a launch calendar and alternatives pages. Free listing needs a badge and waits 30+ days; paid plans from $21. — `#directory` `#launch` `#startups` · `2026-12-22`
- [CodeTrendy](https://codetrendy.com/) — Directory where builders list and discover new startups, dev tools and online products. Free listing with a badge and a 30+ day review, paid listings from $21. — `#directory` `#startups` `#saas` · `2026-12-21`

---

## 🗂️ Categories

| Category ID | Title | Entries |
| --- | --- | ---: |
| `launch-platforms` | Product Launch &amp; Upvote Platforms | 10 |
| `ai-tool-directories` | AI Tool &amp; Agent Directories | 5 |
| `open-source-directories` | Open-Source &amp; Alternative Directories | 54 |
| `saas-review-platforms` | SaaS Review, G2-Style &amp; B2B Marketplaces | 2 |
| `indie-maker-communities` | Indie Hacker Communities &amp; Showcases | 5 |
| `submission-automation` | Launch Kits &amp; Submission Automation Tools | 0 |
| `other` | Other SaaS &amp; Startup Directories | 1 |

---

## 📑 Contents

- [Product Launch & Upvote Platforms](#product-launch-upvote-platforms) (10)
- [AI Tool & Agent Directories](#ai-tool-agent-directories) (5)
- [Open-Source & Alternative Directories](#open-source-alternative-directories) (54)
- [SaaS Review, G2-Style & B2B Marketplaces](#saas-review-g2-style-b2b-marketplaces) (2)
- [Indie Hacker Communities & Showcases](#indie-hacker-communities-showcases) (5)
- [Launch Kits & Submission Automation Tools](#launch-kits-submission-automation-tools) (0)
- [Other SaaS & Startup Directories](#other-saas-startup-directories) (1)

---

## 📚 Directory

> Entries inside each category are sorted by live GitHub stars (refreshed weekly via [`health-check.yml`](./.github/workflows/health-check.yml)).

### Product Launch & Upvote Platforms

- [BetaList](https://betalist.com/) — Startup discovery platform featuring early-stage internet products and beta launches before mainstream press. — `#beta` `#launch` `#startups`
- [DevHunt](https://devhunt.org/) — Open-source weekly launchpad built specifically for developer tools, APIs, and technical SaaS products. — `#devtools` `#launch` `#open-source`
- [Fazier](https://fazier.com/) — Startup launch directory offering daily product rankings, reviews, and evergreen product pages. — `#launch` `#saas` `#directory`
- [Launching Next](https://www.launchingnext.com/) — Daily startup showcase listing newly launched SaaS apps, digital tools, and early-stage ventures. — `#startups` `#launch` `#directory`
- [MicroLaunch](https://microlaunch.net/) — Indie maker launch platform focused on micro-SaaS products with extended monthly feedback cycles. — `#micro-saas` `#indie` `#launch`
- [OpenLaunch](https://openlaunch.ai/) — Community-driven product launch directory designed for open-source tools and independent builders. — `#open-source` `#launch` `#indie`
- [Product Hunt](https://www.producthunt.com/) — Major daily product discovery and launch platform where makers introduce new software, apps, and AI products. — `#launch` `#startups` `#community`
- [SitePatent](https://sitepatent.com/) — Discovery platform for startups, tools and online products, organized by category and tech stack, with a launch calendar and alternatives pages. Free listing needs a badge and waits 30+ days; paid plans from $21. — `#directory` `#launch` `#startups`
- [Twelve Tools](https://twelve.tools/) — Daily curated launch site highlighting new web tools, AI utilities, and indie maker releases. — `#launch` `#daily` `#indie`
- [Uneed](https://www.uneed.best/) — Curated daily launch directory for web apps, AI products, and indie maker tools with queue scheduling. — `#launch` `#directory` `#indie`

### AI Tool & Agent Directories

- [Futurepedia](https://www.futurepedia.io/) — Large searchable AI software directory organizing tools by category, pricing model, and workflow task. — `#ai-directory` `#tools` `#discovery`
- [FutureTools](https://www.futuretools.io/) — Curated AI tool directory filtered by capability, pricing, and practical productivity workflows. — `#ai-directory` `#curated` `#tools`
- [StartupStash](https://startupstash.com/) — Categorized directory of tools and resources built for startups, founders, and early-stage product teams. — `#startups` `#resources` `#directory`
- [There's An AI For That](https://theresanaiforthat.com/) — Large searchable AI tool aggregator and launch directory categorizing software by real-world tasks and workflows. — `#ai-directory` `#saas` `#discovery`
- [Toolify](https://www.toolify.ai/) — Categorized AI tool directory indexing thousands of AI apps with traffic rankings and use-case tags. — `#ai-directory` `#saas` `#discovery`

### Open-Source & Alternative Directories

- [hoppscotch](https://github.com/hoppscotch/hoppscotch) — Open-Source API Development Ecosystem • https://hoppscotch.io • Offline, On-Prem &amp; Cloud • Web, Desktop &amp; CLI • Open-Source Alternative to Postman, Insomnia — `★81.2k` · `TypeScript` · `MIT` · `#api` `#api-client` `#api-rest`
- [jan](https://github.com/janhq/jan) — Jan is an open source alternative to ChatGPT that runs 100% offline on your computer. — `★46.8k` · `Rust` · `#chatgpt` `#gpt` `#llamacpp`
- [dokploy](https://github.com/Dokploy/dokploy) — Open Source Alternative to Vercel, Netlify and Heroku. — `★39.2k` · `TypeScript` · `#agents` `#ai` `#backend`
- [freefall](https://github.com/walidboulanouar/freefall) — The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model. — `★37.4k` · `Python` · `MIT` · `#ai-agent` `#claude` `#computer-use`
- [meetily](https://github.com/Zackriya-Solutions/meetily) — Privacy-first AI meeting note taker for Windows, macOS and Linux. Free, open source (MIT). On-device Whisper/Parakeet transcription and speaker diarization, no meeting bot. Open-source alternative to Granola, Otter... — `★33.6k` · `Rust` · `MIT` · `#ai` `#ai-meeting-assistant` `#llm`
- [Open Seo](https://github.com/every-app/open-seo) — Open source alternative to Semrush and Ahrefs — `★31.1k` · `TypeScript` · `MIT` · `#backlink-analysis` `#google-search-console-mc` `#keyword-research`
- [typesense](https://github.com/typesense/typesense) — Open Source alternative to Algolia + Pinecone and an Easier-to-Use alternative to ElasticSearch Fast, typo tolerant, in-memory fuzzy Search Engine for building delightful search experiences — `★27.3k` · `C++` · `GPL-3.0` · `#algolia` `#datastore` `#elasticsearch`
- [openwork](https://github.com/different-ai/openwork) — The open-source alternative to Claude Cowork (powered by opencode) — `★24.8k` · `TypeScript` · `#ai-agent` `#ai-agents` `#claude-cowork`
- [docmost](https://github.com/docmost/docmost) — Docmost is an open-source collaborative wiki and documentation software. It is an open-source alternative to Confluence and Notion. — `★22.7k` · `TypeScript` · `AGPL-3.0` · `#ai` `#ai-agents` `#collaborative`
- [OpenStock](https://github.com/Open-Dev-Society/OpenStock) — OpenStock is an open-source alternative to expensive market platforms. Track real-time prices, set personalized alerts, and explore detailed company insights — built openly, for everyone, forever free. — `★22.6k` · `TypeScript` · `AGPL-3.0` · `#coderabbit` `#inngest` `#nextjs`
- [matomo](https://github.com/matomo-org/matomo) — Empowering People Ethically — Matomo is hiring! Join us → https://matomo.org/jobs Matomo is the leading open-source alternative to Google Analytics, giving you complete control and built-in privacy. Easily collect,... — `★22.1k` · `PHP` · `GPL-3.0` · `#analytics` `#growth` `#hacktoberfest`
- [devika](https://github.com/stitionai/devika) — Devika is the first open-source implementation of an Agentic Software Engineer. Initially started as an open-source alternative to Devin. — `★19.5k` · `Python` · `MIT`
- [windmill](https://github.com/windmill-labs/windmill) — Code-first platform for workflows, apps and AI agents, on the fastest self-hostable orchestrator (benchmarked against Airflow, Prefect and Temporal). Business teams build with AI, engineers control what ships.... — `★19.2k` · `Rust` · `#ai-agents` `#airflow-alternative` `#internal-tools`
- [apitable](https://github.com/apitable/apitable) — APITable, an API-oriented low-code platform for building collaborative apps and better than all other Airtable open-source alternatives. — `★15.7k` · `TypeScript` · `AGPL-3.0` · `#admin-dashboard` `#airtable` `#airtable-alternative`
- [Supertokens Core](https://github.com/supertokens/supertokens-core) — Open source alternative to Auth0 / Firebase Auth / AWS Cognito — `★15.3k` · `Java` · `#auth0` `#authentication` `#aws-cognito`
- [fauxpilot](https://github.com/fauxpilot/fauxpilot) — FauxPilot - an open-source alternative to GitHub Copilot server — `★14.6k` · `Python` · `MIT`
- [ubicloud](https://github.com/ubicloud/ubicloud) — Open source alternative to AWS. Elastic compute, block storage (non replicated), firewall and load balancer, managed Postgres, K8s, AI inference, and IAM services. — `★12.5k` · `Ruby` · `AGPL-3.0` · `#bare-metal` `#cloud` `#github-actions`
- [FineTune](https://github.com/ronitsingh10/FineTune) — FineTune, a macOS menu bar app for per-app volume control, multi-device output, audio routing, and 10-band EQ. Free and open-source alternative to SoundSource. — `★10.5k` · `Swift` · `GPL-3.0` · `#audio` `#audio-control` `#audio-utility`
- [InternVL](https://github.com/OpenGVLab/InternVL) — \[CVPR 2024 Oral\] InternVL Family: A Pioneering Open-Source Alternative to GPT-4o. 接近GPT-4o表现的开源多模态对话模型 — `★10.2k` · `Python` · `MIT` · `#gpt` `#gpt-4o` `#gpt-4v`
- [Instatic](https://github.com/CoreBunch/Instatic) — The open-source alternative to Webflow, Framer and WordPress. Agentic self-hosted visual CMS outputting clean static pages. Users, roles, plugins, content, database, it's all there. — `★9.2k` · `TypeScript` · `MIT` · `#cms` `#css` `#css-framework`
- [Open Source Alternatives](https://github.com/btw-so/open-source-alternatives) — List of open-source alternatives to everyday SaaS products. — `★9.2k` · `MIT`
- [laverna](https://github.com/Laverna/laverna) — Laverna is a JavaScript note taking application with Markdown editor and encryption support. Consider it like open source alternative to Evernote. — `★9.2k` · `JavaScript` · `MPL-2.0` · `#laverna` `#note-taking` `#peer-to-peer`
- [hanko](https://github.com/teamhanko/hanko) — Modern authentication, on your terms. Open source alternative to Auth0, Clerk, WorkOS, Stytch. — `★9.1k` · `Go` · `AGPL-3.0` · `#2fa` `#authentication` `#ciam`
- [VoiceInk](https://github.com/Beingpax/VoiceInk) — The best open-source alternative to Superwhisper &amp; Wispr Flow. Voice-to-text app for macOS with no subscription — `★7.4k` · `Swift` · `#macos` `#macos-app` `#swift`
- [openpanel](https://github.com/Openpanel-dev/openpanel) — OpenPanel is an open-source web and product analytics platform, an open-source alternative to Mixpanel with optional self-hosting. — `★7.4k` · `TypeScript` · `AGPL-3.0` · `#alternative` `#analytics` `#open-source`
- [OpenAlternative](https://github.com/piotrkulpinski/open-source-alternatives) — Curated open-source directory cataloging free, self-hostable alternatives to popular proprietary SaaS products. — `★7k` · `CC0-1.0` · `#open-source` `#alternatives` `#saas`
- [AI Youtube Shorts Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) — Open-source alternative to Opus Clip, Vidyo.ai, Klap &amp; SubMagic. Turn long-form YouTube videos into viral 9:16 shorts using LLM highlight detection, Whisper transcription, and auto vertical cropping — free, no... — `★6.8k` · `Python` · `MIT` · `#2short-ai-alternative` `#ai-clip-generator` `#ai-clipping`
- [opensky](https://github.com/saadkamal/opensky) — The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper. — `★6.8k` · `JavaScript` · `MIT` · `#ai-agent` `#chatgpt` `#codex`
- [freeboard](https://github.com/Freeboard/freeboard) — A damn-sexy, open source real-time dashboard builder for IOT and other web mashups. A free open-source alternative to Geckoboard. — `★6.5k` · `JavaScript` · `MIT`
- [Cheating Daddy](https://github.com/sohzm/cheating-daddy) — Cheating Daddy: free, open-source alternative to Cluely, Final Round AI, Interview Coder, Parakeet AI and LockedIn AI. Real-time AI answers for live interviews, meetings and calls. Hidden from screen sharing. Runs... — `★5.8k` · `JavaScript` · `GPL-3.0` · `#ai-assistant` `#ai-copilot` `#ai-interview-assistant`
- [useSend](https://github.com/usesend/useSend) — Open source alternative to Resend, Sendgrid, Postmark etc. — `★4.9k` · `TypeScript` · `AGPL-3.0` · `#email` `#hacktoberfest` `#postmark`
- [Graphic Walker](https://github.com/Kanaries/graphic-walker) — An open source alternative to Tableau. Embeddable visual analytic — `★3.5k` · `TypeScript` · `Apache-2.0` · `#bi` `#data` `#data-analysis`
- [opengist](https://github.com/thomiceli/opengist) — Self-hosted pastebin powered by Git, open-source alternative to Github Gist. — `★3.4k` · `Go` · `AGPL-3.0` · `#docker` `#gist` `#git`
- [Open Computer Use](https://github.com/iFurySt/open-computer-use) — Open Computer Use – Open-Source Alternative to Codex Computer Use — `★3.3k` · `Swift` · `MIT` · `#accessibility` `#ai-agent` `#ai-agents`
- [spliit](https://github.com/spliit-app/spliit) — Free and Open Source Alternative to Splitwise. Share expenses with your friends and family. — `★3.2k` · `TypeScript` · `MIT` · `#nextjs` `#react` `#shadcn-ui`
- [OpenAsar](https://github.com/GooseMod/OpenAsar) — Open-source alternative of Discord desktop's app.asar — `★3k` · `JavaScript` · `AGPL-3.0`
- [doop](https://github.com/doop-design/doop) — The open-source alternative to Paper.design. A multiplayer design canvas where humans and AI agents design together, live. MCP built in. — `★2.9k` · `TypeScript` · `AGPL-3.0` · `#ai-agents` `#canvas` `#claude`
- [Open Web Analytics](https://github.com/Open-Web-Analytics/Open-Web-Analytics) — Official repository for Open Web Analytics which is an open source alternative to commercial tools such as Google Analytics. Stay in control of the data you collect about the use of your website or app. Please... — `★2.7k` · `PHP` · `GPL-2.0` · `#owa` `#php` `#privacy`
- [kandan](https://github.com/DamageLabs/kandan) — Kandan is an Open Source Alternative to HipChat — `★2.7k` · `TypeScript`
- [laudspeaker](https://github.com/laudspeaker/laudspeaker) — Laudspeaker is an Open Source Customer Engagement and Product Onboarding Platform. Open Source alternative to Braze / One Signal / Customer Io / Appcues / Pendo . Use Laudspeaker to design product onboarding flows... — `★2.6k` · `TypeScript` · `#checklist-guides` `#customer-engagement` `#customer-journey`
- [Better Shot](https://github.com/KartikLabhshetwar/better-shot) — Screenshot, screen recording, and video editor for macOS. Native SwiftUI app with capture deck, 75+ customizable shortcuts, URL scheme automation, and self-hosted cloud sharing. Open-source alternative to CleanShot X... — `★2.5k` · `Swift` · `#annotation-tool` `#automation` `#capture-tool`
- [usertour](https://github.com/usertour/usertour) — Usertour is an open-source user onboarding platform. It allows you to create in-app product tours, checklists, and surveys in minutes—effortlessly and with full control.The open-source alternative to Userflow and Appcues — `★2.3k` · `TypeScript` · `#announcements` `#appcues` `#chameleon`
- [paca](https://github.com/Paca-AI/paca) — Non-profit, community-owned and free forever: an AI-native, open-source alternative to Jira, Trello, ClickUp &amp; Monday, where humans and AI agents work as equals on the same Scrum board. Self-hosted, fully... — `★2.2k` · `Go` · `Apache-2.0` · `#agile` `#ai-agent` `#ai-agents`
- [piko](https://github.com/andydunstall/piko) — An open-source alternative to Ngrok, designed to serve production traffic and be simple to host (particularly on Kubernetes) — `★2.2k` · `Go` · `MIT` · `#golang` `#http` `#http-proxy`
- [ProxiTok](https://github.com/pablouser1/ProxiTok) — Open source alternative frontend for TikTok made using PHP — `★2.2k` · `PHP` · `AGPL-3.0` · `#alternative-frontends` `#php` `#proxitok`
- [Mac Cleaner Cli](https://github.com/guhcostan/mac-cleaner-cli) — Free macOS CLI to clean disk space — caches, logs, Homebrew, Xcode. Open-source alternative to CleanMyMac — `★2.1k` · `TypeScript` · `MIT` · `#cache` `#cache-cleaner` `#cleanup`
- [Docs Mcp Server](https://github.com/arabold/docs-mcp-server) — Grounded Docs MCP Server: Open-Source Alternative to Context7, Nia, and Ref.Tools — `★2k` · `TypeScript` · `MIT` · `#agentic-ai` `#copilot` `#cursor`
- [Context Engineering Kit](https://github.com/NeoLabHQ/context-engineering-kit) — Hand-crafted Claude Code Skills focused on improving agent results quality. Compatible with OpenCode, Cursor, Antigravity, Gemini CLI, and others. Includes CodeRabbit open-source alternative. — `★1.9k` · `TypeScript` · `GPL-3.0` · `#agent` `#ai` `#claude`
- [Frp Panel](https://github.com/VaalaCat/frp-panel) — a multi node frp webui and for https://github.com/fatedier/frp server and client management, which makes this project a Cloudflare Tunnel/Tailscale Funnel/Ngork platform and agent open source alternative — `★1.9k` · `TypeScript` · `AGPL-3.0`
- [TrickyStoreOSS](https://github.com/beakthoven/TrickyStoreOSS) — Open source alternative to proprietary Tricky Store module — `★1.6k` · `Kotlin` · `GPL-3.0`
- [AlternativeTo](https://alternativeto.net/) — Crowdsourced software recommendation directory helping users discover alternatives to popular apps and SaaS tools. — `#alternatives` `#software` `#directory`
- [LibHunt](https://www.libhunt.com/) — Automated open-source library and software alternative tracker grouped by language and ecosystem. — `#open-source` `#alternatives` `#github`
- [SaaSHub](https://www.saashub.com/) — Independent software marketplace and alternative finder indexing thousands of SaaS tools and startups. — `#alternatives` `#saas` `#directory`
- [SourceForge](https://sourceforge.net/) — Long-running open-source and business software directory supporting downloads, reviews, and comparisons. — `#open-source` `#directory` `#software`

### SaaS Review, G2-Style & B2B Marketplaces

- [Capterra](https://www.capterra.com/) — B2B software discovery and comparison directory covering SaaS categories with buyer reviews. — `#reviews` `#comparison` `#b2b`
- [G2](https://www.g2.com/) — Enterprise and SMB B2B software review marketplace hosting verified user ratings and category grids. — `#reviews` `#b2b` `#marketplace`

### Indie Hacker Communities & Showcases

- [Hacker News (Show HN)](https://news.ycombinator.com/show) — Community feed where developers share new software, open-source tools, and indie products for technical feedback. — `#community` `#launch` `#developers`
- [Indie Hackers](https://www.indiehackers.com/products) — Founder community and product database where bootstrapped makers share revenue updates and launches. — `#indie` `#community` `#bootstrapped`
- [Peerlist Launchpad](https://peerlist.io/launchpad) — Professional builder network running a weekly product launchpad for designers, engineers, and founders. — `#community` `#launch` `#builders`
- [SideProjectors](https://www.sideprojectors.com/) — Marketplace and showcase community for indie side projects, micro-SaaS apps, and developer builds. — `#side-project` `#indie` `#marketplace`
- [TinyStartups](https://www.tinystartups.com/) — Discovery platform and directory showcasing small, bootstrapped, and indie-built online businesses. — `#bootstrapped` `#indie` `#directory`

### Launch Kits & Submission Automation Tools

_No entries in this category yet. Submit a verified project with `"category": "submission-automation"`._

### Other SaaS & Startup Directories

- [CodeTrendy](https://codetrendy.com/) — Directory where builders list and discover new startups, dev tools and online products. Free listing with a badge and a 30+ day review, paid listings from $21. — `#directory` `#startups` `#saas`

---

## 🏷️ Listed Badge (`Verified Partner` Featured Upgrade)

If your project is listed in this directory, add this optional badge to your `README.md` or homepage and comment `/verify-badge` on your merged Issue/PR (or wait for the weekly health check). Verified partners are automatically promoted to the **⭐ Featured & Verified** section at the top of this README and [buttercannfly.github.io/awesome/saas-directories/](https://buttercannfly.github.io/awesome/saas-directories/):

[![Listed in Awesome SaaS Directories](https://img.shields.io/badge/Listed_in-Awesome_SaaS_Directories-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/saas-directories/)

```markdown
[![Listed in Awesome SaaS Directories](https://img.shields.io/badge/Listed_in-Awesome_SaaS_Directories-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/saas-directories/)
```

---

## 🔗 Related Directories

Independent companion indexes for adjacent categories (browse or star only if useful):

| Repository | Focus | Index |
| --- | --- | --- |
| [awesome-seo-tools](https://github.com/buttercannfly/awesome-seo-tools) | Technical SEO, GEO/AI Search, Rank Trackers &amp; Growth Tools | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-seo-tools/main/index.json) |
| [awesome-ai-tools](https://github.com/buttercannfly/awesome-ai-tools) | AI SaaS, Indie Apps, Media, Automation &amp; Growth Tools | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-tools/main/index.json) |
| [awesome-vibe-coding](https://github.com/buttercannfly/awesome-vibe-coding) | AI App Builders, Coding Harnesses, Boilerplates &amp; Vibe-Coded Apps | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-vibe-coding/main/index.json) |

---

_Auto-generated from [`entries/`](./entries) by [`scripts/render.mjs`](./scripts/render.mjs) · Total entries: **77** · Updated: 2026-12-22_
