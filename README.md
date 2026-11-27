# Hi, I'm Michael Mwanza 👋

### Fullstack Engineer | Laravel, React & TypeScript | AI features on real business data

I'm a fullstack engineer with 3+ years of experience shipping production applications for paying clients in Zimbabwe and the SADC region. I build Laravel and React products, deploy them on Linux with Docker and Nginx, and add practical AI: assistants that answer from a business's own data instead of guessing.

**Open to remote roles** (comfortable with European and US-overlap hours, based in Harare, UTC+2) and select contracts.

- 🚀 **Primary stack:** PHP / Laravel, Inertia.js, React, TypeScript, Next.js
- 🤖 **AI:** RAG assistants over live databases (Gemini, GPT, Grok), multimodal vision, semantic search
- ⚙️ **Infrastructure:** Docker, Nginx, Linux VPS deployments, GitHub Actions CI/CD

---

## 🛠️ Technical Ecosystem

| Category              | Technologies & Tools                                                   |
| :-------------------- | :--------------------------------------------------------------------- |
| **Languages**         | PHP, TypeScript, JavaScript (ES6+), Python, SQL, HTML5, CSS3           |
| **Frameworks**        | Laravel, React, Inertia.js, Next.js, Express.js                        |
| **AI & Automation**   | RAG, LLM integration, prompt engineering, Gemini, Grok, Chatbase, multimodal vision |
| **Real-Time & Media** | WebSockets (Laravel Reverb / Echo), WebRTC                             |
| **Payments**          | PayNow, M-Pesa integration, async webhooks, idempotent order state     |
| **DevOps & Infra**    | Linux (Ubuntu), Docker, Docker Compose, Nginx, Git, GitHub Actions, AWS, Vercel |
| **Databases & ORM**   | PostgreSQL, MySQL, Redis, Prisma ORM                                   |

---

## 📂 Client & Product Work

### 🏗️ Aligned Surveyors Project Management Platform (client, live)

