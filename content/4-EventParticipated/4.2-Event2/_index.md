---
title: "Event 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “Kiro Crew & the Take Ownership Build Challenge”

**Date:** December 5, 2026, 09:15  
**Location:** Bitexco Financial Tower, 26th Floor, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
**Role:** Attendee and challenge participant  

This event was a **Watch & Build Party** in Ho Chi Minh City. It had two parts: first an introduction to **Kiro Crew**, then a hands-on competition, the **Take Ownership Build Challenge – 90 minutes with Kiro**, where teams built a complete web shop using Kiro and the AgentWorks workflow.

![Take Ownership Build Challenge – 90 minutes with Kiro](/images/4-EventParticipated/4.2-Event2/challenge-cover.jpg)

### Event Objectives

- Introduce **Kiro Crew**, an agent workspace that lets people with no programming background build things such as websites by talking to a bot
- Show how a team can build a real product quickly with an AI coding tool (**Kiro**) and a structured workflow (**AgentWorks**)
- Practice working to a fixed time limit (90 minutes) against written requirements and success criteria

### Speakers

- **Thinh Nguyen** - AWS Community Builder
- **Nghi Danh** - AWS Community Builder

*(The two speakers presented the introduction to Kiro and Kiro Crew and guided the Take Ownership Build Challenge.)*

---

### Key Highlights

#### Part 1 – Introduction to Kiro and Kiro Crew

**Initial setup**
- Attendees were guided through installing and signing in to the Kiro app. Signing in with a **Gmail** account gives **50 free credits** for the hands-on labs of the event.
- Before the challenge, every team member installs Kiro Crew, signs in with the same Kiro account and tries a small request on the project folder to make sure everything works.

**Kiro overview**
- Kiro was introduced as an intelligent coding assistant. It was compared with Claude and ChatGPT, but its advantage is **multi-model support**: models from Claude, ChatGPT and Amazon’s own models, giving users more choice for each need.

**Kiro Crew**
- Kiro’s workspace agent, with a **desktop app** (which bundles Kiro CLI) and a **web dashboard**, using the credits of the same Kiro plan.
- Main idea: **people who do not know programming can create a website simply by chatting with a bot**; the demo also covered **connecting sessions** and **switching between accounts**.
- **A new SDLC mindset:** Kiro is a core part of the **AI-driven SDLC (AIDLC)** concept. Instead of a traditional software lifecycle that needs many people and much time, it greatly reduces effort and time by automating repetitive tasks.
- **Smart session management:** ordinary chatbots are limited by the *context window* and lose information in long chats; Kiro Crew automatically creates a **new session for each separate task**, which saves tokens, keeps context accurate and avoids overflowing memory.
- **Memory and self-learning:** Kiro can remember and learn from earlier interactions. Memory starts empty, but with use the system keeps updating its knowledge, making later projects more efficient and more reliable.

#### Part 2 – Take Ownership Build Challenge (90 minutes with Kiro)

**The brief:** *Take Ownership* is a shop selling refurbished laptops, phones and tablets. Today it sells through chat messages, and each device’s condition and battery health sit in a spreadsheet, so customers cannot see how worn a device is, how healthy the battery is, or whether it is in stock, and the owner has no clear view of orders. Each team had to build a **web shop in at most 90 minutes**, running on the owner’s computer, in two parts:

| Part | What it contains |
|------|------------------|
| **Store** (customers) | • Home page with a product grid (photo, name, price, condition-grade badge and battery % as a number), search by name (case-insensitive), filters by category and grade, “Sold out” label <br> • Product page (description, grade meaning, battery bar, stock, quantity picker) <br> • Cart (item count always in the header, change/remove lines, subtotal, shipping, total) <br> • Checkout (name, phone, email, address all required, no online payment, confirmation page with order code and total) |
| **Admin** (owner) | • Products table with grade and battery, add and edit products (photo optional or one of the seed images) <br> • Orders table, newest first, with code, customer, total and status |

