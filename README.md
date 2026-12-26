![Shaik Hafijulrehaman — Software engineering, applied AI and web development](banner.png)

I build web apps that help people make decisions. In **KisanAI**, that means explaining what a crop photo can tell a farmer. In **Prep Study Lab**, it means showing students which questions to practice next.

**Open to software engineering and AI/ML internships** · [Connect on LinkedIn](https://www.linkedin.com/in/shaik-hafijulrehaman-b78793358)

## Selected projects

### KisanAI
[Live demo](https://kisan-ai-lac-one.vercel.app/) · [Source](https://github.com/shaikhafijulrehaman-ops/KisanAi) · [Model card](https://github.com/shaikhafijulrehaman-ops/KisanAi/blob/main/model/model-card.md)

A farming assistant that checks image quality before analyzing a crop photo. The vision pipeline runs a MobileNetV3 model in the browser. The app also brings weather and soil information into farm planning.

**React · TypeScript · ONNX Runtime Web · Supabase**

<details>
<summary>View KisanAI and run locally</summary>

![KisanAI home page with farm planning and crop check options](kisan-ai-lac-one.jpg)

Clone the source and run `npm ci` in the repository root. Copy `.env.example` to `.env`, configure your own Supabase project and server API keys, then run `npm run dev`. See `supabase/migrations` for database changes.

</details>

### Prep Study Lab
[Live demo](https://prep-study-lab.vercel.app/) · [Source](https://github.com/shaikhafijulrehaman-ops/prep-study-lab) · [PDF parser](https://github.com/shaikhafijulrehaman-ops/prep-study-lab/blob/main/src/lib/pdfParser.ts)

An NPTEL study tool that turns PDF questions into timed exams or practice sessions. Students can review the extracted questions, resume a test and retry only the questions they missed.

**React · TypeScript · PDF.js · Supabase**

<details>
<summary>View Prep Study Lab and run locally</summary>

![Prep Study Lab with options to start practicing or browse tests](prep-study-lab.jpg)

Clone the source and run `npm ci`. Copy `.env.example` to `.env.local`, set your Supabase URL and anon key, apply `supabase/schema.sql` to a new development database and run `npm run dev`. Vision extraction requires separate Edge Function configuration.

</details>

### Student Grievance Portal
[Live demo](https://complaint-portal-henna.vercel.app/) · [Source](https://github.com/shaikhafijulrehaman-ops/complaint-portal) · [Database schema](https://github.com/shaikhafijulrehaman-ops/complaint-portal/blob/main/schema.sql)

Students can file a grievance and check its status from the same portal. Administrators can filter submissions by status and update a case as it progresses.

**JavaScript · HTML · CSS · Supabase**

<details>
<summary>View the portal and run locally</summary>

![Student Grievance Portal with filing and tracking options](complaint-portal-henna.jpg)

For the root web app, clone the source and run `python -m http.server 8000 --bind 127.0.0.1` from the repository root. Open `localhost:8000`. For database features, use a separate test project with `schema.sql` and configure `js/supabase.js` with its public client settings. Use fictional records for testing.

</details>

### Indian Recipe Finder
[Source](https://github.com/shaikhafijulrehaman-ops/indianreciepefinder) · JavaScript, HTML and CSS

Choose ingredients you have at home and filter 23 recipes by region. Follow cooking steps in English or Telugu with a timer for each step. Changing the serving count recalculates the quantities.

<details>
<summary>See tomato chutney for four in Telugu</summary>

![Telugu recipe for tomato chutney with quantities scaled from two to four servings](recipe.jpg)

Clone the repository and open `index.html` in a browser. Enter `tomato`, choose all states and open tomato chutney. Change the serving count from two to four to see three tomatoes become six.

</details>

### More engineering work

- [Worthyly](https://github.com/shaikhafijulrehaman-ops/Worthyly) — A Python product comparison engine that weights buyer priorities and explains trade-offs between options.
- [Academic management system](https://github.com/shaikhafijulrehaman-ops/-AIML-Department-Student-Academic-Management-System) — Bulk marks entry and semester tracking, with tests for student access and academic record consistency.
- [EvidenceChain](https://github.com/shaikhafijulrehaman-ops/Evidencechain-by-blockchain) — A TypeScript project that uses file hashes, IPFS and an Algorand registry to verify digital evidence.

## About me

I’m based in Vijayawada, Andhra Pradesh, India. I’m pursuing a **B.Tech in Artificial Intelligence and Machine Learning** at DVR & Dr. HS MIC College of Technology (2024–2028). My CGPA is **8.76/10**.

- **Development** — Python, React.js, AI-powered web development
- **Data** — Supabase, MongoDB, foundational MySQL
- **Design and collaboration** — Figma, UI/UX design, Git, GitHub

### Internships

- **Prodigy InfoTech** — Web development
- **EduSkills Academy** — Professional UI/UX design and web prototyping, 8 weeks
- **CodSoft** — UI/UX design

### Certifications and coursework

- Oracle Agentic AI Certified Foundations Associate
- IBM SkillsBuild — Build an AI Agent
- MongoDB Basics for Students
- SAP Learning — Introducing Joule Studio

## GitHub activity

![GitHub contribution calendar for the year ending 26 December 2026, showing 448 contributions](activity.png)

[Current contribution graph](https://github.com/shaikhafijulrehaman-ops#js-contribution-activity-description) · [All repositories](https://github.com/shaikhafijulrehaman-ops?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/shaik-hafijulrehaman-b78793358)



