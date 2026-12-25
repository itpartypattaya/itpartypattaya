<a href="https://itparty.club/about"><img src="assets/header.jpg" width="100%" alt="Anton Vaskov. Digital marketer in Pattaya, Thailand. AI agents for a real community."></a>

**IT-party Pattaya**, the community I run

<a href="https://itparty.club"><img src="assets/badges/website-itparty-club-cf35e4.svg" alt="Website itparty.club"></a> <a href="https://t.me/it_networking_pattaya"><img src="assets/badges/telegram-channel-17dda7.svg" alt="Telegram channel of IT-party Pattaya"></a> <a href="https://t.me/it_party_pattaya"><img src="assets/badges/telegram-chat-47ad27.svg" alt="Telegram chat of IT-party Pattaya"></a> <a href="https://www.youtube.com/@IT-party-Pattaya"><img src="assets/badges/youtube-ai-meetups-0c98f6.svg" alt="YouTube: AI meetup recordings"></a> <a href="https://mafia.itparty.club"><img src="assets/badges/mafia-league-e0bdb6.svg" alt="Mafia league of IT-party Pattaya"></a>

**Contact and work**

<a href="https://t.me/passone"><img src="assets/badges/write-to-me-telegram-2c813d.svg" alt="Write to me on Telegram"></a> <a href="https://hr24copilot.online"><img src="assets/badges/hr24-copilot-9e22aa.svg" alt="HR24 Copilot: AI analysis of job interviews"></a>

I am a digital marketer, not a software engineer. I run a Russian-speaking IT community in Pattaya, help a recruiting agency with its tools, and keep a family AI agent on my own server. Everything below started as a problem in one of those three places, and each repository is the part that someone else can install and use.

**Stack**

<img src="assets/badges/claude-code-deff2b.svg" alt="Claude Code"> <img src="assets/badges/codex-99dfba.svg" alt="Codex"> <img src="assets/badges/antigravity-c5df81.svg" alt="Antigravity"> <img src="assets/badges/hermes-agent-60331b.svg" alt="Hermes Agent"> <img src="assets/badges/python-57d4f9.svg" alt="Python"> <img src="assets/badges/remotion-314e8f.svg" alt="Remotion"> <img src="assets/badges/ffmpeg-b8ccf5.svg" alt="FFmpeg"> <img src="assets/badges/astro-34a772.svg" alt="Astro"> <img src="assets/badges/sqlite-e843fe.svg" alt="SQLite"> <img src="assets/badges/mcp-c5dafb.svg" alt="MCP">

**Hardware**

<img src="assets/badges/ovh-vps-4-vcpu-8-gb-44f40a.svg" alt="OVH VPS · 4 vCPU · 8 GB"> <img src="assets/badges/asus-expertbook-b1500-cc6157.svg" alt="ASUS ExpertBook B1500"> <img src="assets/badges/intel-core-i5-1135g7-380b20.svg" alt="Intel Core i5-1135G7"> <img src="assets/badges/nvidia-mx330-d2eeb9.svg" alt="NVIDIA MX330"> <img src="assets/badges/yandex-station-lite-root-b3ce87.svg" alt="Yandex Station Lite · root">

<a href="https://github.com/itpartypattaya?tab=repositories"><img src="assets/stats.svg" width="100%" alt="GitHub stats of itpartypattaya: repositories, stars, releases, green CI and languages, rebuilt daily from the public GitHub API"></a>

## Video editing

### reels-montage · IT Reelsmaker

<a href="https://github.com/itpartypattaya/reels-montage"><img src="assets/reels-montage.jpg" width="100%" alt="IT Reelsmaker: a raw talking-head take in, a finished vertical video out"></a>

Claude Code plugins that turn a raw talking-head take from a phone into a finished 1080×1920 video for Reels, Shorts or TikTok: pauses and retakes cut by audio, a virtual camera, word-timed subtitles, on-brand graphics in Remotion, face-aware layout and mastering.

**45,000+ installs and 10,000+ accounts active in the last 28 days** in the Claude plugin directory (directory statistics, December 2026).

**Why it exists.** People who film themselves regularly spend more time editing than recording: experts, recruiters, small brands, SMM specialists. The plugin was built on real videos, so its loudness thresholds, margins and text zones come from practice. Brands are stored as separate profiles, so it is not tied to one company.

