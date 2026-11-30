<div align="center">

# Abdullah Mohammed Hazeq

**Full stack developer and AI engineer. Founder of ZEQLAR. Open to new roles in tech.**

United Arab Emirates · Own UAE visa, no sponsorship needed · Available now

**Hiring?** [Start with the two-minute tour](#for-employers).

[![Portfolio](https://img.shields.io/badge/Portfolio-ahazeq.vercel.app-00826A?style=for-the-badge&labelColor=0A0E14)](https://ahazeq.vercel.app)
[![ZEQLAR](https://img.shields.io/badge/ZEQLAR-zeqlar.com-E8A94E?style=for-the-badge&labelColor=0A0E14)](https://zeqlar.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/abdullahmhazeq)
[![Email](https://img.shields.io/badge/Email-E12717?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ahazeq.mena@gmail.com)

</div>

---

## Hi, I'm Abdullah

Most people call me Hazeq. I'm 21, I live in the UAE, and I run a small technology company called ZEQLAR while I look for my next role on a team.

I started ZEQLAR because businesses around me needed software and I knew how to build it. Running it has taught me more than anything else I've done. I learned to listen properly before writing any code, to design interfaces people enjoy using, and to stand behind the work after it ships. I design every screen myself now, and every client gets that same care, whether I'm building them a product, a website or the content that goes on it.

I also know how much I still have to learn. The quickest way I know to grow is to work beside people who are better than me, so I'm looking for a full-time role in AI engineering, full stack development, or anywhere a client meets the technology. ZEQLAR keeps running alongside, and everything I learn on a team makes it better too.

I won't pretend to be the most experienced person you'll interview. What I can promise is that I'll learn your stack quickly, adapt to whatever the work needs, and work as hard as anyone you've ever hired. Ask anyone I've worked with.

## For employers

If you're deciding whether to interview me, this is the two-minute tour. Every link opens the code or the live product.

![The Wajib line in 46 seconds: a company's facts are typed into Wajib and corrected, the DocBench results appear as a chart, and a Preflight run ends with three valid invoices](demo/wajib-line.gif)

The Wajib line in 46 seconds, with captions and no sound. [Download the full-quality video](https://github.com/KiritoH4Z3/KiritoH4Z3/raw/main/demo/wajib-line.mp4) (MP4, 2 MB).

### The Wajib line

Wajib (واجب) is Arabic for obligation. A small business in the UAE answers to several authorities at once, each with its own deadlines and its own fines, and from 2027 its invoices must also be issued in a new electronic format. Wajib is my attempt to take that load off an owner's desk. It is three projects, each built on what the last one taught me.

| Project | The question it answers | What I built |
| --- | --- | --- |
| **[Wajib](https://github.com/KiritoH4Z3/wajib)** | What does my business owe, and when? | A working prototype of a compliance dashboard. Its rules engine works out every deadline (Corporate Tax, VAT, trade licence, payroll, visas) from a company's basic facts. 7 versioned rules, each citing its source, covered by 23 tests |
| **[Wajib DocBench](https://github.com/KiritoH4Z3/wajib-docbench)** | Which AI model should read the documents, and can they stay on the business's own machine? | A benchmark of two UAE-built open models on a laptop GPU against Gemini, across 60 synthetic documents in Arabic and English. On English the local model scored 0.98 to Gemini's 1.00. On Arabic no model reached my target, and for the two stronger models most of the misses traced back to OCR |
| **[Wajib Preflight](https://github.com/KiritoH4Z3/wajib-preflight)** | Will my invoices pass the 2027 e-invoicing format? | LangGraph agents read each invoice and suggest values, tested code decides what gets written, and a person confirms what the page can't settle. Across 97 evaluation cases it wrote no invalid file and no value without a source. It takes digital files only, because DocBench showed me OCR wasn't ready. The AWS stack is written in CDK and tested on emulators so far |

One rule runs through all three: the AI reads and suggests, tested code makes the decision, and a person confirms what code can't check. The numbers in DocBench can be reproduced from the repository with one command and no API key.

> **A note on Wajib Preflight (30 November 2026):** I've made the Preflight repository private because of major issues with its design. While discussing Preflight in an interview, I realised it was an oversight on my part: to work properly, the project needs far more than the four or five nodes it has now. I'd rather fix that before anyone uses it for their own project. The repository will be public again once the design changes are made.

### Where to look, by role

| If you're hiring for | Open these | What you'll find |
| --- | --- | --- |
| AI engineering | [Wajib Preflight](https://github.com/KiritoH4Z3/wajib-preflight), [Wajib DocBench](https://github.com/KiritoH4Z3/wajib-docbench), [Ask Hana](https://github.com/KiritoH4Z3/ask-hana) | Agents that keep a person in the loop, evaluations with published numbers, and a RAG chatbot that cites its sources and declines when its documents are silent |
| Full stack development | [QuickQuote](https://quickquote-qq.vercel.app), [Wajib](https://github.com/KiritoH4Z3/wajib), [Signal](https://github.com/KiritoH4Z3/signal-ai-parser) | A live product that turns a customer request into a VAT-compliant PDF quote, a dashboard built around a tested rules engine, and a Next.js app with 171 tests |
| Client-facing work | [msytca.ae](https://msytca.ae), [eventimesports.ae](https://eventimesports.ae), [zeqlar.com](https://zeqlar.com) | Three live sites, two of them for paying clients. The outreach pipeline I sold across the GCC is in the tables further down |

I'm glad to walk through any of these on a call, including the parts that didn't work.

## The name

Hazeq (حاذق) is my family name. In Arabic it means skilled, adept, masterful and sharp, all at once. It's what I ask people to call me, and it's the standard I'm trying to grow into.

Right now I'm a jack of all trades. I build the front end and the back end, design the interface, train the model, scope the project and look after the client. I see that as a starting point. Every master of all trades began as a jack of all trades, and I intend to get there one skill at a time.

## Why I do this

I want to do my best work, earn well from it, and use it to look after the people who need it most.

That starts with my own clients. The market is hard for a lot of small businesses right now, and good software shouldn't only belong to companies with big budgets. If a client is going through a difficult stretch, we work out instalments, or start with a smaller first version they can afford and grow it from there. I'd rather build something that helps than turn someone away.

---

## Results so far

| | |
| ---: | --- |
| **4,000+** | automated tests written across 16 projects in 2026 |
| **5** | sites and apps live in production, two of them for paying clients |
| **97** | evaluation cases behind Wajib Preflight's published results, with no invalid XML written and no value without a source |
| **3x** | outreach throughput for a Saudi events client, from an agentic AI pipeline I built and then sold across the GCC |
| **1,500+** | personalised emails that pipeline sent in its first 30 days |
| **95%** | IT incidents resolved on first contact, across 100+ cases at Majid Al Futtaim in Saudi Arabia |
| **70%** | fewer on-site failures while I ran operations for a 100+ member esports organisation |
| **1** | peer-reviewed paper as first author, plus a Distinction-grade deep learning capstone |

---

## What I've built

**For clients**

| Project | What it is | Status |
| --- | --- | --- |
| **[eventimesports.ae](https://eventimesports.ae)** | Website for a cricket sourcing and distribution company in Ajman Free Zone, built to an approved design down to the pixel | Live |
| **[msytca.ae](https://msytca.ae)** | Website for a youth cricket, swimming and gym academy in Sharjah, with an enquiry form that lands in a database the academy owns | Live |
| **[zeqlar.com](https://zeqlar.com)** | My own company's site | Live |
| **Agentic outreach pipeline** | Four stages in Python: scrape exhibitor sites, resolve domains, extract contacts, draft outreach. Falls back to a local model when API limits run out | Sold to several GCC clients |

**Products**

| Product | What it does | Status |
| --- | --- | --- |
| **[QuickQuote](https://quickquote-qq.vercel.app)** | Turns a messy customer request into a branded, VAT-compliant PDF quote in about two minutes. The AI reads the request and tested code does every calculation, so the model never touches money | Live, 72 tests in 9 suites |
| **[Wajib](https://github.com/KiritoH4Z3/wajib)** | UAE compliance command centre. Reads Arabic and English documents, then a rules engine tracks Corporate Tax, VAT, trade licence, WPS and visa deadlines | Private beta |
| **[Wajib Preflight](https://github.com/KiritoH4Z3/wajib-preflight)** | Checks a UAE business's invoices against the Peppol PINT AE e-invoice format before the 2027 mandate. Built on LangGraph: the model suggests, tested code decides what gets written, and a person confirms what the page can't settle. Runs on a laptop or on AWS through a CDK stack, which is tested on emulators and not deployed yet | Private while design fixes are made (see the note above) |
| **[Wajib DocBench](https://github.com/KiritoH4Z3/wajib-docbench)** | Benchmark of two UAE-built open models, Falcon-H1 and Jais 2, on a laptop GPU against Gemini, across 60 synthetic UAE business documents in Arabic and English. For the two stronger models, OCR turned out to cause most of the Arabic errors | Open source, reproducible with `make bench` |
| **ZEQLAR PDF** | Browser-local PDF editor, Arabic first, built so that saving changes only what you edited | In development |
| **Tadreeb** | Multi-tenant management platform for UAE youth sports academies | In development |
| **Beyaan** | Customs-declaration prep for UAE freight forwarders | Private prototype |
| **AMLKit** | AML compliance toolkit for small UAE businesses that report through goAML | Private prototype |
| **[Signal](https://github.com/KiritoH4Z3/signal-ai-parser)** | Turns unstructured market chatter into structured intelligence. Bring your own API key | Open source, 171 tests |
| **[Ask Hana](https://github.com/KiritoH4Z3/ask-hana)** | RAG chatbot that answers with citations and declines when its documents are silent. Runs on Claude or a local model | Open source, 38 of 38 golden questions |

**For myself**

**Yui** is a local-first AI assistant that lives on my laptop: voice in and out, long-term memory, and model switching based on how much GPU is free. It runs entirely on my own machine and has opinions about my sleep schedule.

---

## Research

> **Hazeq, A. M. et al. (2024).** *Food Recommendation System Using Hybrid Filtering.*
> JATI Journal, e-ISSN 2600-7304, Vol. 8, No. 2. Peer-reviewed, first author.

- **[Deepfake Detection Framework](https://github.com/KiritoH4Z3/Deepfake-Detection-Framework)**: an EfficientNet + LSTM model at 80% validated accuracy, graded Distinction. Grad-CAM showed me it was reading JPEG compression artifacts instead of faces, so I fixed the data and validated it again. That lesson stuck.
- **[AP-Nav](https://github.com/KiritoH4Z3/AP-Nav)**: campus congestion forecasting with a Random Forest at about 70% accuracy, built in a month and presented to the University COO and Head of School.

---

## Skills

**AI and machine learning**

![Claude API](https://img.shields.io/badge/Claude%20API-C2512C?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge)
![Gemini API](https://img.shields.io/badge/Gemini%20API-8368AB?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-C25400?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-AE6106?style=for-the-badge&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

Multi-agent orchestration, human-in-the-loop agent workflows, tool calling, RAG and memory, prompt engineering, AI evaluation and adversarial testing, model quantization for local and edge deployment.

**Full stack**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-047F94?style=for-the-badge&logo=tailwindcss&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-06872B?style=for-the-badge&logo=gsap&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-008276?style=for-the-badge&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-218458?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Data and automation**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-E41B4B?style=for-the-badge&logo=n8n&logoColor=white)
![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logo=make&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-238527?style=for-the-badge)

**Design and delivery**

![Figma](https://img.shields.io/badge/Figma-D83B0C?style=for-the-badge&logo=figma&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1077C6?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-006FEF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Cisco CCNA](https://img.shields.io/badge/Cisco%20CCNA-157DA7?style=for-the-badge&logo=cisco&logoColor=white)

UI and UX design, client discovery and scoping, demos and handover, IT support and networking. I also speak English, Urdu and Hindi.

---

## Education

**B.Sc. (Hons) Computer Science (Artificial Intelligence)**, De Montfort University, UK. Second Class Honours, Upper Division, awarded March 2026, studied through the dual award programme at Asia Pacific University in Kuala Lumpur.

Certifications: Cisco CCNA (Routing and Switching), IBM Introduction to Software Engineering.

---

## On GitHub

Most of my work lives in private client repositories, so these cards show the smaller, public half.

<div align="center">

<img src="https://streak-stats.demolab.com?user=KiritoH4Z3&hide_border=true&border_radius=10&background=0A0E14&ring=00FFD0&fire=FF2E97&currStreakNum=EAF6F6&sideNums=EAF6F6&currStreakLabel=00FFD0&sideLabels=BCCCD2&dates=9FB2B8&stroke=1E2A33" alt="Abdullah's GitHub contribution streak" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=KiritoH4Z3&layout=compact&hide=html,css&langs_count=6&hide_border=true&border_radius=10&bg_color=0A0E14&title_color=00FFD0&text_color=BCCCD2" alt="Abdullah's most used languages" height="165" />

</div>

---

## Say hello

If you're hiring, or you have a problem worth solving, I'd love to hear from you. I reply to every message.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-ahazeq.vercel.app-00826A?style=for-the-badge&labelColor=0A0E14)](https://ahazeq.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/abdullahmhazeq)
[![Email](https://img.shields.io/badge/Email-E12717?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ahazeq.mena@gmail.com)

</div>