**Business rules**

- **Condition grade:** A (Like new), B (Light wear), C (Visible wear), Parts (For parts), each with its own badge color.
- **Battery:** integer 0–100, required for laptops, phones and tablets, none for accessories.
- **Money:** Vietnamese dong, shown like 190.000 ₫. Shipping is **free from a 500.000 ₫ subtotal**, otherwise **30.000 ₫**; total = subtotal + shipping.
- **Stock:** sold-out devices, or quantities above stock, cannot be bought; placing an order lowers the stock.
- **Order status:** New, Shipping, Completed or Cancelled; a new order starts as New.
- **Sample data:** 10 devices loaded from seed/seed-products.json (e.g. MacBook Air M1, ThinkPad T14, iPhone 13 Pro, Pixel 6, iPad 9, AirPods Pro), kept exactly as given.

**Required tech stack and commands**

| Layer | Technology |
|-------|------------|
| Frontend | Node.js 22.12+, TypeScript, React and Vite (frontend/) |
| Backend | Python 3.12 with uv, FastAPI (backend/) |
| Data | One SQLite file via SQLAlchemy Core (no raw SQL), seeded automatically |
| Tests | Vitest (frontend), pytest (backend, including shipping and stock tests), one Playwright end-to-end test of placing an order |

Four npm commands had to work: npm install, npm run dev, npm run seed and npm test.

**Brand rules.** Fonts: Instrument Sans (headings and body), Instrument Serif (accents), JetBrains Mono (code and numbers). Colors: Sea Green #06D6A0, Marigold #FFC145, Coral #F78C6B, Cerulean #118AB2, Raspberry #EF476F, ink Midnight #073B4C; light page background #F0F4F5. Rounded panels with no outline, no over-used gradients, and a plain business tone with no exclamation marks.

**Extras for bonus points (if time allowed):** sort by price or battery; cart survives a refresh; validation of phone (exactly 10 digits starting with 0) and email; delete a product with confirmation; change order status (Cancelled returns items to stock); order lookup by phone number; an admin overview (revenue, number of orders, low-stock devices); and one feature of the team’s own choice.

**Success criteria (8):** app starts with npm install + npm run dev and shows all 10 devices correctly; search and filters work; a customer can buy end to end and the order appears in admin; shipping, total and stock rules hold; the owner can add and edit products and the store updates at once; data survives a restart and npm run seed restores the sample; npm test passes with no browser-console errors; the UI follows the brand. If time ran out, teams were told to prioritize criteria 1, 3, 4 and 5.

**Competition rules**

