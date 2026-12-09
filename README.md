<div align="center">

# Hi, I'm Amar 👋

**Automation · Data Pipelines · AI Tools**

I connect crawlers, messaging platforms, LLMs and databases into automation that runs on its own, usually without a custom backend. Most of it is n8n workflows, small Python jobs on GitHub Actions, and static sites on GitHub Pages.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdul-malik-amrulloh-bb4ba7a7/)

</div>

---

### 🔭 Projects

**[Codavibe Jobs](https://serdadoe.github.io/codavibe-jobs/)**: a job board for paid AI training and AI trainer work, in English and Bahasa Indonesia, built from listings on several platforms. Crawler: [ai-jobs-crawler](https://github.com/serdadoe/ai-jobs-crawler)

- A Python + Crawlee crawler runs on GitHub Actions. Platforms are split into 8 groups and one group is crawled each hour, so every platform is checked 3 times a day. It reads public JSON APIs, sitemaps and schema.org `JobPosting` data, and gives up quickly on sites that refuse cloud servers
- An n8n webhook upserts the jobs into Supabase (Postgres) and closes roles that stop appearing
- Gemini Flash Lite rewrites each new or changed posting into the same sections (summary, responsibilities, requirements, pay, location, hiring steps), so listings from different platforms are laid out the same way
- Country and region limits are read from each job's location, and visitors can filter for roles open to their country
- A CV check compares an uploaded PDF CV with any job. The CV is read in the visitor's own browser (PDF.js, plus PaddleOCR in WebAssembly for scanned files), only the text goes to an n8n + Gemini workflow, and the CV itself is not stored

**[Telegram RAG Bot](https://github.com/serdadoe/telegram-rag-bot)**: a Telegram group assistant that turns a group's own chat history into a searchable knowledge base and answers questions about it.

- Retrieval-augmented `/ask` combining **vector search + keyword search (Reciprocal Rank Fusion) + reply-thread graph traversal**, so answers pull in the full conversational context, not just the closest single message
- Ingests text, images, PDFs and office documents automatically. Gemini vision handles OCR and image descriptions, and everything is embedded into Postgres + pgvector
- Auto-detects job postings from shared links and reposts them as structured alerts
- Classifies and tracks payment/payout proof screenshots, and makes new members pass a captcha before they can post
- Built entirely as **n8n** workflows, no custom server

**[CodaQuiz](https://serdadoe.github.io/codaquiz/)**: short quizzes (in Indonesian) for practising how to check AI responses. Repo: [codaquiz](https://github.com/serdadoe/codaquiz)

- Each question shows a prompt and an AI response with mistakes in it. You tap the parts that are wrong and write why
- Mistakes are grouped into five types (fact, criteria, prompt rules, calculation, source), with a breakdown and tips by type on the result screen
- Static HTML on GitHub Pages. Supabase database functions hand out one answer key at a time and score results on the server, and each quiz has its own leaderboard

---

### 🛠️ Skills & Stack

**Automation / Orchestration**
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Crawling / Code**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Crawlee](https://img.shields.io/badge/Crawlee-1E1E1E?style=flat)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**AI / LLM**
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Retrieval--Augmented_Generation-4B8BBE?style=flat)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-in--browser_(WASM)-0062B0?style=flat)

**Data**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)

**Web / Integrations**
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat&logo=githubpages&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat&logo=telegram&logoColor=white)

---

<div align="center">

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/abdul-malik-amrulloh-bb4ba7a7/)

![Profile views](https://komarev.com/ghpvc/?username=serdadoe&color=blueviolet&style=flat)

</div>
