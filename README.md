<div align="center">

  <!-- Clean Geometric Header Banner -->
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:1E1B4B,100:0F172A&height=160&section=header&text=Shivangi%20Shukla&fontSize=42&fontColor=F8FAFC&fontAlignY=42&desc=Backend%20Systems%20%E2%80%A2%20Applied%20AI%2FML%20%E2%80%A2%20Industrial%20Automation&descSize=16&descAlignY=68&descColor=94A3B8" width="100%" alt="Header Banner" />

  <br/>

  <!-- Navigation & Contact Bar -->
  <p>
    <a href="https://linkedin.com/in/YOUR-LINKEDIN-HANDLE" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="https://leetcode.com/u/YOUR-LEETCODE-HANDLE" target="_blank">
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
      <h4> Applied AI & RAG</h4>
      Building local-first and cloud retrieval systems using <b>PyTorch, LangChain, FAISS, Ollama,</b> and <b>CLIP</b>—focusing on measurable accuracy (0.96 AUC recall modeling) and sub-250ms vector search.
    </td>
    <td width="33%" valign="top">
      <h4> Async Backends</h4>
      Architecting fault-tolerant APIs with <b>FastAPI, Celery, Redis,</b> and <b>MinIO</b>—offloading heavy CV/LLM workloads from event loops and deploying via <b>Docker & Cloud Run</b>.
    </td>
    <td width="33%" valign="top">
      <h4> Industrial Systems</h4>
      Developing multithreaded <b>PyQt5</b> & <b>OPC UA</b> diagnostic interfaces for <b>Vande Bharat</b> trainset PLCs—monitoring 780+ live I/O channels with zero UI blocking.
    </td>
  </tr>
</table>

---

###  End-to-End Stack Architecture

```text
┌───────────────────┐     ┌──────────────────────────┐     ┌─────────────────────────────┐
│  CLIENT / EDGE    │     │   BACKEND & ASYNC BUS    │     │   AI / DATA & STORAGE       │
├───────────────────┤     ├──────────────────────────┤     ├─────────────────────────────┤
│ • React & HTML/JS │────▶│ • FastAPI & Pydantic     │────▶│ • Supabase pgvector / FAISS │
│ • Streamlit UI    │     │ • Celery + Redis Workers │     │ • PyTorch / XGBoost / CLIP  │
│ • PyQt5 (OPC UA)  │     │ • JWT & Presigned URLs   │     │ • YOLOv8 / BLIP / EasyOCR   │
│ • PLC I/O Nodes   │     │ • Docker & Cloud Run     │     │ • MongoDB / MySQL / MinIO   │
└───────────────────┘     └──────────────────────────┘     └─────────────────────────────┘

