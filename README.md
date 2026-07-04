<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Hey%2C+I'm+Abdullah+Hafeez+%F0%9F%91%8B;Full-Stack+%2B+Mobile+%2B+AI+Builder;I+ship+things+that+actually+work." alt="Typing SVG" />

<br/>

<p>
  I'm a final-year BS-IT student from Layyah, Pakistan — and I build obsessively.<br/>
  Web apps, mobile apps, AI tools, DevOps dashboards. If it can be coded, I'm probably mid-way through building it.<br/>
  interned at <strong>Musketeers Tech</strong> and shipping side projects every month.
</p>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](www.linkedin.com/in/abdullah-hafeez-15a935389)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gnoob3049@gmail.com)


</div>

---

## About Me

I started building because I was curious. I kept building because I couldn't stop.

Right now I'm in my 7th semester at the University of Layyah, working full-stack at Musketeers Tech, and maintaining a growing portfolio of deployed projects that span everything from real-time collaborative editors to AI-powered recruitment platforms to a full video streaming service. My background isn't just web — I've shipped Android apps, Flutter apps, RAG-based chatbots, and CNN models too.

I don't wait to feel "ready" before I build something. I open Cursor, describe what I want, and figure it out as I go. That's gotten me further faster than any course ever did.

- 🔭 Currently building: **CollabCode** — a real-time multiplayer code editor (Y.js + Monaco + Socket.io)
- 🌱 Going deep on: **System Design, WebSockets, HLS Video Streaming, LLM APIs**
- 🤝 Open to: **internships, freelance, open-source collaboration, anything interesting**
- 📍 Based in: **Layyah, Punjab, Pakistan**
- 📬 Reach me at: **gnoob3049@gmail.com**
- ⚡ Fun fact: I've built more projects than I've finished courses. No regrets.

---


## 🚀 Projects

> All projects below are live and actively being improved. I'm still adding features, fixing edges, and rethinking designs as I go. Nothing here is "finished" — that's intentional.

---

### ⚡ Full-Stack Web Applications

---

#### 🟦 [HireFlow](https://hire-flow-psi.vercel.app/) — AI-Powered Recruitment SaaS
> *`In active development — new AI features and Stripe billing being integrated`*

A two-sided recruitment marketplace where companies post jobs and AI does the heavy lifting. The platform automatically screens every applicant the moment they apply — it reads their resume, scores their fit against the job requirements, identifies skill gaps, generates a tailored interview question set, and ranks all applicants so recruiters don't waste time on mismatched candidates. Job seekers get an AI resume analyzer that tells them exactly what to fix before they apply.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Mongoose` `JWT` `bcryptjs` `Stripe` `Claude API` `Cloudinary` `Multer` `Nodemailer` `Tailwind CSS`

**Key features:** AI applicant scoring and ranking on every application · Kanban hiring pipeline per job (drag-and-drop) · AI-generated per-candidate interview questions · Resume vs. job description match analyzer · Cover letter generator · Interview slot scheduling · Stripe subscription billing (Free / Pro plans) · Company analytics dashboard · One-click email templates · Role-based access for companies and candidates

---

#### 📹 [VibeStream](https://vibe-watch-silk.vercel.app/) — Full Video Streaming Platform
> *`In active development — creator studio analytics and comment threading being built out`*

A complete video platform built from scratch. Videos are uploaded to Cloudinary which processes them into HLS adaptive bitrate streams — the player automatically switches between 360p, 720p, and 1080p based on the viewer's connection speed, just like YouTube. Social layer includes subscriptions, likes, comments, playlists, watch history, and a real-time notification system that pings you the moment a channel you follow uploads. Creators get a studio dashboard with analytics.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Socket.io` `Cloudinary (HLS)` `Video.js` `Chart.js` `JWT` `Google OAuth` `Nodemailer` `Tailwind CSS`

**Key features:** Adaptive HLS video streaming (auto quality switching) · Real-time subscription notifications via Socket.io · Creator studio with view count and watch time analytics · Playlists, watch history, liked videos · Recommendation engine (tag + category + subscription weighted) · Comment system with threading and likes · Google OAuth login

---

#### 🤝 [CollabCode](https://github.com/YOUR_GITHUB_USERNAME/collab-code) — Real-Time Collaborative Code Editor
> *`In active development — most technically complex project I've built`*

