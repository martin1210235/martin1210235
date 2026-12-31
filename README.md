<div align="center">

# Martín Herranz-Sánchez

**Telecommunications engineer. I build real-time video systems and applied AI tooling.**

MSc in Telecommunication Engineering at ETSIT, Universidad Politécnica de Madrid

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fapp16189253-B31B1B)](https://doi.org/10.3390/app16189253)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--7781--7118-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0002-7781-7118)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-profile-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=4RysIO0AAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-profile-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martin-herranz/)

</div>

---

## Published research

> **Beyond Hardware Mixers: A Resilient Cloud-Native Architecture for Real-Time Remote Video Production**
> Herranz Sánchez, M.; Llorente, Á.; del Rio, A.; Jiménez, D.
> *Applied Sciences* **16**(18), 9253 (2026). Open access.
> [doi:10.3390/app16189253](https://doi.org/10.3390/app16189253)

A live video mixer built as containerized microservices instead of dedicated hardware. The
measured result: in a single-node deployment, containerization and orchestration add no
appreciable processing overhead, and **a failed camera feed recovers on its own in about 1.8 s
while the live programme stays on air**.

I am the first author, and the sole contributor for software, formal analysis, investigation
and the original manuscript, as recorded in the paper's CRediT statement. I built the system,
designed and ran the experiments, analysed the data and wrote the article.

---

## Selected work

### [voctomix-2.0](https://github.com/martin1210235/voctomix-2.0): the system behind the paper

A Full-HD live video mixer that a production team can run on ordinary machines. Four camera
sources, compositing modes, audio that follows video, and a three-state stream blanker, all
wired over a line-based TCP control protocol. Packaged with Docker Compose and Kubernetes so a
full studio comes up reproducibly, with AMQP telemetry for monitoring and failover.

`Python` `GStreamer` `GTK` `Docker` `Kubernetes` `RabbitMQ`

### [receipt-nutrition-tracker](https://github.com/martin1210235/receipt-nutrition-tracker): from a receipt photo to a daily calorie balance

Photograph a supermarket receipt and the app works out what is in your kitchen and what you
have eaten today. OCR reads the line items, fuzzy matching resolves them against Open Food
Facts with a local cache, and a FastAPI backend over a relational schema tracks stock and
meals against daily calorie and macro targets. Installable as a mobile web app.

`Python` `FastAPI` `SQLAlchemy` `SQLite` `Tesseract`

### [graph-rag-engineering-handbook](https://github.com/martin1210235/graph-rag-engineering-handbook): GraphRAG on open data

A small, reproducible GraphRAG demo over NASA's Systems Engineering Handbook. Concepts and
relations live in Neo4j, a question expands one hop through the graph, BM25 ranks the
evidence, and an optional local model answers with the cited handbook page.

`Python` `Neo4j` `Cypher` `Docker` `Ollama`

---

## Also building

Private for now, because they hold unpublished research or my own data:

- **Master's thesis, GraphRAG for technical manuals.** Measuring and splitting into services a
  system that turns maintenance manuals into a Neo4j knowledge graph and answers technicians'
  questions with local LLMs, inside the Horizon Europe project MOTIVATE XR.
- **personal-automation-hub.** Scheduled AI agents that search, rank and summarise the day's
  news into a personal briefing, with memory kept in git.
- **health-data-pipeline.** Wearable data from Apple Health to a structured daily log in
  Notion, with an AI layer that turns it into training decisions.
- **the-keekers-podcast.** A production pipeline for a video podcast: local transcription,
  silence removal, vertical clips and AI-written metadata.

---

## Elsewhere

[ORCID](https://orcid.org/0009-0002-7781-7118) |
[Google Scholar](https://scholar.google.com/citations?user=4RysIO0AAAAJ) |
[LinkedIn](https://www.linkedin.com/in/martin-herranz/) |
[Kaggle dataset](https://doi.org/10.34740/KAGGLE/DSV/19389804)
