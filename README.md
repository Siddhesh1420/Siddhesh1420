<a href="https://siddhesh1420.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-dark.svg" width="100%" alt="Siddhesh Bansal. I build agents that retrieve, reason and get evaluated. Open to internships.">
  </picture>
</a>

<p>
  <a href="https://siddhesh1420.github.io/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=google-chrome&logoColor=2DD4BF" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/siddhesh-bansal-646a98325/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=2DD4BF" alt="LinkedIn"></a>
  <a href="mailto:siddheshdiptil@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=2DD4BF" alt="Email"></a>
  <a href="https://github.com/Siddhesh1420?tab=repositories"><img src="https://img.shields.io/badge/Repositories-0D1117?style=for-the-badge&logo=github&logoColor=2DD4BF" alt="Repositories"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/proof-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/proof-light.svg">
  <img src="./assets/proof-dark.svg" width="100%" alt="TweetSense 84.0% F1. TravelMind 4 agents over 6 live APIs. 10th of all IITs at Inter-IIT 14.0 Quant. DSAI Club selected 50+ members.">
</picture>

## Now

- **MedQuery:** building an evaluation set and Ragas baseline, then corrective RAG and guardrails.
- **TravelMind:** moving secrets out of code, adding auth, Docker and GitHub Actions CI.
- **Open source:** working toward my first merged outside PRs.
- Coordinating the **DSAI Club** at IIT Bhilai.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Siddhesh1420/travelmind-ai">TravelMind AI</a></h3>
      <p>Voice-enabled trip planner. A four-agent LangGraph supervisor (orchestrator, research, planner, writer) over six live APIs, with retry logic.</p>
      <p><b>Result:</b> agent success rate on 15 trip requests, coming.</p>
      <p><sub>LangGraph · FastAPI · MCP · Groq / Ollama</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Siddhesh1420/medquery-ai">MedQuery</a></h3>
      <p>Medical question answering over uploaded documents. Chroma retrieval and a Groq-hosted LLM.</p>
      <p><b>Result:</b> Ragas baseline coming. Next: corrective RAG, self-RAG, guardrails.</p>
      <p><sub>FastAPI · ChromaDB · Sentence-Transformers · Groq</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Siddhesh1420/disaster-tweet-classifier">TweetSense</a></h3>
      <p>Disaster tweet classifier. Fine-tuned DistilBERT with a FastAPI and React app.</p>
      <p><b>Result:</b> 84.0% accuracy and F1 on 7,600+ tweets. Demo offline, redeploying.</p>
      <p><sub>DistilBERT · FastAPI · React · Docker</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Siddhesh1420/PriorRG-Disease-Extension">PriorRG extension</a></h3>
      <p>Extension of the PriorRG chest X-ray report generation model. Adds a prior-report fusion module and fine-tunes on a Pneumonia / Pneumothorax subset.</p>
<p><b>Result:</b> Pneumonia F1 0.70 → 0.77 and Pneumothorax F1 0.62 → 0.63 versus the fine-tuned baseline (594-sample test set, 1 epoch). Preliminary.</p>
<p><sub>PyTorch · PriorRG · CheXbert</sub></p>
    </td>
  </tr>
</table>

More:
- **[Gestura](https://github.com/Siddhesh1420/Gestura):** touchless gesture control for two laptops, first with a Raspberry Pi hub and then serverless peer-to-peer. I built the Bi-LSTM gesture classifier and its ONNX inference. Team project, DSP301 AI/ML Lab.
- **MCP expense tracker:** five tools over stdio and HTTP, SQLite.

<!--
## Open source
Uncomment this after your first merged PR. Anyone can check the link below.

- [All merged PRs](https://github.com/search?type=pullrequests&q=author%3ASiddhesh1420+is%3Amerged+-user%3ASiddhesh1420)
- repo: what you fixed ([#123](link))
-->

## Leadership

- **Coordinator**, DSAI Club, IIT Bhilai (Apr 2026 to present): technical workshops on deep learning and ML; ran a two-phase selection for 50+ members.
- **Convenor**, Fintech Society, IIT Bhilai (Aug 2025 to May 2026): quant finance workshops, backtesting sessions, algorithmic trading hackathons.
- **Certified mentor**, Student Mentorship Program, IIT Bhilai.

<details>
<summary><b>Quant project: intraday LOB trading engine (Inter-IIT Tech Meet 14.0)</b></summary>

Intraday system on 1-second limit-order-book data: a Ridge z-score signal model with an ADX/ATR regime classifier. Ranked 10th among all IITs in the Quant Trading challenge.

| Metric | Asset X | Asset Y |
|---|---|---|
| Annualised return | 35.00% | 36.35% |
| Max drawdown | 1.07% | 6.62% |

Competition result. Code is not public; ask me for details.

</details>

<details>
<summary><b>Stack</b></summary>

- **Agents:** LangGraph, LangChain, tool calling, MCP, LangSmith
- **ML and NLP:** PyTorch, Hugging Face Transformers, DistilBERT, LoRA/PEFT, scikit-learn, Sentence-Transformers
- **Retrieval and data:** ChromaDB, FAISS, SQL, NumPy, pandas
- **Backend and cloud:** FastAPI, Pydantic, Docker, Docker Compose, AWS EC2, Git, Ollama
- **Languages:** Python, C, SQL, JavaScript, HTML/CSS

</details>

<details>
<summary><b>Contribution graph</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Siddhesh1420/Siddhesh1420/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Siddhesh1420/Siddhesh1420/output/github-contribution-grid-snake.svg">
  <img alt="GitHub contribution graph" src="https://raw.githubusercontent.com/Siddhesh1420/Siddhesh1420/output/github-contribution-grid-snake.svg">
</picture>

</details>