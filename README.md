
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:b47987,50:6f3e4c,100:6e4249&height=200&section=header&text=Hana%20Soummar&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Data%20Scientist%20%E2%80%A2%20AI%20Engineer&descAlignY=58&descSize=18" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&color=D98CA3&size=18&pause=1000&center=true&vCenter=true&width=800&lines=Data+Scientist;AI+Engineer;Machine+Learning+Practitioner;NLP+%26+Generative+AI;Building+End-to-End+AI+Solutions" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hana%20Soummar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hanasoummar/)
[![Email](https://img.shields.io/badge/Gmail-Contact-B47987?style=for-the-badge&logo=gmail&logoColor=white)](mailto:soummarhana@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-B47987?style=for-the-badge&logo=vercel&logoColor=white)](https://hana-soummar.vercel.app)
[![Status](https://img.shields.io/badge/Status-Open%20to%20Opportunities-success?style=for-the-badge)](mailto:soummarhana@gmail.com)

</div>

<br/>

---

## `$ whoami`

```python
class HanaSoummar:

    def __init__(self):
        self.education = "M.Sc. in Information Systems & Intelligent Systems @ INSEA"
        self.location = "Morocco"

        self.roles = [
            "Data Scientist",
            "AI Engineer"
        ]

        self.interests = [
            "Machine Learning",
            "Deep Learning",
            "Natural Language Processing",
            "Generative AI & LLMs",
            "Data Science",
            "MLOps & Model Deployment",
            "Cloud Computing"
        ]

        self.current_focus = [
            "End-to-End ML Systems",
            "LLM Applications",
            "MLOps & Cloud Technologies"
        ]

        self.goal = (
            "Building intelligent applications that transform "
            "data into actionable business solutions."
        )


hana = HanaSoummar()
```

<div align="center">

### I build intelligent systems that turn data into meaningful solutions.

</div>

<br/>

---

## `$ cat experience.log`

<table>
<tr>
<td width="12%" align="center"><b>2025</b></td>
<td width="88%">

**Oracle R&D Center — AI Research Assistant** `Feb 2025 → Aug 2025`

- Designed an AI-powered semantic search system for identifying similar support tickets across **109,000+ historical tickets**.
- Built a retrieval pipeline using Sentence Transformers, ChromaDB and Cross-Encoder reranking.
- Achieved **87% Precision@5** with response times below **200 ms**.
- Integrated the solution into a web application using FastAPI and React.js.

</td>
</tr>

<tr>
<td width="12%" align="center"><b>2024</b></td>
<td width="88%">

**3D Smart Factory — AI Engineering Intern** `Jul 2024 → Sep 2024`

- Developed a 3D point cloud segmentation model using PyTorch.
- Achieved **78% mIoU** on an indoor dataset.
- Used Weights & Biases for experiment tracking and Open3D for 3D visualization.

</td>
</tr>

<tr>
<td width="12%" align="center"><b>2023</b></td>
<td width="88%">

**Creative Internet Solutions — Full Stack Developer Intern** `Apr 2023 → Jun 2023`

- Developed an HR management application using Laravel, with interactive dashboards for reporting and data monitoring.

</td>
</tr>
</table>

<br/>

---

## `$ ls projects/`

### 1. [TelcoInsight — Customer Churn Prediction & MLOps](https://github.com/Hanasoummar/TelcoInsight)

**End-to-end Machine Learning · MLOps · Full Stack Application**

An end-to-end churn prediction platform that estimates customer churn probability and provides an interactive interface for exploring predictions and model performance.

**Key results**

| Metric | Result |
|---|---:|
| Customers | 7,043 |
| Model | XGBoost |
| ROC-AUC | **83.84%** |
| F1-score | 63.69% |
| Recall | 70.59% |
| Precision | 58.02% |

**Pipeline**

```text
Data Validation → Preprocessing → Model Training
       ↓
   Evaluation & MLflow Tracking
       ↓
   FastAPI Prediction API
       ↓
    React Dashboard
       ↓
 Docker & GitHub Actions
```

**Main components**
- Data validation with Great Expectations.
- Experiment tracking with MLflow.
- XGBoost model training and evaluation.
- FastAPI backend and React frontend.
- Docker and Docker Compose.
- Automated CI workflow with GitHub Actions.

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Great%20Expectations-FF6F61?style=for-the-badge"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
</p>

---

### 2. [NEXTMOVE — AI-Powered Job Application Tracker](https://github.com/Hanasoummar/nextmove)

**Generative AI · Full Stack Development · API Integration**

A job application tracking platform that centralizes recruitment activities and uses LLMs to extract structured information from job descriptions.

**Key features**
- AI-powered extraction of company, job title, location, experience and required skills.
- Review and validation of extracted job information before saving.
- Centralized application dashboard with search and filtering.
- Recruitment status tracking: Applied, Interview, Offer, Rejected and more.
- Google Sheets synchronization for application records and status updates.

**Application workflow**

```text
Job Description
      ↓
React + TypeScript Frontend
      ↓
FastAPI Backend
      ↓
LLM Information Extraction
(Gemini / Groq)
      ↓
Structured Data Review
      ↓
SQLite Database
      ↓
Google Sheets Synchronization
```

**Technology stack**

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white"/>
</p>

---

### 3. DarijaBERT LoRA Fine-Tuning — Moroccan Darija NLP

**Low-Resource NLP · Model Fine-Tuning · Text Classification**

Fine-tuned DarijaBERT using LoRA for Moroccan Darija text classification and adapted MarianMT for Darija-to-English translation.

**Key results**

| Component | Result |
|---|---|
| Parallel translation dataset | 44,714 sentence pairs |
| Classification categories | 10 |
| Classification F1-score | **82.7%** |
| API inference latency | ~128 ms |

**Technologies**

<p>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/LoRA%20%2F%20PEFT-B47987?style=for-the-badge"/>
<img src="https://img.shields.io/badge/MarianMT-FF6F00?style=for-the-badge"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
</p>

---

### 4. [GenAI LinkedIn Post Generator](https://github.com/Hanasoummar)

**LLM Applications · Few-Shot Learning · Content Generation**

An AI application that analyzes previous LinkedIn posts, extracts writing patterns and generates new content based on selected topics, language and length.

**Technologies:** Python · Llama 3.3 · LangChain · Groq API · Streamlit

---

### 5. [FINVAULT — Banking Analytics Dashboard](https://github.com/Hanasoummar/FINVAULT-Banking-Dashboard)

**Financial Analytics · SQL · Power BI**

An end-to-end banking analytics project covering data exploration, PostgreSQL analysis and Power BI dashboard development for 3,000 customers.

**Technologies:** Python · PostgreSQL · Power BI · DAX

---

### 6. [HR Analytics Dashboard](https://github.com/Hanasoummar/Hr_Analytics_Dashboard)

**People Analytics · Data Visualization**

An HR analytics project built on a dataset of 8,950 employees, with interactive Tableau dashboards for workforce and HR analysis.

**Technologies:** Python · Faker · NumPy · Tableau

---

### 7. [Customer Shopping Behavior Analysis](https://github.com/Hanasoummar/customer__behavior_analysis)

**Retail Analytics · SQL · Business Intelligence**

Analyzed customer shopping behavior using Python, PostgreSQL and Power BI to identify purchasing patterns, customer segments and revenue trends.

**Technologies:** Python · Pandas · PostgreSQL · SQL · Power BI

<br/>

---

## `$ cat stack.txt`

| Domain | Technologies & Tools |
|:---|:---|
| **Programming Languages** | Python · SQL · R · PL/SQL |
| **Data Analysis & BI** | Pandas · NumPy · Advanced Excel · Power BI · Tableau · Matplotlib · Seaborn |
| **Machine Learning** | Scikit-learn · XGBoost |
| **Deep Learning** | PyTorch · TensorFlow · Transfer Learning |
| **NLP & Generative AI** | Hugging Face · Transformers · MarianMT · DarijaBERT · LangChain · RAG · LoRA |
| **Databases & ETL** | PostgreSQL · SQL Server · Oracle · MongoDB · ChromaDB · Talend |
| **Backend & APIs** | FastAPI · REST APIs |
| **MLOps & DevOps** | MLflow · Great Expectations · Docker · Git · GitHub Actions · CI/CD |
| **Cloud** | AWS · Oracle Cloud Infrastructure (OCI) |
| **BI & Reporting** | Power Query · DAX |

<br/>

---

## `$ git log --oneline --currently-learning`

```bash
→ AWS Cloud Services & Architecture
→ MLOps and model deployment workflows
→ Advanced RAG architectures
→ Agentic AI systems
→ Scalable AI applications
```

<br/>

---

## `$ ./connect.sh`

```python
# connect.py

if opportunity in ["Data Scientist", "AI Engineer"]:
    hana.connect("Let's build something meaningful.")

hana.reach_out("soummarhana@gmail.com")
```

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Let's%20Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hanasoummar/)
[![Email](https://img.shields.io/badge/Send%20a%20Message-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:soummarhana@gmail.com)
[![Portfolio](https://img.shields.io/badge/Explore%20My%20Portfolio-B47987?style=for-the-badge&logo=vercel&logoColor=white)](https://hana-soummar.vercel.app)

<br/>

### ❝ Data tells stories. I build the systems that help people act on them. ❞

*Made with care by Hana Soummar*

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:b47987,50:6f3e4c,100:6e4249&height=120&section=footer" />