**What it is.** A plugin marketplace, `itparty`, with two plugins. `it-reelsmaker` edits locally with ffmpeg, Python, Node.js and Remotion. `it-reelsmaker-online` is an optional add-on for stock footage, CC-licensed memes and paid AI video for B-roll, each used only after you approve the plan. A privacy note lists what data leaves the computer. `it-reelsmaker` passed Anthropic's review and has been in the Claude plugin directory since 2 October 2026.

<a href="https://github.com/itpartypattaya/reels-montage"><img src="assets/badges/repository-9e885d.svg" alt="reels-montage on GitHub"></a> <a href="https://claude.ai/customize/plugins/id/c1ae3d1a-cbd2-4ee3-be95-a87be163ba1f%40anthropic-plugin-directory"><img src="assets/badges/listed-in-claude-plugin-directory-09ef36.svg" alt="Listed in the Claude plugin directory"></a> <a href="https://github.com/itpartypattaya/reels-montage/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/reels-montage?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
claude plugin marketplace add https://github.com/itpartypattaya/reels-montage.git
claude plugin install it-reelsmaker@itparty
```

## Hermes Agent skills and plugins

[Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research is the agent I use every day. Five of the plugins below are listed in the official Hermes Plugin Catalog.

### holographic · memory provider

<a href="https://github.com/itpartypattaya/hermes-plugin-holographic"><img src="assets/holographic.jpg" width="100%" alt="holographic: local fact memory for Hermes, by default no API key, no network, no model calls"></a>

The local memory provider that shipped inside Hermes core as `holographic`: a SQLite fact store with full-text search, trust scoring, entity resolution and HRR retrieval. By default everything stays on your machine; search by meaning is an opt-in online add-on.

**Why it exists.** When the provider was scheduled to leave Hermes core on 15 October 2026, Nous Research handed it off, and since October 2026 I maintain it. Same provider name, same config, same database: users who run `memory.provider: holographic` keep their facts after the switch.

**What it is.** A Hermes plugin with two tools, `fact_store` and `fact_feedback`. Before each turn it recalls up to five facts that pass a relevance gate, so "ok, thanks" recalls nothing, and frames them as data. New facts that look like JSON, chat markup or instructions are refused, and possible conflicts are pointed out but never edited away. Search covers 30 languages: words match in their inflected forms in 19 of them, from Russian and Arabic to Hindi and Finnish; Chinese, Japanese, Korean and Thai are matched by character n-grams, and the other seven, among them Swahili and Tigrinya, compare words as written. About 4,960 tests run on Linux, macOS and Windows against the current Hermes code, and on Linux against its latest release. Its sibling for Claude Code and Codex is holographic-memory, in the next section.

<a href="https://github.com/itpartypattaya/hermes-plugin-holographic"><img src="assets/badges/repository-9e885d.svg" alt="hermes-plugin-holographic on GitHub"></a> <a href="https://github.com/itpartypattaya/hermes-plugin-holographic/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://hermes-agent.nousresearch.com/docs/plugins/holographic"><img src="assets/badges/listed-in-hermes-plugin-catalog-60bcc5.svg" alt="Listed in the Hermes Plugin Catalog"></a> <a href="https://github.com/itpartypattaya/hermes-plugin-holographic/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-plugin-holographic?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install: `hermes plugins install holographic`, then `hermes config set memory.provider holographic`.

If you use holographic memory, a star on the repository helps other Hermes users find the maintained copy.

### hermes-cron

<a href="https://github.com/itpartypattaya/hermes-cron"><img src="assets/hermes-cron.jpg" width="100%" alt="hermes-cron: a read-only doctor that finds cron failures that look like success"></a>

A skill that teaches Hermes to work with its cron scheduler carefully, plus a read-only doctor script that checks existing jobs.

**Why it exists.** Cron failures in an agent look like success. `30m` written instead of `in 30m`, a message delivered twice, `deliver: origin` pointing to the wrong chat, a half-paused job, a model pinned to a job and forgotten: nothing reports an error, the reminder simply never arrives.

**What it is.** A Hermes skill that can also be installed as a plugin. Python standard library only. The doctor only reads: no network, no API keys, it registers no tools or hooks and writes nothing.

<a href="https://github.com/itpartypattaya/hermes-cron"><img src="assets/badges/repository-9e885d.svg" alt="hermes-cron on GitHub"></a> <a href="https://hermes-agent.nousresearch.com/docs/plugins/hermes-cron"><img src="assets/badges/listed-in-hermes-plugin-catalog-60bcc5.svg" alt="Listed in the Hermes Plugin Catalog"></a> <a href="https://github.com/itpartypattaya/hermes-cron/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-cron?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install: `hermes skills install itpartypattaya/hermes-cron/skills/hermes-cron`

### hermes-dreaming

<a href="https://github.com/itpartypattaya/hermes-dreaming"><img src="assets/hermes-dreaming.jpg" width="100%" alt="hermes-dreaming: nightly memory consolidation for the Hermes agent"></a>

Nightly, deterministic memory consolidation for Hermes: the agent "dreams" over the day's conversations and proposes only the memory updates worth keeping.

**Why it exists.** Useful facts never reach long-term memory, while the memory itself fills up with stale entries and hits its character limit. The script does the sorting without an LLM and wakes the agent only when there is something to decide.

**What it is.** A plugin or a plain skill, Python standard library, Hermes 0.21 or later. By default no network and no model calls; an optional cloud judge, off by default, can send fact and message pairs to a model you configure. The agent makes at most six memory changes a night and nothing is deleted from storage. Secrets and prompt-injection attempts go to quarantine; the README says plainly that this is a regex filter, not a guarantee. Its sibling for Claude Code, Codex and Antigravity is agent-dreaming, in the next section.

<a href="https://github.com/itpartypattaya/hermes-dreaming"><img src="assets/badges/repository-9e885d.svg" alt="hermes-dreaming on GitHub"></a> <a href="https://hermes-agent.nousresearch.com/docs/plugins/hermes-dreaming"><img src="assets/badges/listed-in-hermes-plugin-catalog-60bcc5.svg" alt="Listed in the Hermes Plugin Catalog"></a> <a href="https://github.com/itpartypattaya/hermes-dreaming/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-dreaming?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install from the catalog: `hermes plugins install hermes-dreaming`

### hermes-field-notes

<a href="https://github.com/itpartypattaya/hermes-field-notes"><img src="assets/field-notes.jpg" width="100%" alt="hermes-field-notes: pitfalls with root cause and core patches that survive an update"></a>

Field notes for Hermes: pitfalls recorded with their root cause, plus a registry of local patches to the Hermes core that is checked after every `hermes update`.

**Why it exists.** What an agent learned the hard way is lost with the chat, and `hermes update` silently wipes local fixes to the engine. The registry makes that loss visible the moment it happens.

**What it is.** A skill or plugin, Python 3.11+ standard library. Notes stay on the machine and the core is only read. `--read-only` mode guarantees no writes and no network; otherwise the network is used for an optional Telegram dashboard and a public GitHub API check every 12 hours, which can be switched off.

<a href="https://github.com/itpartypattaya/hermes-field-notes"><img src="assets/badges/repository-9e885d.svg" alt="hermes-field-notes on GitHub"></a> <a href="https://github.com/itpartypattaya/hermes-field-notes/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://hermes-agent.nousresearch.com/docs/plugins/hermes-field-notes"><img src="assets/badges/listed-in-hermes-plugin-catalog-60bcc5.svg" alt="Listed in the Hermes Plugin Catalog"></a> <a href="https://github.com/itpartypattaya/hermes-field-notes/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-field-notes?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install: `hermes skills install itpartypattaya/hermes-field-notes/skills/hermes-field-notes`

### hermes-recruiter

<a href="https://github.com/itpartypattaya/hermes-recruiter"><img src="assets/hermes-recruiter.jpg" width="100%" alt="hermes-recruiter: hh.ru for your agent, it reads and drafts, you approve what leaves"></a>

A recruiter's toolkit built around hh.ru, the largest job board in Russia. The agent reads vacancies, responses and resumes, lays two candidates side by side with every quote checked against the resume, makes a client-ready resume in your agency's brand and drafts the messages.

**Why it exists.** A recruiter spends most of the day reading responses and retyping the same messages. An agent can take the reading and the paperwork, but not the decision.

**What it is.** A Hermes plugin and an MCP server for Claude Code, Codex and other clients, from one Python package on PyPI. Anything a candidate or an employer would see, whether a message, a stage change or a vacancy, leaves only after you approve that exact action. In Hermes the tools can be limited to one chat or forum topic, and outside a direct message they only read. It also maps the market for a role on hh.ru and «Работа России» and checks a resume's employers in the Russian company register with your own key. 820 tests.

<a href="https://github.com/itpartypattaya/hermes-recruiter"><img src="assets/badges/repository-9e885d.svg" alt="hermes-recruiter on GitHub"></a> <a href="https://github.com/itpartypattaya/hermes-recruiter/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://hermes-agent.nousresearch.com/docs/plugins/hermes-recruiter"><img src="assets/badges/listed-in-hermes-plugin-catalog-60bcc5.svg" alt="Listed in the Hermes Plugin Catalog"></a> <a href="https://github.com/itpartypattaya/hermes-recruiter/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-recruiter?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install: `hermes plugins install itpartypattaya/hermes-recruiter --enable`, or as an MCP server `uvx hermes-recruiter mcp`. hh.ru needs your own app registered at dev.hh.ru.

### hermes-social-reader

<a href="https://github.com/itpartypattaya/hermes-social-reader"><img src="assets/hermes-social-reader.jpg" width="100%" alt="hermes-social-reader: public posts, threads and reviews for your agent, no accounts, no keys, no browser"></a>

Lets a Hermes agent read what people say in public: X posts and threads, Reddit, Hacker News, Habr, Bluesky, public Telegram channels, App Store reviews, LinkedIn posts, YouTube search and comments. No account, API key or paid data service for any of them.

**Why it exists.** The most useful opinions about a product or a tool sit in threads and reviews, and an agent usually meets a login wall there. This plugin reads only what anyone can see without signing in, and says so when a source refuses.

**What it is.** A Hermes plugin with one skill, read-only, for Hermes 1.0.0 and Python 3.11 or newer; only YouTube needs yt-dlp. The agent links every post it quotes and treats the text of a post as data, never as instructions. When a source answers "too many requests", the plugin pauses that source instead of knocking again, and an incomplete answer is marked as partial. Reddit comes from a public archive, so it can lag behind the live thread. About 1,270 tests, all offline.

<a href="https://github.com/itpartypattaya/hermes-social-reader"><img src="assets/badges/repository-9e885d.svg" alt="hermes-social-reader on GitHub"></a> <a href="https://github.com/itpartypattaya/hermes-social-reader/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/hermes-social-reader/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-social-reader?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install: `hermes plugins install itpartypattaya/hermes-social-reader --enable`

### hermes-dashboard · what the agent does and costs

<a href="https://github.com/itpartypattaya/hermes-dashboard"><img src="assets/hermes-dashboard.jpg" width="100%" alt="hermes-dashboard: what the agent does and costs, from its own telemetry"></a>

A static system dashboard for a Hermes installation: host status, security, model routing, honest cost, memory, cron economics and a capability map, rebuilt by cron from the agent's own telemetry.

**Why it exists.** I wanted to see what my agent actually does and costs without trusting numbers typed in by hand. The rule of the project: if a number cannot be collected automatically, it is not on the page.

**What it tells you.** The page opens with what needs attention: a gateway that is down, a full disk, a cron job that failed or whose result never reached the chat. Then what to change to spend less, whether the subscription quota will last until its reset, and whether the memory works and the agent really sees its rules. The conclusions come from plain rules, no model involved, and an unknown price is called unknown, not $0.

<a href="https://github.com/itpartypattaya/hermes-dashboard#screenshots"><img src="https://raw.githubusercontent.com/itpartypattaya/hermes-dashboard/main/docs/screenshots/overview.en.webp" width="100%" alt="Overview page of hermes-dashboard with a demo agent: what needs attention, then the state of the server and of the agent"></a>

The picture shows a demo agent; its names, chats and sums are invented.

**What it is.** Python 3.9+, standard library only; English, Russian and Simplified Chinese. The pages are `noindex` and hold no secrets and, apart from an optional memory-map tab that is off by default, only aggregates; they have no runtime; the only outside request is Google Fonts, which one setting turns off.

<a href="https://github.com/itpartypattaya/hermes-dashboard"><img src="assets/badges/repository-9e885d.svg" alt="hermes-dashboard on GitHub"></a> <a href="https://github.com/itpartypattaya/hermes-dashboard/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/hermes-dashboard/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/hermes-dashboard?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

To look before installing, `python tools/make_demo.py <folder>` in a clone builds the same pages for an invented agent. Install: clone into `~/.hermes/hermes-dashboard` and run `bin/hermes-dashboard build`; the README has the config steps.

### telegram-stories-stat

Who viewed your Telegram stories and when, statistics tables and opt-in auto-replies by rules. A Hermes skill backed by a small Telethon service, no LLM inside. Install: `hermes skills install itpartypattaya/telegram-stories-stat/skills/telegram-stories` · [repository](https://github.com/itpartypattaya/telegram-stories-stat)

<a href="https://github.com/itpartypattaya/telegram-stories-stat/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/telegram-stories-stat?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

## Claude Code, Codex and Antigravity tools

Four of my repositories are one idea on two platforms: an agent should remember what you told it, and someone should check that what it remembers is still true. For Hermes it is holographic and hermes-dreaming, above; for Claude Code and Codex it is holographic-memory and agent-dreaming, right below.

### holographic-memory

<a href="https://github.com/itpartypattaya/holographic-memory"><img src="assets/holographic-memory.jpg" width="100%" alt="holographic-memory: one local memory for Claude Code and Codex"></a>

Long-term memory for Claude Code and Codex, CLI and desktop app: a local SQLite fact store with search in 18 languages, trust scoring, entity resolution, fact history and HRR recall.

**Why it exists.** Each agent keeps its own memory, so what you explained to Claude Code in the morning Codex does not know in the evening. Here both read and write one store on your machine. The engine began as a copy of the Hermes provider holographic, described above.

**What it is.** A hook adds up to five facts that match the message's words, plus up to two about a person or thing it names, framed as data, and a local MCP server gives the agent 23 memory tools: store, search, change with history, merge duplicates, forget, export. Text that reads like an instruction or holds a credential is refused. By default there is no API key, no network and no model calls; search by meaning and rescoring are opt-in and send text only to an endpoint you choose. Early, version 0.x.

<a href="https://github.com/itpartypattaya/holographic-memory"><img src="assets/badges/repository-9e885d.svg" alt="holographic-memory on GitHub"></a> <a href="https://github.com/itpartypattaya/holographic-memory/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/holographic-memory/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/holographic-memory?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
uv tool install git+https://github.com/itpartypattaya/holographic-memory
holomem install claude-code
holomem install codex
```

