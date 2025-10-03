# 🕸️ Scrapy Project Wiki   

![Hero Cartoon](images/hero-desk-data-flying.png)  

> ### 👋 Welcome!
> Step into our pastel pipeline universe:  
> - A spider 🕷️ tiptoe across UConn websites.  
> - A validator ⚡ zaps dead links with righteous fury.  
> - A robot 🤖 whispers metadata into JSON files.  
> - And somehow, amidst the chaos, you end up with clean, structured data.  
> 
> This wiki is your guided tour. Think of it as a **theme park for code**.

---

## 🏅 Project Badges  

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Python](https://img.shields.io/badge/python-3.11-blue)
![Scrapy](https://img.shields.io/badge/framework-Scrapy-FF69B4)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 📚 Table of Contents  

1. [🔰 Introduction & Quickstart](#-introduction--quickstart)  
2. [🗂️ File/Folder Map](#%EF%B8%8F-filefolder-map)  
3. [🎨 Tech Stack & Requirements](#-tech-stack--requirements)  
4. [📈 Pipeline Flow Overview](#-pipeline-flow-overview)  
5. [🕷️ Stage 1 – Discovery Spider](Stage1-Discovery-Spider)  
6. [⚡ Stage 2 – Validation](Stage2-Validation)  
7. [🤖 Stage 3 – Enrichment](Stage3-Enrichment)  
8. [🧰 Common Utilities](Common-Utilities)  
9. [📝 Logging & Observability](Logging-and-Observability)  
10. [💾 Storage & Output Formats](Storage-and-Output-Formats)  
11. [🧩 Orchestrator & Pipelines](Orchestrator-and-Pipelines)  
12. [🚀 Running & Extending the Pipeline](Running-and-Extending-the-Pipeline)

---

## 🔰 Introduction & Quickstart  

This project is a **multi-stage Scrapy-based pipeline** designed to crawl, validate, and enrich content from UConn domains.

```bash
# Clone the repo
git clone [https://github.com/BenjaminSRussell/Scrapy.git](https://github.com/BenjaminSRussell/Scrapy.git)
cd Scrapy

# Set up a virtual environment
python -m venv .venv
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Mac/Linux

# Install requirements
pip install -r requirements.txt

# Run everything, end to end
python -m src.orchestrator.main --env development --stage all