Think Google Docs, but for code. Multiple developers can edit the same file simultaneously with zero conflicts — every keystroke syncs to all connected users in real time using Y.js (a CRDT library, the same technology behind Figma and Notion's collaboration). Each user gets a live colored cursor. The editor is Monaco (the same engine that powers VS Code) with full syntax highlighting. Rooms support multiple files, live chat, and an AI assistant panel for inline code help.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Socket.io` `Y.js (CRDT)` `y-websocket` `Monaco Editor (@monaco-editor/react)` `Claude API` `JWT` `Tailwind CSS`

**Key features:** Conflict-free real-time multi-user editing via Y.js CRDT · Live cursor positions and user presence (color-coded per user) · Multi-file project support per room · In-browser code execution (JS and Python sandboxed) · AI assistant panel (explain / fix / optimize selected code) · Public and private rooms with invite codes · Live room chat

---

#### 🛍️ [ShopEasy](https://e-shop-ruby-five.vercel.app/) — Minimal E-Commerce Platform
> *`In active development — payment gateway and order management being added`*

A full-stack storefront built around a minimal, considered aesthetic. The admin panel handles product management (create, edit, delete, stock), and the shopping experience includes search, category filtering, cart management via React Context API, and order placement. Every product, every order, every user is stored and served through a RESTful API with full auth and role protection.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Mongoose` `JWT` `bcryptjs` `Context API` `Multer` `Tailwind CSS`

**Key features:** Product CRUD with admin dashboard · Shopping cart via React Context API (persisted in localStorage) · Category filtering and product search · Order placement and order history · Role-based access (user / admin) · Responsive product grid and detail pages

---

#### 📝 [BlogSpace](https://blog-space-flax.vercel.app/) — Spatial Publishing Platform
> *`In active development — comment threading and author analytics coming next`*

A blog platform built with an unusually distinctive design — dark, immersive, editorial. Posts render in Markdown. Authors can publish, edit, and manage their own work. Readers can explore by category, like posts, and leave comments. Uses Mongoose `.populate()` throughout for author-post-comment relational data. Role-based access separates readers, authors, and admins.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Mongoose` `React-Markdown` `JWT` `bcryptjs` `React Router` `Tailwind CSS`

**Key features:** Markdown post editor and renderer · Role-based access (reader / author / admin) · Comment system with author replies · Category tags and sorting (newest / most liked) · Author profile pages · Pagination with load-more · MongoDB relational data via `.populate()`

---

#### ✅ [TaskFlow](https://task-flow-three-plum.vercel.app/) — Neo-Brutalist Task Management Board
> *`In active development — recurring tasks and team sharing being built`*

A full-stack task manager with a deliberately bold, neo-brutalist visual style (thick borders, hard shadows, raw typography). Under the design, it's a complete CRUD application with JWT auth, per-user data isolation, priority levels, and status filtering. Every request goes through a protected REST API — the frontend only ever sees data that belongs to the logged-in user.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Mongoose` `JWT` `bcryptjs` `Tailwind CSS`

**Key features:** Full CRUD task management · JWT authentication with protected routes · Per-user data isolation · Priority levels (Low / Medium / High) with color badges · Status filtering (All / Active / Completed) · Responsive layout

---

#### 💬 [ChatNow](https://chatbot-gamma-lime-97.vercel.app/) — Real-Time Chat Application
> *`In active development — private DMs and message reactions coming soon`*

A real-time messaging application with a glassmorphic dark UI. Socket.io handles all messaging — messages appear instantly across all connected clients with no polling. Users see who's online, watch typing indicators appear in real time, and get unread message badges on rooms they haven't checked. The last 50 messages per room are loaded from MongoDB on join so there's always context.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Socket.io` `JWT` `bcryptjs` `Tailwind CSS`

**Key features:** Real-time messaging via Socket.io · Multiple public chat rooms · Live typing indicators · Online / offline user presence list · Unread message badge per room · Message history from MongoDB (last 50 on join) · Auto-scroll to latest message

---

### 🤖 AI-Powered Tools

---

#### 🎯 [InterviewAI](https://interview-ai-lemon-nine.vercel.app/) — AI Mock Interview Coach
> *`In active development — session comparison and weak spot detection being added`*

Paste a job description, pick a difficulty level, and the AI generates 10 tailored interview questions — 6 technical, 4 behavioral — calibrated to the specific role. Answer each one, and the AI evaluates your response: scores it from 1–10, gives direct feedback on what you said well and what you missed, then shows you what an ideal answer looks like. Session history lets you track improvement over time. Built this partly to prep for my own interviews.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Claude API` `JWT` `bcryptjs` `Chart.js` `Tailwind CSS`

**Key features:** AI question generation from any job description · Per-answer scoring (1–10) with detailed feedback · Ideal sample answer per question · Session history with average score tracking · Results page with radar chart (Chart.js) · Difficulty levels (Junior / Mid / Senior)

---

#### 🔍 [CodeReviewAI](https://code-review-ai-pi.vercel.app/) — AI Code Review Tool
> *`In active development — GitHub PR integration and team review mode being explored`*

Paste any code into a Monaco editor (VS Code's engine, running in the browser), select the language, add optional context, and the AI returns a structured expert review: an overall quality score, line-by-line issues flagged by severity (Critical / Warning / Suggestion) and category (Security / Performance / Readability / Best Practice), what the code does well, and a complete refactored version. Supports 11 languages.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `Monaco Editor` `Claude API` `JWT` `Tailwind CSS`

**Key features:** Monaco Editor with per-language syntax highlighting · AI quality score (1–10) with issue breakdown · Line-level severity tagging (Critical / Warning / Suggestion) · Security and performance issue detection · AI-refactored code output · Copy-to-clipboard and download review as PDF · Rate limiting (10 reviews/hour) · Guest mode (no login required to review)

---

### 🛠️ Developer Tools & Infrastructure

---

#### 👤 [DevProfile](https://dev-profile-phi.vercel.app/) — GitHub-Powered Developer Portfolio Network
> *`In active development — job board integration and endorsement notifications coming next`*

A platform where developers build a public portfolio page that pulls live data from the GitHub API — repos, stars, contribution graphs, language breakdown — and combines it with manually added skills, a bio, and a "looking for" status. Other developers can follow each other and endorse skills. Recruiters can search and filter by skill or availability. Every profile page is fully public and shareable without login.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `GitHub REST API` `Chart.js` `JWT` `bcryptjs` `Tailwind CSS`

**Key features:** Live GitHub stats (repos, stars, followers, top languages) · Language breakdown chart (Chart.js) · GitHub contribution heatmap · Skill endorsements (one per skill per user) · Follow / unfollow developers · Explore page with skill and availability filters · Fully public profile pages · "Looking for" badge (Job / Collaboration / Freelance)

---

#### 🔐 [AuthKit](https://authkit-pi.vercel.app/) — JWT Authentication Starter Kit
> *`In active development — Google OAuth and 2FA being added to the boilerplate`*

A production-ready authentication boilerplate I built to stop re-implementing auth from scratch in every project. Access tokens (15 min, in-memory) + refresh tokens (7 days, HTTP-only cookie) with silent background refresh. Full email verification flow. Forgot password with secure time-limited reset links. Role-based route protection. Rate limited login. The entire security surface is locked down so I can drop this into new projects and focus on the actual product.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB` `JWT (access + refresh)` `bcryptjs` `Nodemailer` `express-rate-limit` `helmet.js` `Tailwind CSS`

**Key features:** Access token (memory) + refresh token (HTTP-only cookie) architecture · Silent token refresh · Email verification before login · Forgot password with expiring reset link · Role-based access control (user / admin) · Rate-limited login (5 attempts / 15 min) · Security headers via helmet.js · "Remember Me" session extension

---

#### 📡 [CommandCenter](https://command-center-inky-mu.vercel.app/) — Real-Time APM & DevOps Dashboard
> *`In active development — multi-server support and custom alert channels being built`*

Add 3 lines of code to any Node.js app and CommandCenter starts monitoring it in real time. The agent SDK automatically intercepts all Express requests (measuring response times and counting errors), collects CPU and memory stats every 5 seconds via the Node.js `os` module, and streams everything to CommandCenter. The dashboard shows live sliding-window charts for requests/min, response time percentiles, error rate, and resource usage — all updating without a page refresh. Alerts fire via email when thresholds are breached.

**Stack:** `React.js` `Node.js` `Express.js` `MongoDB (time-series)` `Socket.io` `Chart.js` `JWT` `Nodemailer` `Tailwind CSS`

**Key features:** 3-line agent SDK (drop into any Node.js/Express app) · Real-time streaming charts (CPU, memory, requests, errors, response time) · Live log stream with severity filtering and search · Configurable alert rules with email notifications · Incident tracking and auto-resolution · Deployment history with chart annotations · Top endpoints table by traffic and error rate · Project health status badges (Healthy / Degraded / Down)

---

## 🛠️ What I Work With

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Backend & APIs**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Database**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

**Mobile**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)

**AI / ML**

![RAG](https://img.shields.io/badge/RAG-FF6F00?style=flat-square&logo=openai&logoColor=white)
![CNN](https://img.shields.io/badge/CNN-FF6F00?style=flat-square&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-CC785C?style=flat-square&logo=anthropic&logoColor=white)

**Tools & Environment**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-CC785C?style=flat-square&logo=anthropic&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

---

## 🤝 Let's Connect

I'm always open to interesting conversations — whether that's a job opportunity, a project to collaborate on, feedback on something I've built, or just talking shop about tech.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](www.linkedin.com/in/abdullah-hafeez-15a935389)
[![Email](https://img.shields.io/badge/Email-Say_Hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gnoob3049@gmail.com)

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=YOUR_GITHUB_USERNAME&label=Profile+Views&color=58a6ff&style=flat-square" />

</div>

---

<div align="center">
  <sub>Built in Layyah. Shipped worldwide. Always working on something.</sub>
</div>