1. Teams of **at least 2 people**, one shared repo, one member submits the form for the team.
2. Only commits made between the organizers’ start and end times count; **docs/** and **seed/** must not be edited.
3. Use **Kiro with AgentWorks**, and commit .kiro/ and agentworks-docs/ (at least requirements.md, execution-plan.md and audit.md).
4. At least **5 commits spread over at least 45 minutes**, no squashing.
5. Write SUBMISSION.md (app URL, extras done, what is unfinished, extra setup steps), push to a **public GitHub repo** and submit the form with name, email, repo link and a LinkedIn post about the challenge.

#### How AgentWorks works

AgentWorks is a .kiro/ folder of steering and rules that makes Kiro work like a development team: it **asks questions, writes requirements, plans, designs and only then codes**, saving every document in agentworks-docs/. It has two main phases and waits for the team’s approval after each step:

- **Define:** Workspace Scan → (Codebase Analysis, only for existing code) → Requirements Analysis → (User Stories) → Delivery Planning → (Solution Design, Work Breakdown).
- **Deliver:** (Functional Design, Non-Functional Requirements, Infrastructure Design) → Implementation → Build and Verify.
- A third phase, **Operate**, is only a placeholder. Stages marked *conditional* are chosen by the AI depending on how clear and how big the request is; questions are answered with a letter (A–E, where E means “Other”); and optional add-ons (such as security essentials and property testing) can be toggled on or off.

**Suggested 90-minute plan**

| Minutes | AgentWorks step | What the team does | Commit |
|---------|-----------------|--------------------|--------|
| 0–15 | Workspace Scan, Requirements Analysis, Delivery Planning | Answer questions with one letter, pick **Lean**, turn add-ons off, skip optional steps | Define: requirements and plan |
| 15–25 | Solution / Functional Design (if proposed) | Check data model and API match the tech stack | Define: design |
| 25–70 | Implementation | Approve the plan and let Kiro build: store, cart, checkout, then admin | Build: <part> after each working part |
| 70–82 | Build and Verify | Run npm test, try the app against the success criteria | Test: <part> |
| 82–90 | – | Extras if time remains, SUBMISSION.md, push | Deploy: submission |

Prompts were suggested for each step, for example asking Kiro to use the Lean detail level, skip User Stories / Non-Functional Requirements / Infrastructure Design because the stack is fixed, build in a set order (project skeleton with the four npm commands, home, product page, cart, checkout, admin products, admin orders), write tests for shipping and stock together with their code, and finally check each success criterion and report which pass.

---

### Key Takeaways

#### Working with AI agents

- **Spec first, code second:** clear requirements, rules and success criteria let an AI agent build a lot in a short time.
- **Right-size the process:** with only 90 minutes, choose the *Lean* level, skip stages that add nothing (the stack is already fixed) and build in priority order – required features first, extras last.
- **Human stays in the loop:** the team answers questions and approves every stage, and audit.md records the decisions.

#### Engineering practice

- Write **tests together with the code** for the rules that can silently go wrong (shipping fee, stock).
- **Commit often** in meaningful steps (Define → Build → Test → Deploy); the history shows how the work progressed.
- Keep **one source of truth** (docs/, seed/) that the agent must not change, so results stay comparable.

#### Tools

- **Kiro Crew** lowers the barrier to creating software: non-programmers can build by chatting, with support for connecting sessions and switching accounts.
- **Kiro + AgentWorks** is aimed at developers who want a structured, documented workflow.

### Applying to Work

- Try AgentWorks (Define → Deliver) on a small feature in a personal or team project, and keep its agentworks-docs/ as project documentation.
- Write requirements with explicit **success criteria** and rules before asking any AI tool to code.
- Use the commit pattern Define / Build / Test / Deploy to keep history readable.

### Event Experience

#### Learning something new
- Seeing Kiro Crew build websites from plain conversation showed me how far AI tools have come for people with no programming background.

#### Hands-on practice
- The challenge turned the theory into a concrete task with a clock: read the requirements, set up Kiro and AgentWorks, and commit steadily as the work progresses.

#### Lessons learned
- Thorough preparation of tools, the working environment, and workflows lays the foundation for making the most of the time available during the challenge.
- Having a clear plan, setting priorities, and focusing on core features is more important than trying to complete every possible extra feature.

#### Some event photos
![Attending the event](/images/4-EventParticipated/4.2-Event2/attendees-photo.jpg)
![The speakers introducing Kiro](/images/4-EventParticipated/4.2-Event2/speakers-kiro-intro.jpg)
![Live demo of Kiro Crew](/images/4-EventParticipated/4.2-Event2/speakers-kiro-demo.jpg)
![Talk “Kiro & AI-DLC”](/images/4-EventParticipated/4.2-Event2/kiro-ai-dlc-talk.jpg)
![Organizers with participants during the challenge](/images/4-EventParticipated/4.2-Event2/organizers-with-participants.jpg)
![Group photo](/images/4-EventParticipated/4.2-Event2/group-photo.jpg)

> Overall, the event showed me two sides of AI-assisted development: an easy entry point for non-programmers (Kiro Crew) and a disciplined, document-driven workflow for developers (Kiro with AgentWorks).
