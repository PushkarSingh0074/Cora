<div align="center">

<img src="assets/ring-live.gif" width="300" alt="Cora's ring cycling through its states: idle, listening, thinking, speaking, approval and music"/>

# Cora: a personal AI assistant for study, interviews and everyday life

**Talk to it or type to it: it explains, quizzes, plans your study, runs a spoken mock interview with a strict report card, plays music, sets reminders, checks websites and keeps an eye on the study website it runs. Cora is the sub-agent of [Harvey](https://github.com/PushkarSingh0074/Harvey).**

### [▶ Try the live demo](https://cora-demo.cora-worker.workers.dev)

*The real Cora interface, in any browser on any PC or phone. 10 minutes and 50 requests per visit, with no sign-up.*

![Cloudflare Workers](https://img.shields.io/badge/cloud-Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-React-3178C6?logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/PC%20app-Tauri%20%2F%20Rust-000000?logo=rust&logoColor=white)
![Kotlin](https://img.shields.io/badge/phone-Android%20%2F%20Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Tests](https://img.shields.io/badge/tests-373%20passing-brightgreen)
![Cost](https://img.shields.io/badge/running%20cost-%E2%82%B90%20(free%20tiers)-brightgreen)

</div>

> **This is a showcase repository.** The source code is private and **available for review on request** (contact details at the end).

---

## Contents

- [What Cora is](#what-cora-is)
- [The problem it solves](#the-problem-it-solves)
- [See it working](#see-it-working)
- [What it can do](#what-it-can-do)
- [Interview practice](#interview-practice)
- [Accessibility](#accessibility)
- [How it works](#how-it-works)
- [The model router](#the-model-router)
- [Voice](#voice)
- [Security model](#security-model)
- [Cora and Harvey](#cora-and-harvey)
- [The live demo: how it stays safe](#the-live-demo-how-it-stays-safe)
- [Test results](#test-results)
- [Known limits](#known-limits)
- [Numbers](#numbers)
- [Tech stack](#tech-stack)
- [History](#history)

---

## What Cora is

Cora is a personal assistant built as a small system, not a chat window:

- **A brain in the cloud.** It runs on Cloudflare's edge, is always on, and is the same Cora from every device.
- **A browser app** that works on any computer, tablet or phone, and adapts to each: a rail and side panel on wide screens, a bottom bar on phones.
- **A PC tray app.** A floating ring, a Right Alt talk key, music ducking while it speaks, and native actions such as opening apps and media keys.
- **An Android app.** A home-screen widget, a talk button that can be the phone's assistant, a floating bubble, native recording and torch, volume and app control.
- **A Telegram bot** with the same Cora behind it.
- **Harvey, its supervisor.** Harvey is the owner's main assistant; Cora is its sub-agent for study, interviews, the study website and the phone.

Everything runs on **free tiers**: the cost of running Cora is ₹0.

<p align="center"><img src="assets/home.png" alt="Cora's home screen: quick actions, an approval waiting, and the daily brief"/></p>

---

## The problem it solves

A student preparing for exams and placements juggles study plans, mock interviews, mail, reminders and, here, a study website to run. Paid assistants cost money every month, and free chatbots forget everything, can't act and stop when one provider is busy. Cora puts all of it behind one voice on every device, remembers what matters, acts with approval, and keeps answering on free tiers alone by switching providers when one is busy.

---

## See it working

**Ask, and it acts.** Study help that corrects a wrong answer, then a reminder that pops up when due, all in one conversation:

<p align="center"><img src="assets/chat-demo.gif" width="820" alt="Cora explains Article 21, corrects a quiz answer and sets a reminder"/></p>

| Chat with live tools | Music in the built-in player |
|---|---|
| <img src="assets/chat.png" alt="Chat"/> | <img src="assets/music.png" alt="Music player"/> |

| Spoken mock interview with an answer coach | Strict interview report card |
|---|---|
| <img src="assets/interview.png" alt="Interview with the answer coach"/> | <img src="assets/report-card.png" alt="Interview report card"/> |

| Work (full Cora): the study website at a glance | Skills and memory |
|---|---|
| <img src="assets/work.png" alt="Work tab with visits per day"/> | <img src="assets/skills.png" alt="Skills and memory"/> |

| Control: accounts, phone pairing and settings | The live demo's start screen |
|---|---|
| <img src="assets/control.png" alt="Control"/> | <img src="assets/start.png" alt="Demo start screen"/> |

**On the phone:** the same app, sized for one hand.

<p align="center">
  <img src="assets/phone-home.png" width="260" alt="Cora on a phone: Home"/>
  &nbsp;&nbsp;
  <img src="assets/phone-chat.png" width="260" alt="Cora on a phone: Chat"/>
</p>

<sub>Screenshots use sample data: no real numbers, mail, accounts or memories are shown. In the public demo the Work tab is a live website health check instead.</sub>

---

## What it can do

| Area | What Cora does |
|---|---|
| **Study help** | Explains any topic simply, quizzes you one question at a time, builds study plans and tracks topics with dates, for UPSC, SSC, NEET, JEE, GATE or any exam |
| **Interview practice** | A spoken mock interview: one question at a time, follow-ups on vague answers, a live answer coach and a strict report card ([details](#interview-practice)) |
| **Daily brief** | At a time you choose: your plan, only the mail that matters (with a one-line gist each), the study website's numbers and the news, read aloud in full |
| **Live information** | Weather, news by topic, web search, Wikipedia, dictionary, currency, and reading any web page |
| **Music** | Finds and plays songs, videos and playlists in its own player; pause, next and volume by voice, answered instantly |
| **Your day** | Reminders that pop up and are spoken, notes, recurring tasks and memory of lasting facts about you |
| **Google** | Gmail (important senders first, ignored senders left out) and Google Calendar; replies are drafted, and sending needs approval |
| **The study website** | Visits today, yesterday, 7 and 30 days, users, sign-ups, errors and reports; what students ask for that the notes don't cover yet; drafts to review and publish (with approval); uploading new notes |
| **Website health** | Checks whether any public website is up and how fast it answers, with response-time charts |
| **Devices** | Open apps, media keys and volume on the PC; torch, apps and voice on the phone |

---

## Interview practice

The interview is Cora's strongest feature, and it works for anyone in the demo:

- **Starts like a real interviewer.** It first asks which role you're preparing for and your level, asks one short follow-up about your background, and then the interview proper begins, aimed at that role.
- **A real panel's mix.** Questions rotate between your resume and projects (probed one level deeper: a design choice, a trade-off, what broke), grounded technical fundamentals that aren't on your resume, and behavioural questions answered in the STAR shape. A wrong technical answer is corrected in one line.
- **Fast.** Each turn is a single model call, about a second and a half. Filler-only answers ("um") get "I didn't catch that" with no model call, and lasting facts are saved in the background after the reply.
- **One question at a time**, spoken aloud. Cora reacts briefly to your answer, then asks the next one, and digs deeper when an answer is vague ("Can you give a concrete example?").
- **No repeats.** In the full Cora every question already asked is checked in code, both by wording and by topic, so it never asks about your daily routine three times; the demo keeps the list of asked questions in the interviewer's instructions.
- **Answer coach.** While you think, a side panel suggests a strong answer and, after you reply, rates it 1 to 5 with one concrete tip.
- **Strict report card.** Delivery is measured in code: words, speaking pace against the ideal 120 to 160 words a minute, filler words and stutters. Content, clarity, structure and confidence are scored by a model under a strict rubric where an average answer is 5 out of 10. You get a verdict and three things to fix. The card names the model that graded it: the main model is tried first and retried once if busy, and when a smaller model has to step in, the card says so.
- **Hands-free.** It listens until a 3-second pause, re-listens if it heard nothing, and never starts recording after the report or an error. Typing is always an option.

---

## Accessibility

Every setting is saved on Cora's server, so the PC app, the phone app and the website all follow it:

- **Text size** from 85% to 160%, with layouts that reflow at every width from phone to wide desktop.
- **High contrast**, **reduce motion** (the ring and all decorative animation stop) and a **dyslexia-friendly** font with wider letter and line spacing.
- **Colour-blind-safe status colours** (blue and orange instead of green and red), and every status also has a word or an icon.
- **Full keyboard use** with a visible focus ring, screen-reader names on every control, and captions and a transcript for everything Cora says.

---

## How it works

```mermaid
flowchart LR
    subgraph Devices
        PC[PC tray app<br/>Tauri / Rust<br/>ring, Right Alt,<br/>native actions]
        PH[Android app<br/>Kotlin<br/>widget, bubble, assistant]
        WB[Web app<br/>React, any browser]
        TG[Telegram bot]
    end
    subgraph Cloud["Cloudflare edge (free tier)"]
        W[Worker<br/>API, sign-in, approvals]
        DO[Durable Object 'Brain'<br/>agent loop]
        D1[(D1<br/>messages, memories,<br/>tasks, audit)]
        KV[(KV<br/>settings, app builds)]
        CR[Cron, every minute<br/>reminders, brief, health,<br/>encrypted backups]
        RT[Model router<br/>private text: Groq,<br/>Cerebras, Workers AI only]
    end
    subgraph Models["Free model providers"]
        G[Groq]
        GM[Gemini<br/>no private text]
        CB[Cerebras]
        OR[OpenRouter / GitHub Models<br/>no private text]
        WA[Workers AI]
    end
    PP[Study website API]
    HV[Harvey<br/>supervisor]

    PC --> W
    PH --> W
    WB --> W
    TG --> W
    W --> DO
    DO --> D1
    W --> KV
    CR --> DO
    DO --> RT
    RT --> G & GM & CB & OR & WA
    DO --> PP
    HV -- private entrance HarveyLink<br/>service binding, shared secret --> W
    W -- music, service binding --> HV
```

**A request's path:**

1. **Instant answers.** Pause, next, volume, "open Notepad", the time and "take my interview" are handled by code in well under a second, with no model call.
2. **Classification.** The request is sorted into a lane (fast, main, deep, private, background or grade), so different kinds of work start on different providers.
3. **Picking tools.** Only the tool groups the request needs are offered, which keeps prompts small and answers fast.
4. **The agent loop.** The model calls tools, Cora runs them and returns the results for a few steps, and the answer streams back word by word.
5. **Honesty checks.** Cora never claims an action happened unless a tool result says so, and a tool call a model writes as text is caught and run instead of shown.

---

## The model router

Cora uses **only free model tiers**, with one account per provider; the other providers are the fallback. The router makes that dependable:

- **Health scores:** speed, recent failures and quota use decide which model is tried first.
- **Cooldowns:** a rate limit puts that model aside for exactly as long as the provider asks.
- **Fallback:** one busy provider never fails a request; the next one answers.
- **Private lane:** requests carrying memories, chat history or mail only go to providers whose terms say they don't train on prompts (table below). If all of those are busy, Cora says so instead of using another provider.
- **Background lane:** work done after a reply (chat summaries, saving facts, the answer coach) runs on Workers AI first, so it never competes with live answers for the shared free quotas.
- **No call when code can answer:** the time, the date, sums like "15% of 2400", media keys and the interview's opening line never reach a model.
- **Gemini thought signatures** are kept and sent back with tool calls.
- **A model check** in the Control screen names any model a provider has retired.

**One account per provider.** Each provider below has exactly one free account; the others are the fallback.

| Provider | Models | Used for | Gets private text? |
|---|---|---|---|
| Groq | gpt-oss-120b, gpt-oss-20b, Whisper large-v3 | Most chat, interview, speech to text | **Yes** (terms: no training on API data) |
| Cerebras | gpt-oss-120b | Fallback in most lanes, second choice for report cards | **Yes** (terms: no training on API data) |
| Cloudflare Workers AI | Llama 3.3 | Background work, last fallback | **Yes** (Cloudflare doesn't train on customer content) |
| Google Gemini (free tier) | 2.5 Pro, Flash, Flash-Lite | Hard questions, the public demo, last resort | **No** (free tier may use prompts to improve Google's products) |
| OpenRouter (free model) | gpt-oss-20b | Main-lane fallback | **No** (some free hosts may train) |
| GitHub Models | gpt-4.1 | Main and deep-lane fallback | **No** (not confirmed for this service) |

<sub>Provider terms checked on 23 Dec 2026. "Private text" means memories, chat history, summaries and mail; it is checked by a test that fails if such a request ever reaches another provider.</sub>

---

## Voice

| | |
|---|---|
| **Talk** | Right Alt on the PC (the mic opens on key down), the talk button anywhere, or the phone's assistant button |
| **Speech to text** | Whisper large-v3 on Groq, with caption junk ("subtitles by…") stripped |
| **Voice** | A natural neural voice, with the device's own voice as a fallback |
| **While talking** | Other apps' audio is lowered on the PC, then restored |
| **States** | Idle, listening, thinking and speaking, shown by the ring everywhere |

Cora's ring shows every state: on the PC as a floating ring, in the app as the centrepiece, and amber when an approval is waiting.

<p align="center"><img src="assets/ring-states.png" alt="Cora's ring states: idle, listening, thinking, speaking, approval and offline"/></p>

---

## Security model

- **One owner.** Sign-in is with Google for a single allowed account. Phones pair with a short-lived code and hold their own token.
- **Risk levels per tool**, decided by code, never by the model: *read* runs directly, *draft* prepares without sending, and *public* actions (sending mail, publishing a page) always raise an **approval card**.
- **The untrusted-content rule.** Once a turn has read outside text (a web page, an email), sending and raw links are refused for the rest of that turn, so a page can't instruct Cora to act.
- **No keys in code.** Every key is a platform secret; the repository holds names only.
- **Encrypted backups.** Every Sunday the data that matters (chats, memories, notes, tasks) is compressed, encrypted with AES-GCM and sent to the owner's private Telegram chat; a restore only adds missing rows. A restore into a test copy brought every row back identical.
- **Audit log** of every turn and tool call, with time, outcome and duration.

---

## Cora and Harvey

[Harvey](https://github.com/PushkarSingh0074/Harvey) is the owner's main assistant; Cora is its sub-agent:

- **Harvey supervises Cora through a private entrance** that has no web address: only Harvey's service binding on the same Cloudflare account can reach it, with a shared secret, never across the public internet.
- When Harvey is asked about the study website or interview practice, it **asks Cora** and answers from Cora's reply.
- Harvey's **Cora tab** shows Cora's health (turns, failures, builds, devices, models) and its activity, with no message text.
- **A wrong secret is refused and logged** as a security event. Cora's old public door for Harvey is closed, so wrong keys sent to the public site can never lock Harvey out.
- **Cora calls Harvey** the same way for music, so both apps share one player, favourites and history.
- **Not end-to-end encrypted.** The link never crosses the public internet and Cloudflare protects it in transit, but Cloudflare's own systems handle the requests in plain form, as with any Cloudflare Worker. Replaying a captured call isn't blocked by the link itself; capturing one would need access to the owner's Cloudflare account.

---

## The live demo: how it stays safe

The [demo](https://cora-demo.cora-worker.workers.dev) is the **same app**, built in demo mode and served by a small separate Worker:

- **The real thing where possible:** chat, voice in and out, study help, the interview with its coach and report card, weather, news, search, Wikipedia, currency, music, reminders and notes.
- **General purpose, for anyone:** every tab works. Work is a live **website health check** (type any public address and get its status and response time; private and local addresses are refused) with sample sites and charts, and Music plays real songs from ready-made playlists or a search.
- **Sample data where a stranger mustn't reach anything private:** mail, calendar, memories and a virtual phone. Each answer says so, and nothing in the demo belongs to a real person.
- **Isolation:**
  - Your chat, interview, notes and reminders stay **in your browser**.
  - The demo runs in its own instance and can't read Cora's own data.
  - Visitors' addresses are kept only as a salted daily hash.
- **Limits:** 10 minutes and 50 requests a session, 3 sessions a day per visitor, a daily cap for all visitors, and its own share of the voice. It uses its own model share first, so visitors don't slow the owner's Cora.

---

## Test results

| What was tested | Sample | Result |
|---|---|---|
| Automated tests (Vitest), no real provider called | 373 tests | **All pass** (23 Dec 2026) |
| Private text never reaches a provider that may train | Every lane, all providers but one busy | Only Groq, Cerebras or Workers AI are called |
| Harvey link | Wrong, missing, replayed and expired secrets; 10 wrong keys a minute; old door | Wrong or missing refused and logged; lockout can't reach the private entrance; old door refuses everything (410); replay and expiry **not** blocked (see limits) |
| Interview report card vs answer quality | 30 made-up transcripts: 10 strong, 10 average, 10 weak | Average Cora score **8.2** strong (7.5–9.0), **5.7** average (5.0–7.2), **3.3** weak (2.5–4.0): the three levels never overlap |
| Backup restore | Full copy of the backed-up tables, restored twice into an empty test database | Every row back, identical; the second restore added nothing |

<sub>The 30 transcripts are our own test set and the scores are Cora's; they have **not yet been compared with a person's scores**, and they come from one grading run, so how much the scores change between runs is not measured yet.</sub>

---

## Known limits

- **Free tiers run out.** On a busy day every free provider can be rate-limited; Cora retries for about a minute, then says "All my free providers are busy". Private requests have fewer providers to fall back on, so they hit this first.
- **Report cards can come from a smaller model** when the main one stays busy; the card says so, and those scores are less exact.
- **The Harvey link is not end-to-end encrypted** and doesn't block a replayed call; it relies on having no public address.
- **One owner.** Sign-in allows a single Google account; it isn't built for several users.
- **The demo** is limited to 10 minutes and 50 requests a visit, uses sample mail and memories, and keeps your data only in your browser.

---

## Numbers

| | |
|---|---|
| **Tools** | 48 agent tools, plus instant code paths for media, volume, apps and the time |
| **Devices** | PC (Windows), Android phone and tablet, any browser and Telegram |
| **Models** | 6 free providers, one account each, health-scored routing with fallback |
| **Tests** | 373 automated tests (Vitest); every tool is tested against a faked provider reply |
| **Updates** | The PC and phone apps build in CI and install updates by themselves when you're away |
| **Running cost** | ₹0 (free tiers only) |

---

## Tech stack

**Cloud:** `Cloudflare Workers` · `Durable Objects` · `D1` · `KV` · `Workers AI` · `TypeScript` · `Vitest`
**Apps:** `React` · `Vite` · `Tauri 2 (Rust, Win32 APIs)` · `Android (Kotlin, PackageInstaller self-update)`
**Models:** `Groq (gpt-oss, Whisper large-v3)` · `Google Gemini` · `Cerebras` · `OpenRouter` · `GitHub Models` · `Llama 3.3 on Workers AI`
**Delivery:** `GitHub Actions` (PC and phone builds) · self-hosted update channel

## History

- **v1 (Nov 2026):** the cloud brain, the free-model router, the web app, the PC tray app and the Telegram bot, with study help, reminders, music and the daily brief.
- **v2 (Dec 2026):** the Android app with widget and bubble, the spoken mock interview with its coach and report card, the study website's Work tab, Cora as Harvey's supervised sub-agent, and the public demo.
- **v2.1 (late Dec 2026):** music shared with Harvey (one player across PC and phone, with a live progress line and volume), the interview rebuilt as a real mock interview (role first, then resume, technical and behavioural rounds, one model call a turn), full accessibility settings, and a general-purpose public demo with a live website health check.

---

## Setup

The source is private; for reviewers with access, the setup is short:

1. **Cloud:** `cd worker && npm install`, create the D1 database and KV namespace named in `wrangler.jsonc`, apply the migrations, add each provider key with `wrangler secret put` (names are listed in `.env.example`), then `npx wrangler deploy`.
2. **Web app:** `cd app && npm install && npm run build` (the Worker serves it). `npm run build:demo` builds the public demo, deployed from `demo/`.
3. **PC and phone apps:** built by GitHub Actions on every push that touches `tray/` or `android/`; both install updates by themselves.
4. **Tests:** `cd worker && npx vitest run`.

---

## Author

**Pushkar Singh**, B.Tech CSE (Data Science) '27, Galgotias College of Engineering and Technology

- Portfolio: https://pushkarsingh0074.github.io/Portfolio/
- LinkedIn: https://www.linkedin.com/in/pushkar-singh-048458285/
- Email: hks20071979@gmail.com