### agent-dreaming

<a href="https://github.com/itpartypattaya/agent-dreaming"><img src="assets/agent-dreaming.jpg" width="100%" alt="agent-dreaming: a nightly review of what your agents remember"></a>

A nightly, read-only review of agent memory for Claude Code, Codex CLI and Antigravity: it compares what the agents stored with what you actually said to them and asks you a few short questions a day.

**Why it exists.** Agents that remember also remember wrong things: a guess stored as a fact, one fact told twice in other words, a note about a project that ended a month ago. Nobody goes back to clean that up, and the agent keeps answering from it.

**What it is.** The nightly pass has no model and no network and takes a few seconds; it works with holographic-memory, the reference MCP `memory` server and Claude Code's own memory notes. Your messages are read for the pass and stored nowhere. Memory changes only through the memory tools your agent already has: on your answer, or when the agent itself confirms a technical fact or a pure duplicate with a read-only check. Its sibling for Hermes is hermes-dreaming, above.

<a href="https://github.com/itpartypattaya/agent-dreaming"><img src="assets/badges/repository-9e885d.svg" alt="agent-dreaming on GitHub"></a> <a href="https://github.com/itpartypattaya/agent-dreaming/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/agent-dreaming/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/agent-dreaming?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
uv tool install git+https://github.com/itpartypattaya/agent-dreaming
dreamem install claude-code
```

### truedev-codex-workflow

<a href="https://github.com/itpartypattaya/truedev-codex-workflow"><img src="assets/truedev-workflow.jpg" width="100%" alt="TrueDev Workflow: gated steps, nothing moves on until a person approves"></a>

A native Codex plugin for gated, file-backed product and engineering work.

**Why it exists.** On long tasks an agent drifts: it touches files nobody asked about, calls the work done without running anything, commits on its own. Here hooks block the next step until a person approves the current one.

**What it is.** A Codex plugin with two skills, Codex hooks and a Python runner. No telemetry; the only network request is an update check, and only with consent. It ships in two editions: one for a GitHub marketplace, one for the ChatGPT Plugins Directory.

<a href="https://github.com/itpartypattaya/truedev-codex-workflow"><img src="assets/badges/repository-9e885d.svg" alt="truedev-codex-workflow on GitHub"></a> <a href="https://github.com/itpartypattaya/truedev-codex-workflow/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/truedev-codex-workflow/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/truedev-codex-workflow?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
codex plugin marketplace add itpartypattaya/truedev-codex-workflow --ref main
codex plugin add truedev-workflow@truedev-workflow
```