- **Live:** [alignedsurveyors.co.zw](https://alignedsurveyors.co.zw/)
- **Code:** [github.com/Mikelesnr/aligned-surveyors](https://github.com/Mikelesnr/aligned-surveyors)
- **Stack:** Laravel, Inertia.js, React, JavaScript, Tailwind CSS, WebSockets, WebRTC, Gemini API
- **What it does:** An internal project management and collaboration system for a surveying company, built with Laravel from the start. It includes real-time group chat over WebSockets, peer-to-peer video calls with WebRTC, and a database-aware Gemini assistant that reads project records to give analytics and support without page reloads.

### 🌿 PHDS Platform (client, pre-production / staging)

- **Staging / Test:** [phds-site.onrender.com](https://phds-site.onrender.com/)
- **Code:** [github.com/Mikelesnr/phds-site](https://github.com/Mikelesnr/phds-site)
- **Stack:** Laravel, React, Inertia, TypeScript, Reverb, M-Pesa, Gemini RAG, Docker on Render
- **What it does:** An organisation platform built to publish content, run campaigns, take mobile-money payments, and let staff collaborate securely with low server load and hosting costs. Features include a CMS with blogs that can be linked to campaigns, externally hosted blog images and videos to keep server load and cost low, M-Pesa payments, a RAG chatbot that answers from site content, and real-time chat with end-to-end encryption. Blog publishing and payments are idempotent, access is role-based, and deployment is managed via Docker.

### 🧾 Mom & Pop POS (my own SaaS, pre-launch)

- **Live:** [mompop.online](https://mompop.online)
- **Code:** [github.com/Mikelesnr/mom-popPOS](https://github.com/Mikelesnr/mom-popPOS)
- **Stack:** Laravel, React, Inertia.js, IndexedDB (`Dexie.js`), WebRTC (STUN/TURN), Redis
- **What it does:** A multi-tenant, offline-first point-of-sale PWA for shops, bars and restaurants, responsive for mobile and whatever hardware users have, with no single point of failure like one machine acting as the server—all devices have equal access to data. Requires internet to log in, then allows sales offline using IndexedDB, with a background sync at regular intervals plus a manual sync button to the server. WebRTC with STUN and TURN servers syncs IndexedDB in real time across devices running the app on the same Wi-Fi, lets staff log out and log into any device while still seeing their unsynced table on the same physical Wi-Fi, and routes kitchen and bar printing over WebRTC (each device can have its own printer, with kitchen devices printing kitchen service slips and bar devices printing bar slips). The server acts as a data relay using Redis for caching, pushing payloads so they can be streamed into the database while clients get instant success messages; it is idempotent with UUIDs created on the frontend to check if orders and tables exist in the database so stock is not deducted twice. Only closed tables sync to the backend so table state does not have to be managed on the back, while managers can view and manage live tables from any machine in the shop. Includes cash-up split by payment type with an X slip for all staff and a Z slip for the whole shop, handles unpaid bills recorded on cash-up, lets managers defer unpaid tables so they can do cash-up with deferred bills kept in the database until closed by managers when the customer pays, includes wastage (such as wasting a flat beer) counted in Cost of Sales and shown on the audit page, provides an audit page showing shortages and staff on duty when stock went missing, and displays a Cost of Sales percentage graph over a period with two lines: Cost of Sales before stock count and Cost of Sales after stock count.

### 🏨 Summit Guesthouse (client, live, rebuilt)

- **Live:** [summitguesthouse.org](https://www.summitguesthouse.org)
- **Code:** [github.com/Mikelesnr/summit-guesthouse-v2](https://github.com/Mikelesnr/summit-guesthouse-v2)
- **Stack:** Laravel, Inertia.js, React, TypeScript, PayNow, RAG chatbot
- **What it is:** Moved a walk-in and Facebook-based business to a 24/7 online storefront. Rebuilt from Next.js to Laravel, React and Inertia with automated multi-room cart bookings, PayNow payments (secure initiation, async webhook confirmation, idempotent order state), two-way Booking.com iCal sync, and a RAG chatbot.

### 🔧 Zamsam Engineering (client, live, rebuilt)

- **Live:** [zamsam.org](https://zamsam.org/)
- **Code:** [github.com/Mikelesnr/zamsam-v2](https://github.com/Mikelesnr/zamsam-v2)
- **Stack:** Laravel, Inertia.js, React, TypeScript, RAG chatbot, WhatsApp automation
- **What it does:** A platform for an engineering company with no customer service department. Upgraded from a static Next.js site to Laravel, React and Inertia with a RAG chatbot that qualifies inbound visitors and routes high-intent leads to WhatsApp to book appointments.

---

## 🤖 AI Projects

### 🛍️ Handcrafted Haven, AI Marketplace (university collaboration, extended)

- **Storefront:** [handcrafted-haven-pied.vercel.app](https://handcrafted-haven-pied.vercel.app/)
- **API:** [handcrafted-haven.onrender.com](https://handcrafted-haven.onrender.com)
- **Code:** [github.com/Mikelesnr/handcrafted-haven](https://github.com/Mikelesnr/handcrafted-haven)
- **Stack:** Next.js (App Router), TypeScript, Tailwind CSS v4, Node.js (Express), PostgreSQL, Prisma, Swagger UI, Gemini
- **What it is:** A decoupled artisan marketplace originating from a university team project and extended post-graduation. Features a Gemini-powered RAG assistant, **Haven Guide**, that answers questions from the live product database with anti-hallucination guardrails and intelligent fallback suggestions for out-of-stock items.

### 📷 Pokédex AI (hobby project, multimodal vision)

- **Live:** [pokedex-version-2.netlify.app](https://pokedex-version-2.netlify.app/)
- **Code:** [github.com/Mikelesnr/my-pokedex](https://github.com/Mikelesnr/my-pokedex)
- **Stack:** Gemini Vision, PokéAPI, voice input and output, NextJs, Supabase, Prisma
- **What it does:** A testbed for multimodal AI. Point a camera at a Pokémon and Gemini Vision identifies it, returning stats, types, and evolution data by voice. Utilizes a self-augmenting local cache to serve repeat identifications without extra model calls.

---

## 🌐 Portfolio & Team Work

- **[michaelmwanza.site](https://michaelmwanza.site/)** is a Laravel, Inertia, React and JavaScript portfolio featuring a custom CMS for managing skills and projects, live previews, and a Grok database-backed assistant.
- **TroupeChat** (Oct to Nov 2025) was a team project in C#, Blazor and SignalR focused on real-time messaging engines. [Live](https://troupechat.azurewebsites.net/chats/919f799a-99e5-4868-ba51-4d1f824455cc) | [Source](https://github.com/ElRodFe/CSE325-Team12-Project)

---

## ⚙️ How I Work

- Linux and Ubuntu daily driver, with Nginx reverse proxy setups
- Docker and Docker Compose for services and isolated databases
- Git and GitHub-driven workflows with automated deployment via GitHub Actions

---

## 📫 Let's Connect

I'm looking for a remote fullstack or SAP/ABAP-focused development role, and I'm open to select contracts.

- 🌐 **Portfolio:** [michaelmwanza.site](https://michaelmwanza.site/)
- 💼 **LinkedIn:** [Michael Mwanza](https://www.linkedin.com/in/michael-mwanza-n)
- 📧 **Email:** michael@michaelmwanza.site