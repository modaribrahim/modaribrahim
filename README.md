<div align="center">

<h1>Modar Ibrahim</h1>

<p>
  <b>AI Engineer · Researcher</b> &nbsp;·&nbsp; Agents, LLM harness infrastructure, applied ML
</p>

<p>
  <a href="mailto:ibmd7275@gmail.com"><img src="https://img.shields.io/badge/Email-ibmd7275%40gmail.com-EA4335?logo=gmail&logoColor=white&style=for-the-badge" alt="Email"></a>
  <a href="https://www.linkedin.com/in/modar-ibrahim-422b88244/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/modaribrahim"><img src="https://img.shields.io/github/followers/modaribrahim?style=for-the-badge&logo=github&label=Follow&color=181717" alt="Follow on GitHub"></a>
</p>

</div>

---

## About

I build **LLM systems** and **applied ML** that hold up outside notebooks. My day-to-day work centers on **agents, agentic tooling, and harness-style infrastructure** for LLM-powered systems — orchestration, evaluation, tracing, and the unglamorous plumbing that turns a clever prompt into a reliable product. Alongside that, I work on retrieval pipelines and machine learning for Earth observation, and I'm currently writing several research papers.

Engineering values I keep coming back to: **traceability**, **reproducibility**, and **clean separation between research code and production code**.

## Current scope

- **Agents & agentic systems** — multi-step planning, tool use, self-correction loops, and evaluation harnesses
- **LLM harness infrastructure** — orchestration, tracing, structured prompts, eval pipelines, config systems
- **Agentic research tooling** — Claude Code plugins for systematic literature review with full citation traceability
- **RAG in low-resource languages** — Arabic-first retrieval pipelines with intent classification and grounded generation
- **ML for remote sensing** — multispectral feature engineering and gradient-boosted models on Sentinel-2 imagery, and deep-learning nowcasting of precipitation from satellite IR (PyTorch U-Net)
- **LLM data pipelines** — YouTube comment intelligence: LLM-labeled structured analysis, vector search, async job workers

## Featured work

<table>
<tr>
<td width="33%" valign="top">

### [Research Companion](https://github.com/modaribrahim/research-companion)

A Claude Code plugin for systematic academic paper discovery and analysis. Searches **arXiv, Semantic Scholar, OpenAlex**; PageRank-based citation network analysis; literature-review reports with **every claim cited**.

`Python` · `Claude Code` · `Agents`

</td>
<td width="33%" valign="top">

### [Syrian Heritage RAG](https://github.com/modaribrahim/AI-Syrian-Conversational-RAG)

A production-shaped RAG agent. Modular **FastAPI** + **Streamlit** architecture with intent classification, retriever, response grader, web-search fallback (Tavily), summarizer. LLM inference via Groq.

`LangGraph` · `FastAPI` · `RAG`

</td>
<td width="33%" valign="top">

### [AOD Estimation](https://github.com/modaribrahim/aerosol_depth_estimation_using_machine_learning)

End-to-end ML pipeline estimating Aerosol Optical Depth from 13-band Sentinel-2 imagery. Statistical, spectral-index, and GLCM texture features feeding a CatBoost regressor — **Pearson 0.98** on private leaderboard (Solafune).

`CatBoost` · `Sentinel-2` · `Remote Sensing`

</td>
</tr>
<tr>
<td width="33%" valign="top">

### [CreatorOS — YouTube Comment Intelligence](https://github.com/modaribrahim/creatoros-backend)

Production backend that turns YouTube comments into structured audience intelligence. **FastAPI** + **Celery** pipeline fetches comments, labels them with an LLM-controlled vocabulary, embeds them (pgvector), and powers hybrid semantic search plus a tool-calling AI chat assistant.

`FastAPI` · `Celery` · `pgvector` · `RAG`

</td>
<td width="33%" valign="top"></td>
<td width="33%" valign="top">

### [Precipitation Nowcasting](https://github.com/modaribrahim/precipitation-nowcasting)

Deep-learning nowcasting of rainfall from geostationary satellite IR imagery. A full-resolution 81×81 U-Net predicts 41×41 GPM rainfall fields from three successive frames — **public LB RMSE 0.657** (Solafune).

`PyTorch` · `U-Net` · `Remote Sensing`

</td>
<td width="33%" valign="top"></td>
</tr>
</table>

## Tech stack

<table>
<tr>
<td><b>Languages</b></td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
</td>
</tr>
<tr>
<td><b>ML / Deep learning</b></td>
<td>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/Hydra-89CFF0?style=flat-square&logoColor=white" />
<img src="https://img.shields.io/badge/Weights_%26_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" />
<img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
</td>
</tr>
<tr>
<td><b>LLM / RAG</b></td>
<td>
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain" />
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" />
<img src="https://img.shields.io/badge/Tavily-000000?style=flat-square" />
</td>
</tr>
<tr>
<td><b>Backend / Infra</b></td>
<td>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</td>
</tr>
<tr>
<td><b>Geospatial / Vision</b></td>
<td>
<img src="https://img.shields.io/badge/rasterio-1C2833?style=flat-square" />
<img src="https://img.shields.io/badge/scikit--image-EF7D2A?style=flat-square" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
</td>
</tr>
</table>

## GitHub activity

<div align="center">

<a href="https://github.com/anuraghazra/github-readme-stats">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=modaribrahim&show_icons=true&hide_border=true&theme=github_dark&include_all_commits=true&count_private=true&rank_icon=github" alt="GitHub stats" />
</a>
<a href="https://github.com/anuraghazra/github-readme-stats">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=modaribrahim&layout=compact&hide_border=true&theme=github_dark&langs_count=8" alt="Top languages" />
</a>

<br/>

<a href="https://git.io/streak-stats">
  <img height="170" src="https://streak-stats.demolab.com?user=modaribrahim&hide_border=true&theme=github-dark-blue" alt="GitHub streak" />
</a>

<br/><br/>

<a href="https://github.com/ryo-ma/github-profile-trophy">
  <img src="https://github-profile-trophy.vercel.app/?username=modaribrahim&theme=darkhub&no-frame=true&no-bg=true&column=7&margin-w=10" alt="GitHub trophies" />
</a>

</div>

## Get in touch

Open to **research collaborations**, **applied-ML consulting**, and conversations about **agentic systems for science**.

- Email — [ibmd7275@gmail.com](mailto:ibmd7275@gmail.com)
- LinkedIn — [in/modar-ibrahim](https://www.linkedin.com/in/modar-ibrahim-422b88244/)

<div align="center">
<sub>Profile maintained with Claude Code &nbsp;·&nbsp; README is the source of truth.</sub>
</div>