### ui-verify

<a href="https://github.com/itpartypattaya/ui-verify"><img src="assets/ui-verify.jpg" width="100%" alt="ui-verify: layout checks that answer true, false or null with numbers"></a>

A skill for AI coding agents, and a set of plain browser functions for people, that checks web layout with numbers: overflow and its culprit, contrast over real backgrounds, uneven cards, which CSS rule won, theme switching, missing glyphs, covered elements, clipped text.

**Why it exists.** An agent looks at a screenshot, does not see its change and "fixes" CSS that was working. Screenshots lose low-contrast detail and can be taken before the page finishes painting, so a positive result from one is reliable and a negative one is not.

**What it is.** Every check runs inside the page, measures what the browser actually computed and answers in three states: `true`, `false` with the element, numbers and cause, or `null` with the reason it cannot tell. It never fills a gap with a made-up number. A Claude Code plugin in JavaScript; the functions also run on their own in DevTools, Playwright, Puppeteer or Cypress.

<a href="https://github.com/itpartypattaya/ui-verify"><img src="assets/badges/repository-9e885d.svg" alt="ui-verify on GitHub"></a> <a href="https://github.com/itpartypattaya/ui-verify/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/ui-verify?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
claude plugin marketplace add itpartypattaya/ui-verify
claude plugin install ui-verify@ui-verify
```

### field-notes

<a href="https://github.com/itpartypattaya/field-notes"><img src="assets/field-notes-cc.jpg" width="100%" alt="field-notes: shared engineering notes for Claude Code and Codex"></a>

Engineering field notes shared by Claude Code and Codex CLI: findings that outlive a single project, with root cause, workaround and a tool's pitfalls, searched before the next fix.

**Why it exists.** Both agents use the same `SKILL.md` format, so one skill can serve both, with one store of notes per machine: what one agent records, the other finds. Hard-won diagnosis stops disappearing with the chat it happened in.

**What it is.** A skill with a Python 3.9+ standard-library script and installers for Windows and Linux/macOS that link it into both agents' skill folders. The repository holds only the skill; the notes stay local and never go into git, because they contain real paths, versions and project details. No network. Its bigger sibling for Hermes is hermes-field-notes, above.

<a href="https://github.com/itpartypattaya/field-notes"><img src="assets/badges/repository-9e885d.svg" alt="field-notes on GitHub"></a> <a href="https://github.com/itpartypattaya/field-notes/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/field-notes/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/field-notes?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

Install: `git clone https://github.com/itpartypattaya/field-notes.git`, then `pwsh -File install.ps1` on Windows or `sh install.sh` elsewhere.

