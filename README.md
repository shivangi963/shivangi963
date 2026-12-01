<div align="center">

  <!-- Clean Geometric Header Banner -->
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:1E1B4B,100:0F172A&height=160&section=header&text=Shivangi%20Shukla&fontSize=42&fontColor=F8FAFC&fontAlignY=42&desc=Backend%20Systems%20%E2%80%A2%20Applied%20AI%2FML%20%E2%80%A2%20Industrial%20Automation&descSize=16&descAlignY=68&descColor=94A3B8" width="100%" alt="Header Banner" />

  <br/>

  <!-- Navigation & Contact Bar -->
  <p>
    <a href="https://www.linkedin.com/in/shivangi-shukla963" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://leetcode.com/u/shivangi543" target="_blank">
      <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
    </a>
    <a href="mailto:shuklashivangi963@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <img src="https://komarev.com/ghpvc/?username=shivangi963&label=Profile%20Views&color=6366F1&style=for-the-badge" alt="Profile Views" />
  </p>

  <p>
    <code>B.E. CSE '27 @ BCET Bengaluru</code> • <code>Ex-BHEL Industrial Automation Intern</code> • <code>Ex-Inbenne AI Intern</code>
  </p>

</div>

---

### Engineering Philosophy & Focus

I build production software across two ends of the compute spectrum: **low-latency cloud backends & AI pipelines** and **real-time industrial desktop diagnostics**.

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>Applied AI & RAG</h4>
      Building local-first and cloud retrieval systems using <b>PyTorch, LangChain, FAISS, Ollama,</b> and <b>CLIP</b>—focusing on measurable accuracy (0.96 AUC recall modeling) and sub-250ms vector search.
    </td>
    <td width="33%" valign="top">
      <h4>Async Backends</h4>
      Architecting fault-tolerant APIs with <b>FastAPI, Celery, Redis,</b> and <b>MinIO</b>—offloading heavy CV/LLM workloads from event loops and deploying via <b>Docker & Cloud Run</b>.
    </td>
    <td width="33%" valign="top">
      <h4>Industrial Systems</h4>
      Developing multithreaded <b>PyQt5</b> & <b>OPC UA</b> diagnostic interfaces for <b>Vande Bharat</b> trainset PLCs—monitoring 780+ live I/O channels with zero UI blocking.
    </td>
  </tr>
</table>

---

### End-to-End Stack Architecture

    ┌───────────────────┐     ┌──────────────────────────┐     ┌─────────────────────────────┐
    │  CLIENT / EDGE    │     │   BACKEND & ASYNC BUS    │     │   AI / DATA & STORAGE       │
    ├───────────────────┤     ├──────────────────────────┤     ├─────────────────────────────┤
    │ • React & HTML/JS │────▶│ • FastAPI & Pydantic     │────▶│ • Supabase pgvector / FAISS │
    │ • Streamlit UI    │     │ • Celery + Redis Workers │     │ • PyTorch / XGBoost / CLIP  │
    │ • PyQt5 (OPC UA)  │     │ • JWT & Presigned URLs   │     │ • YOLOv8 / BLIP / EasyOCR   │
    │ • PLC I/O Nodes   │     │ • Docker & Cloud Run     │     │ • MongoDB / MySQL / MinIO   │
    └───────────────────┘     └──────────────────────────┘     └─────────────────────────────┘

---

### Featured Systems & Repositories

#### 1. [Retent Engram](https://github.com/shivangi963/Retent-Engram) — *Personalised Cognitive Recall Assistor* [![Live App](https://img.shields.io/badge/▶_Live_Demo-2EA043?style=flat-square)](https://retent-engram.streamlit.app/)
`PyTorch` `XGBoost` `FastAPI` `FAISS` `Ollama (Llama 3.2)` `LangChain` `MLflow`
* **Problem:** Standard spaced-repetition apps use static intervals that ignore individual forgetting curves.
* **Solution:** Trained and benchmarked 5 survival/recall models across 4,925 review gaps (achieving **0.96 AUC** with a Weibull-shaped PyTorch LSTM and **0.95 AUC** with XGBoost) paired with a local MiniLM + FAISS RAG pipeline to auto-generate flashcards and quizzes from PDFs.

#### 2. [GeoInsight AI](https://github.com/shivangi963/geo-insight-ai) — *Multimodal Real Estate Intelligence Platform* [![Live App](https://img.shields.io/badge/▶_Live_App-2EA043?style=flat-square)](https://geoinsight-ai-frontend-530105254435.europe-west1.run.app/)
`FastAPI` `Supabase pgvector` `CLIP` `Gemini API` `OpenStreetMap` `Docker` `Google Cloud Run`
* **Problem:** Property search relies on rigid text filters and lacks automated financial or visual similarity analysis.
* **Solution:** Engineered a 512-dim CLIP image-similarity search over 1,000+ Mumbai properties (**~235 ms median latency** on CPU), integrated Gemini function calling for EMI/DSCR/IRR underwriting, and automated CI/CD deployment to Cloud Run.

#### 3. [Smart Gallery](https://github.com/shivangi963/Smart-Gallery) — *Async AI Image Tagger & Organizer*
`FastAPI` `React` `Celery` `Redis` `YOLOv8` `BLIP` `EasyOCR` `MinIO` `MongoDB`
* **Problem:** Synchronous multi-model vision tagging bottlenecks API servers and spikes memory usage.
* **Solution:** Built a decoupled pipeline using JWT-authenticated presigned uploads directly to MinIO, background Celery workers running YOLOv8 + BLIP + dual-pass OCR with exponential backoff, and Hamming-distance perceptual hash deduplication.

#### 4. Vande Bharat PLC & Driver Desk Suite — *Industrial Automation @ BHEL*
`Python` `PyQt5` `OPC UA` `Pandas` `QThread` `PyInstaller`
* **Impact:** Built a live PLC test utility monitoring **500+ digital inputs** and controlling **280+ outputs** across 20 I/O clusters, alongside an 11-panel Driver Desk simulator with custom pressure gauges, Excel-driven dynamic tag mapping, and standalone Windows `.exe` packaging.

---

### Experience & Academic Milestones

* **Software Intern (Industrial Automation)** — *Bharat Heavy Electricals Limited (BHEL), Bengaluru* (`Aug 2026 – Sep 2026`)
  Engineered multithreaded PyQt5/OPC UA diagnostics and Driver Desk simulation tools for Vande Bharat trainsets.
* **Software Engineering Intern** — *Inbenne, Remote* (`Oct 2025 – Jan 2026`)
  Built containerized FastAPI + Celery/Redis microservices, Gemini financial extraction tools, and `osmnx` geospatial pipelines for GeoInsight AI.
* **B.E. in Computer Science & Engineering** — *Bangalore College of Engineering and Technology* (`2023 – 2027` · **CGPA: 8.23**)
* **Certifications:** *Machine Learning & Deep Learning* (NPTEL) • *Code in Place — Python Programming* (Stanford University)

---

### Core Toolkit

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,cpp,js,java,fastapi,pytorch,sklearn,opencv,postgres,mongodb,mysql,redis,docker,gcp,git,githubactions,react,qt,linux,vscode" alt="Skills" />
</p>

---

### GitHub Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=shivangi963&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub Streak" />
  <br/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=shivangi963&theme=tokyonight" width="100%" alt="Contribution Graph" />
</div>

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:1E1B4B&height=90&section=footer" width="100%" alt="Footer" />
</div>
