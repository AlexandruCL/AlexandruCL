# Hi, I'm Alexandru Cristea

Fourth-year Computer Science student at the **Politehnica University of Timișoara** (Faculty of Automation and Computers), focused on backend development, cloud deployment and CI/CD. I like shipping complete systems: designed, tested, deployed and documented.

- **Experience:** Summer Trainee at **Nokia** (Plane Integration Testing): TTCN-3 tests against simulated hardware, validated through CI/CD
- **Hackathons:** *Best Use of TigerData* at UniHack Timișoara with LAMPA
- **Looking for:** junior software developer roles and internships

[![Portfolio](https://img.shields.io/badge/Portfolio-laur--alexandru--cristea.tech-0A0A0A?style=flat&logo=googlechrome&logoColor=white)](https://laur-alexandru-cristea.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alexandru%20Cristea-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/laur-alexandru-cristea-24b867312)
[![Email](https://img.shields.io/badge/Email-alex.cristea.laur2004%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:alex.cristea.laur2004@gmail.com)

---

## Featured projects

### [FloorWars](https://github.com/AlexandruCL/FloorWars): campus territory game
Every stair climb verified by the phone's barometer and step detector earns points toward your faculty's claim on a real campus building.
- React Native (TypeScript) Android client with a native Kotlin sensor module and foreground service
- FastAPI + PostgreSQL/PostGIS backend with Alembic migrations, scoring, leaderboards, QR check-in and token refresh with reuse detection
- Deployed on a hardened Azure VM with Docker Compose, Caddy and Let's Encrypt; CI runs ruff, mypy and pytest and pushes images to GHCR

`TypeScript` `React Native` `Kotlin` `Python` `FastAPI` `PostGIS` `Docker` `Azure` `GitHub Actions`

### [LAMPA](https://github.com/AlexandruCL/Lampa): interactive night walk through Timișoara
Built in 48 hours by a team of four at UniHack; won **Best Use of TigerData**. Visitors talk to historic sites through voice personas, catch façade colours with the camera, and light up a shared live map of the city.
- Express API with Socket.IO for live updates; every interaction stored as an event in a TimescaleDB hypertable, with continuous aggregates driving each site's glow
- ElevenLabs voice agents and transcription; Auth0 roles and MFA for the curator console

`TypeScript` `Node.js` `Express` `Socket.IO` `TimescaleDB` `ElevenLabs` `Auth0`

### [Bot Pontaje](https://github.com/AlexandruCL/Timestamps-Bot) + Dashboard Phoenix: HR tooling for a Discord community
A Discord bot that tracks shift time for a police-department roster (clock-in/out panels, end-of-day confirmations, warnings, day/week reports, Google Sheets export), plus a web dashboard that takes over the HR panel.
- Bot: Python, discord.py, SQLite, async IO, with an encrypted web API
- [Dashboard Phoenix](https://github.com/AlexandruCL/Dashboard_Phoenix): Next.js + React, Discord OAuth2 login, role-based access, CSRF protection, deployed on Vercel

`Python` `discord.py` `Next.js` `TypeScript` `OAuth2` `Google Sheets API`

### [iTECify](https://github.com/AlexandruCL/iTEC_2026): collaborative coding platform
Real-time collaborative editor with secure code execution and an AI assistant, built for the iTEC 2026 competition.
- Fastify backend running user code in resource-limited Docker sandboxes, streaming output over WebSockets
- React + Monaco Editor frontend, Supabase auth, Gemini integration

`React` `Fastify` `Docker` `WebSockets` `Supabase`

### [Stock Exchange Simulation](https://github.com/AlexandruCL/Stock-Exchange-Project): concurrent systems
A multi-threaded exchange where trader threads trade on shared order books, plus intentionally broken variants that demonstrate data races, deadlock and livelock.

`Java 17` `Maven` `JUnit 5` `Concurrency`

### Other work
- **[LTE downlink scheduler](https://github.com/ionutT77/lte-dl-scheduler-omnetpp)**: OMNeT++ comparison of six MAC schedulers (Round Robin, Proportional Fair, etc.) on packet delay under load
- **[Water Quality IoT](https://github.com/patric1304/Water-quality-IOT-project)**: sensor data through AWS IoT Core and Lambda into a Django/PostgreSQL dashboard, with LSTM anomaly detection and SNS alerts
- **[Echoes](https://github.com/ionutT77/Echoes-Digital-Heritage-Trail)**: GPS-driven heritage trail PWA with Gemini narration in five languages and Supabase gamification
- **[alex-skills](https://github.com/AlexandruCL/alex-skills)**: my personal marketplace of AI coding-agent skills and plugins

---

## Tech stack

| Area | Tools |
|---|---|
| **Languages** | Python, Java, TypeScript/JavaScript, C, SQL, TTCN-3 |
| **Backend** | FastAPI, Django, Node.js (Express, Fastify), REST, WebSockets |
| **Frontend & mobile** | React, Next.js, React Native, Tailwind CSS |
| **Data** | PostgreSQL, PostGIS, TimescaleDB, SQLite, Supabase |
| **DevOps & cloud** | Docker, GitHub Actions, Azure, AWS, Vercel, Caddy, Linux |
| **Testing** | pytest, JUnit 5, end-to-end API checks |

---

## GitHub stats

![Alexandru's GitHub stats](https://github-readme-stats.vercel.app/api?username=AlexandruCL&show_icons=true&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=AlexandruCL&layout=compact&hide_border=true)