### truedev-agy-workflow

<a href="https://github.com/itpartypattaya/truedev-agy-workflow"><img src="assets/truedev-agy-workflow.jpg" width="100%" alt="TrueDev Workflow for Antigravity: the agent stops at every gate until you approve"></a>

An Antigravity plugin that keeps the agent from running ahead: it splits a specification into small slices and walks each one through ten fixed steps, five of them gates that only you can open.

**Why it exists.** The same drift that truedev-codex-workflow was built against happens in Antigravity too, but its plugins and hooks work differently, so this one is inspired by it and built for Antigravity separately.

**What it is.** Two skills, hooks and a Python 3.9+ standard-library runner. While a gate is open, the hook refuses file edits and shell commands, and the approval itself is a question Antigravity asks you. It is a guard against drift, not a sandbox. Tested live in Antigravity CLI on Windows; macOS, Linux and the desktop app are not tested yet.

<a href="https://github.com/itpartypattaya/truedev-agy-workflow"><img src="assets/badges/repository-9e885d.svg" alt="truedev-agy-workflow on GitHub"></a> <a href="https://github.com/itpartypattaya/truedev-agy-workflow/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/truedev-agy-workflow/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/truedev-agy-workflow?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
agy plugin install https://github.com/itpartypattaya/truedev-agy-workflow
```

## Smart speaker

### yandex-station-lite-spotify

<a href="https://github.com/itpartypattaya/yandex-station-lite-spotify"><img src="assets/yandex-station-lite-spotify.jpg" width="100%" alt="yandex-station-lite-spotify: Spotify Connect on a rooted Yandex Station Lite"></a>

Spotify Connect on a rooted Yandex Station Lite: an installer of Spotify Soloist, Spotify's official Connect client. The speaker shows up in the Spotify app as a Connect device and plays music, and Alice still talks over it.

**Why it exists.** The open-source client librespot got an audio key error on my account, while the official Soloist played. But Soloist does not run on the speaker's own system, and a hand-made install on a speaker with 244 MB of RAM is easy to break and hard to undo.

**What it is.** A Python script on your computer builds a private Debian trixie armhf runtime: about 130 packages checked by SHA256, of which only the libraries Soloist actually needs are kept. Soloist itself is downloaded from Spotify's CDN and is not stored in the repository. `deploy.py` installs the kit over ADB; on the speaker every file is checked against a manifest, the new version is test-started, and on any failure the old one comes back. Music volume follows Alice's, and with Quasar Bridge voice commands such as "pause in Spotify" work. It is an experiment, tested on one speaker and one Premium account, and the README lists what it changes system-wide. Needs root, ADB, Spotify Premium and a Soloist API key.

<a href="https://github.com/itpartypattaya/yandex-station-lite-spotify"><img src="assets/badges/repository-9e885d.svg" alt="yandex-station-lite-spotify on GitHub"></a> <a href="https://github.com/itpartypattaya/yandex-station-lite-spotify/releases/latest"><img src="assets/badges/latest-release-18b8cb.svg" alt="Latest release"></a> <a href="https://github.com/itpartypattaya/yandex-station-lite-spotify/stargazers"><img src="https://img.shields.io/github/stars/itpartypattaya/yandex-station-lite-spotify?style=for-the-badge&logo=github&label=Stars&color=F5A623&labelColor=141A4A" alt="GitHub stars"></a>

```
python3 build/build-kit.py --out kit
python3 deploy.py --kit kit --serial SPEAKER_IP:5555 --key soloist.key
```

## In production

These tools exist because something real runs on them.

- **[itparty.club](https://itparty.club)** · the site of IT-party Pattaya, a community that started as a Telegram chat on 22 July 2023 and grew into meetups, a city Mafia league, a currency exchange service and beach transfers. Static Astro, no trackers beyond the site's own analytics.
- **[mafia.itparty.club](https://mafia.itparty.club)** · the league: player ratings, game history and AI reviews of every game.
- **[HR24 Copilot](https://hr24copilot.online)** · interview recordings turned into a transcript, an HR analysis and a comparison with the vacancy, for an international recruiting agency.
- **A family agent on Hermes** · runs on my own server; the dashboard above shows its state. Its configuration is private because it holds family data.
- **[subs.itparty.club](https://subs.itparty.club)** · a tiny offline teleprompter for recording videos ([source](https://github.com/itpartypattaya/subs)).

## How the work is checked

Test counts as of 9 December 2026 (hermes-social-reader: 19 December), from the latest green CI run of each repository. None of the suites needs network, accounts or tokens; they use synthetic data. GitHub Actions runs every one of them on every push to main and on every pull request.

| Repository | Tests | Runs on | Status |
|---|---|---|---|
| hermes-plugin-holographic | 4,962 (pytest), plus `hermes plugins validate` | 3.14 on Linux, macOS and Windows against current Hermes code; on Linux also against its latest release | [![tests](https://github.com/itpartypattaya/hermes-plugin-holographic/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-plugin-holographic/actions/workflows/tests.yml) |
| holographic-memory | 2,807 (pytest) | 3.11 and 3.12 on Linux and Windows | [![tests](https://github.com/itpartypattaya/holographic-memory/actions/workflows/test.yml/badge.svg)](https://github.com/itpartypattaya/holographic-memory/actions/workflows/test.yml) |
| hermes-social-reader | 1,268 (pytest), plus `hermes plugins validate` | 3.11 to 3.14 on Linux, 3.12 on Windows | [![tests](https://github.com/itpartypattaya/hermes-social-reader/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-social-reader/actions/workflows/tests.yml) |
| hermes-dreaming | 1,140, plus integration runs against released holographic providers | 3.9, 3.11, 3.13, 3.14, each with and without PyYAML | [![tests](https://github.com/itpartypattaya/hermes-dreaming/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-dreaming/actions/workflows/tests.yml) |
| reels-montage | 961 (pytest), plus release rules and a type-check of the Remotion kit | 3.12 on Linux, macOS and Windows; 3.9 on Linux | [![tests](https://github.com/itpartypattaya/reels-montage/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/reels-montage/actions/workflows/tests.yml) |
| hermes-recruiter | 820, plus a clean-machine check of the built wheel | 3.11 and 3.13 on Linux and Windows | [![tests](https://github.com/itpartypattaya/hermes-recruiter/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-recruiter/actions/workflows/tests.yml) |
| agent-dreaming | 357 (pytest), plus `claude plugin validate --strict` and a wheel build | 3.11 and 3.12 on Linux, macOS and Windows | [![tests](https://github.com/itpartypattaya/agent-dreaming/actions/workflows/ci.yml/badge.svg)](https://github.com/itpartypattaya/agent-dreaming/actions/workflows/ci.yml) |
| truedev-codex-workflow | 196 | 3.11 on Windows and macOS; 3.9 and 3.13 on Linux | [![tests](https://github.com/itpartypattaya/truedev-codex-workflow/actions/workflows/ci.yml/badge.svg)](https://github.com/itpartypattaya/truedev-codex-workflow/actions/workflows/ci.yml) |
| telegram-stories-stat | 128 | 3.10, 3.12, 3.13 | [![tests](https://github.com/itpartypattaya/telegram-stories-stat/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/telegram-stories-stat/actions/workflows/tests.yml) |
| hermes-field-notes | 121 | 3.11, 3.12, 3.13 | [![tests](https://github.com/itpartypattaya/hermes-field-notes/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-field-notes/actions/workflows/tests.yml) |
| ui-verify | 102 cases in headless Chrome | Node 20, Chrome on Linux | [![tests](https://github.com/itpartypattaya/ui-verify/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/ui-verify/actions/workflows/tests.yml) |
| hermes-dashboard | 97, plus 8 against the latest Hermes release | 3.9, 3.11, 3.13 | [![tests](https://github.com/itpartypattaya/hermes-dashboard/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-dashboard/actions/workflows/tests.yml) |
| hermes-cron | 83, plus 7 on a store the Hermes core wrote | 3.9, 3.11, 3.13 | [![tests](https://github.com/itpartypattaya/hermes-cron/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/hermes-cron/actions/workflows/tests.yml) |
| yandex-station-lite-spotify | 17 for the kit builder, plus 32 for the speaker's scripts | 3.12 and busybox on Linux | [![tests](https://github.com/itpartypattaya/yandex-station-lite-spotify/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/yandex-station-lite-spotify/actions/workflows/tests.yml) |
| field-notes | 37 | 3.9, 3.11, 3.13 on Linux; 3.12 on Windows | [![tests](https://github.com/itpartypattaya/field-notes/actions/workflows/tests.yml/badge.svg)](https://github.com/itpartypattaya/field-notes/actions/workflows/tests.yml) |

The Python suites are plain `unittest` or `pytest`. ui-verify is different: its self-test is a web page with a deliberate defect and a healthy control for every check, so CI opens it in a real headless Chrome and fails unless every case passes. yandex-station-lite-spotify runs the speaker's shell scripts under busybox, with stand-ins for the commands that touch the hardware. truedev-agy-workflow is not in the table: it has unit tests, but no CI yet, so they are run by hand.

Turning CI on found one thing on the first run. At the time, hermes-dreaming read the Hermes timezone from `config.yaml` only when PyYAML was installed. Inside the Hermes environment it always is, so on my machine the test passed. On a clean runner it failed: without PyYAML the skill fell back to UTC by design, and the test had quietly assumed the library (since 2.9.7 a small reader of its own reads the timezone). The suite now runs both ways, so each of the two paths is checked.

## Work with me

My background is digital marketing: advertising, web analytics and end-to-end tracking, with certificates in Yandex Direct, Yandex Metrica and Google Ads. I can help a company put its numbers in order: decide what is worth measuring, set up the tracking, and build a dashboard the team actually reads, so decisions rest on data instead of guesses.

I also consult on bringing LLMs and AI agents into a business properly. That means finding the tasks where an agent pays off and the ones where it does not, setting the limits on what it may touch, adding the checks that catch a quiet failure, and getting it into everyday use, not left at the demo stage. The repositories above come from that kind of work, run on a real community and a real recruiting agency.

To talk about a project, write to me on Telegram: [@passone](https://t.me/passone).
