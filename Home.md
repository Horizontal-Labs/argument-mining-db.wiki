# Argument Mining Database Pipeline

## Overview
This repository provides a pipeline for importing and storing argumentative texts from multiple datasets into a unified database schema.  
The goal is to support **training and evaluation of argument mining models** by offering structured access to diverse, annotated debate data.

The pipeline:
- Integrates data from multiple real-world debate datasets  
- Normalizes it into a consistent schema  
- Makes it accessible for querying and experimentation  
- Supports tasks such as stance classification, argument retrieval, and argument quality assessment  

---

## Datasets
Using real-world data ensures the model can handle the complexity and variability of human discourse.  
We currently integrate two major datasets:

### **args.me**
- Large-scale collection of argumentative texts curated from the args.me search engine.  
- Over **300,000 arguments** extracted from debate portals (Debatewise, IDebate.org, Debatepedia, Debate.org).  
- Each argument is annotated with **stance information** (pro / con) and linked to its topic.  
- Widely used in argument mining research for its coverage and structured stance labels.  
- Available through [ir-datasets.com](https://ir-datasets.com), Hugging Face, or Zenodo.  

**Reference:**  
Yamen Ajjour et al. *Data Acquisition for Argument Search: The args.me corpus.*  
In *42nd German Conference on Artificial Intelligence (KI 2019)*, pages 48–59. Springer.  

### **IBM Debater® Claim Stance Dataset**
- Created in the context of the IBM Debater Project.  
- Contains **2,394 manually annotated claims** across 55 debate topics.  
- Each claim labeled as **supporting (pro)** or **contesting (con)** its topic.  
- Sourced from Wikipedia, annotated with stance considering sentiment and target alignment.  
- Benchmark dataset for stance classification tasks.  

**Reference:**  
Roy Bar-Haim et al. *Stance classification of context-dependent claims.*  
In *Proceedings of EACL 2017: Long Papers.*  

---

## Database Schema
Our schema is designed to capture argumentative structures from both datasets.  
![Database Schema](https://github.com/Horizontal-Labs/argument-mining-db/blob/main/Schema%20AM.drawio.png)

It centers on **Argumentative Discourse Units (ADUs)**, topics (domains), and their relationships.

**Main tables:**
- **ADU**: stores individual argumentative texts, their type, and metadata.  
- **Domain**: represents the debate topic or source context each ADU belongs to.  
- **Relationship**: links pairs of ADUs and categorizes their argumentative relation (e.g., support / attack, pro / con).  

The schema supports flexible querying, such as:  
- Retrieving all pro/con arguments for a given topic  
- Mapping relationships between arguments  
- Combining datasets under a shared structure  

*(see schema diagram in repository for details: `Schema AM.drawio.png`)*  

---

## Usage
You can interact with the hosted database or run it locally.  

### **Prerequisites**
- Python 3.8+  
- pip / virtualenv  

### **Installation**
```bash
git clone https://github.com/Horizontal-Labs/argument-mining-db.git
cd argument-mining-db
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Example Usage 
```python
from db import get_engine, get_session, get_adu

engine = get_engine()
session = get_session()

# Query all ADUs
adus = session.query(get_adu()).all()
print(adus[:5])
```
## Development Notes
* Database migrations are handled with Alembic.
* Container setup is available via Docker Compose (`docker-compose.yaml`) with MySQL + PhpMyAdmin.
* Contributions are welcome — please open issues or pull requests.

