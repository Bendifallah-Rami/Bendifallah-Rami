<h1 align="center">Hi, I'm Rami Bendifallah</h1>

<p align="center">
  <b>Software Engineering student @ ESI Algiers · Full-Stack & Backend Developer</b><br/>
  I build backend systems, full-stack web apps and NLP / AI services.
</p>

<p align="center">
  <a href="https://bendifallah-rami.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/bendifallah-rami-145a432b9/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:nr_bendifallah@esi.dz"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## <img src="https://api.iconify.design/lucide/user.svg?color=%237aa2f7" width="22" align="top"/> About me

- **4th-year student** at **ESI Algiers** (École nationale Supérieure d'Informatique), majoring in **Software Engineering (SIL)**
- **Former Webmaster** of the **CSE Club** (Club Scientifique de l'ESI), where I built and maintained many full-stack apps for the club, including the official website [cse.club](https://cse.club/)
- I'm most at home on the **backend**: REST APIs, auth, databases, and system design (Express, NestJS, FastAPI)
- I work on **NLP**: I built a medical translation microservice with NLLB-200 that translates medical text and structured JSON without breaking codes, dosages or dates
- I like building **tools developers actually use**. My CLI `envsync` is published on npm
- Hackathon builder: **DevFest Algiers 2026** (Resilient Hospital Infrastructure track)
- Based in **Algeria**

```js
const rami = {
  school: "ESI Algiers, 4th year, Software Engineering",
  previously: "Webmaster @ CSE Club",
  backend: ["Node.js", "Express", "NestJS", "FastAPI", "PostgreSQL", "Prisma", "Sequelize"],
  frontend: ["React", "Next.js", "TypeScript", "Tailwind CSS"],
  ai: ["NLP", "Hugging Face Transformers", "PyTorch", "OCR", "LangGraph"],
  exploring: ["Distributed systems", "Computer vision", "LLM agents"],
};
```

---

## <img src="https://api.iconify.design/lucide/globe.svg?color=%237aa2f7" width="22" align="top"/> Web work at CSE Club

As Webmaster of the [**Club Scientifique de l'ESI**](https://cse.club/), one of the biggest student tech clubs in Algeria, I built and maintained many full-stack apps for the club, its events and its members.

<p>
  <a href="https://cse.club/"><img src="https://img.shields.io/badge/Example-cse.club-1a1b26?style=for-the-badge&logo=googlechrome&logoColor=white" alt="cse.club"/></a>
</p>

---

## <img src="https://api.iconify.design/lucide/folder-git-2.svg?color=%237aa2f7" width="22" align="top"/> Featured projects

### <img src="https://api.iconify.design/lucide/brain.svg?color=%237aa2f7" width="22" align="top"/> NLP & AI

| Project | What it is | Stack |
|---|---|---|
| [**MedTranslate Service**](https://github.com/AnesHannachi/medtranslate-service-NLP) | Team project: NLP microservice for medical translation. It translates plain text, nested JSON and medical profiles from QR codes while keeping ICD-10 codes, dosages and dates intact, and uses a medical glossary with fuzzy matching and language detection | Python, FastAPI, NLLB-200, Transformers, PyTorch |
| [**Medical Extraction Service**](https://github.com/Bendifallah-Rami/medical-extraction-service) | The first stage of the same pipeline: extracts structured content from medical documents (scans, PDFs, photos) via OCR, keeping the nested JSON structure for translation | Python, FastAPI, Tesseract, TrOCR, PyMuPDF |
| [**Refactoring Swarm**](https://github.com/Bendifallah-Rami/refactoring-swarm-equipe-19) | Team project: a multi-agent LLM system that analyses and refactors Python code automatically | Python, LangGraph, LangChain |
| [**Goku Instant Transmission**](https://github.com/Bendifallah-Rami/goku-instant-transmission) | Put two fingers on your forehead and vanish from your webcam in Zoom/Meet/Teams. It uses gesture detection and person segmentation and streams to a virtual camera, and a ninja hand sign spawns clones of you | Python, MediaPipe, OpenCV, pyvirtualcam |

### <img src="https://api.iconify.design/lucide/server.svg?color=%237aa2f7" width="22" align="top"/> Backend, systems & tools

| Project | What it is | Stack |
|---|---|---|
| [**Nabd (نبض)**](https://github.com/Bendifallah-Rami/devfest26-nabd) | DevFest Algiers 2026 team project: an offline-first hospital system. Departments keep working without the network, and hospitals share patient records peer-to-peer with no central server and a shared audit ledger | Python, FastAPI, Raft consensus, cryptography, Docker |
| [**GymPro: GYM Management System**](https://github.com/Bendifallah-Rami/GYM-back) | Full gym-management backend: memberships, Google OAuth + JWT auth, QR-code check-in, email notifications, rate limiting, deployed on Render | Node.js, Express, PostgreSQL, Sequelize, Passport |
| [**ESI Flow**](https://github.com/Bendifallah-Rami/esi_flow_back) | Team platform for managing equipment and maintenance interventions at ESI ([front](https://github.com/Bendifallah-Rami/esi_flow_front) · [back](https://github.com/Bendifallah-Rami/esi_flow_back)) | Next.js, Express, PostgreSQL |
| [**envsync**](https://github.com/Bendifallah-Rami/envsync) | CLI that catches `.env` / `.env.example` drift before it breaks onboarding: diff, sync, and CI-gate your env vars. `npm i -g @ramimid/envsync` | TypeScript, Node.js, Commander |

### <img src="https://api.iconify.design/lucide/layout-template.svg?color=%237aa2f7" width="22" align="top"/> Full-stack apps

| Project | What it is | Stack |
|---|---|---|
| [**Typing Tower Defense**](https://github.com/Bendifallah-Rami/Typing-Tower-Defense) | Real-time typing game: words attack your base and you type them to destroy them. Difficulty adapts to your WPM, and the game has auth, match history and a leaderboard | React, TypeScript, Vite, NestJS, Prisma |
| [**Food Delivery**](https://github.com/Bendifallah-Rami/food-delivery) | Restaurant & delivery platform with orders, reviews, stock and staff management ([back](https://github.com/Bendifallah-Rami/food-delivery-back)) | Next.js, Tailwind, Express |
| [**Portfolio v2**](https://github.com/Bendifallah-Rami/rami-portfolio-v2) | My personal portfolio ([live](https://bendifallah-rami.vercel.app/)) | Next.js, Tailwind |

<details>
<summary><b>More: learning projects & CS fundamentals</b></summary>

- [URL-shortener](https://github.com/Bendifallah-Rami/URL-shortener): URL shortener with FastAPI
- [real-time-chat](https://github.com/Bendifallah-Rami/real-time-chat): learning WebSockets with a minimal chat
- [Quiz-App-back](https://github.com/Bendifallah-Rami/Quiz-App-back): Express API for a quiz app
- [Nest-js-learning](https://github.com/Bendifallah-Rami/Nest-js-learning): getting started with NestJS
- [blog-app](https://github.com/Bendifallah-Rami/blog-app): full-stack CRUD blog with EJS
- [Hospital_Management](https://github.com/Bendifallah-Rami/Hospital_Management): patient management in C with queues, priority queues and linked lists
- [trees-traversels](https://github.com/Bendifallah-Rami/trees-traversels): two new tree traversals (branch-by-branch, leaf-by-leaf) in C

</details>

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%237aa2f7" width="22" align="top"/> Tech stack

**Languages**
<p>
  <img src="https://skillicons.dev/icons?i=js,ts,python,java,c,html,css" alt="Languages"/>
</p>

**Backend & databases**
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,nestjs,fastapi,prisma,postgres,mongodb,sqlite" alt="Backend"/>
</p>

**AI & NLP**
<p>
  <img src="https://skillicons.dev/icons?i=pytorch,opencv" alt="AI"/><br/>
  <sub>+ Hugging Face Transformers (NLLB-200, TrOCR), LangChain / LangGraph, Tesseract OCR</sub>
</p>

**Frontend**
<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind" alt="Frontend"/>
</p>

**Tools & DevOps**
<p>
  <img src="https://skillicons.dev/icons?i=git,github,docker,linux,postman,vercel,vscode,figma" alt="Tools"/>
</p>

---

## <img src="https://api.iconify.design/lucide/chart-column.svg?color=%237aa2f7" width="22" align="top"/> GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats-sigma-five.vercel.app/api?username=Bendifallah-Rami&show_icons=true&theme=tokyonight&count_private=true&hide_border=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats-gamma-eosin-50.vercel.app/api/top-langs/?username=Bendifallah-Rami&layout=compact&theme=tokyonight&langs_count=8&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Bendifallah-Rami&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

---

## <img src="https://api.iconify.design/lucide/target.svg?color=%237aa2f7" width="22" align="top"/> What I'm focused on now

- Going deeper into **backend architecture**: microservices, distributed systems, consensus
- Building practical **NLP** and AI services: machine translation, OCR, LLM agents
- Shipping and maintaining **open-source developer tools**
- Open to **internships and collaboration** in backend / full-stack engineering

---

<p align="center">
  <i>"Start simple, build consistently, and let every project be a stepping stone to the next level."</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Bendifallah-Rami&label=Profile%20views&color=7aa2f7&style=flat" alt="Profile views"/>
</p>
