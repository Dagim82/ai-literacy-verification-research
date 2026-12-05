# The Relationship Between AI Literacy and University Students’ Verification of AI-Generated Academic Information

> **Group Research Project**  
> **Course:** Research and Technical Writing  
> **Section:** 1  
> **Department:** Department of Information Systems  
> **College:** College of Natural and Computational Sciences  
> **Institution:** Addis Ababa University  

---

## 📌 Project Overview
This repository documents the end-to-end execution, empirical data, analysis scripts, and deliverables for the academic research project: **"The Relationship Between AI Literacy and University Students’ Verification of AI-Generated Academic Information"**.

Generative artificial intelligence tools (such as ChatGPT) are increasingly integrated into undergraduate academic workflows for drafting, summarization, and literature searching. However, large language models frequently produce inaccurate content, fabrications, and hallucinated citations. This study examines the relationship between students' **AI literacy**—measured across four dimensions: **awareness, usage, evaluation, and ethics**—and their actual **verification behavior** regarding AI-generated academic information.

The study employs a quantitative, cross-sectional correlational survey design targeting undergraduate students at Addis Ababa University who use generative AI in their academic work.

---

## 👥 Group Members & Roles

| No. | Full Name | Student ID | 
| :--- | :--- | :--- | 
| 1 | **Meles Dejene** | UGR/5052/17 | 
| 2 | **Blen Tsegaye** | UGR/6274/17 | 
| 3 | **Dagim Yeneneh** | UGR/0986/17 | 
| 4 | **Dawit Nigussie** | UGR/4605/17 | 
| 5 | **Elilta Workineh** | UGR/4170/17 | 

---

## 🎯 Research Questions & Objectives

### Research Questions
1. **RQ1:** What is the relationship between university students’ AI literacy (overall and in its four dimensions of awareness, usage, evaluation, and ethics) and their verification of AI-generated academic information?
2. **RQ2:** Do students’ verification practices differ across levels of AI literacy (low, moderate, high), and which AI-literacy dimension is the strongest predictor of verification after accounting for year of study, field of study, and frequency of AI use?

### Objectives
- Measure baseline levels of AI literacy and verification practices among university students.
- Determine the strength and direction of the association between AI literacy dimensions and information verification.
- Compare verification practices across low, moderate, and high AI literacy groups.
- Identify which AI-literacy dimension best predicts verification behavior using multiple regression modeling.
- Provide evidence-based recommendations for lecturers and higher-education institutions on AI literacy curricula and verification guidelines.

---

## 📁 Repository Structure
Organized in strict accordance with the course research project requirements:

```text
/
├── proposal/          # Approved research proposal and study design documentation
├── instruments/       # Structured questionnaires, AI literacy tests, and verification scales
├── pilot-study/       # Pilot testing datasets, reliability checks, and revision notes
├── data/              # Cleaned, anonymized survey response data (CSV, Excel)
├── analysis/          # Statistical analysis scripts, JASP files, outputs, and model logs
├── report/            # Drafts and final research report (PDF)
├── presentation/      # Defense presentation slides (PowerPoint / PDF)
├── meeting-notes/     # Weekly group meeting minutes and sprint logs
├── references/        # Literature sources, citation database (APA 7th edition)
└── README.md          # Project overview, group information, and reproduction steps
```

---

## 📄 Documents Added (December 5, 2026)

| File | Folder | What it is for |
| :--- | :--- | :--- |
| `instrument_v2.md` | `instruments/` | The revised questionnaire and consent form (second version). It has background questions, 12 situation-based AI literacy questions, and 8 verification questions. |
| `scoring_key_v2.md` | `instruments/` | How to score each answer and the plan for analysing the results. For researchers only; do not show it to participants. |
| `pilot_change_log.md` | `pilot-study/` | The problems found in the first version (v1.1) of the questionnaire and the changes made in the second version. |
| `data_collection_record.md` | `data/` | When and how the questionnaire was shared, who shared it, and how many responses came in. |

> **Note:** `scoring_key_v2.md` should not be visible to participants. Keep this repository private until data collection ends.

---

## 📝 Change Record

| Date | Change | Files |
| :--- | :--- | :--- |
| Dec 5, 2026 | Added the revised questionnaire (second version), made after the first version was tested | `instruments/instrument_v2.md` |
| Dec 5, 2026 | Added the scoring key and analysis plan for the second version | `instruments/scoring_key_v2.md` |
| Dec 5, 2026 | Added the pilot change log explaining what was changed and why | `pilot-study/pilot_change_log.md` |
| Dec 5, 2026 | Added the data collection record for the first-version responses (Dec 4-5) | `data/data_collection_record.md` |
| Dec 5, 2026 | Updated this README with the new documents and this change record | `README.md` |

---

## 🛠️ Methodology & Software Tools
- **Research Design:** Quantitative cross-sectional, correlational survey design
- **Sample Size:** $N = 150$ undergraduate students (Cochran formula, 95% CI, $\pm 8\%$ margin of error)
- **Data Collection:** Structured questionnaire evaluating background, AI literacy knowledge, and verification practices
- **Statistical Software:** **JASP** (Cronbach’s alpha reliability, descriptive statistics, Pearson correlation, and multiple regression analysis)
- **Reference Standard:** APA 7th Edition

---

## 🔬 Reproducing the Analysis
1. Clone this repository:
   ```bash
   git clone https://github.com/Dagim82/ai-literacy-verification-research.git
   cd ai-literacy-verification-research
   ```
2. Datasets and codebooks will be located in `/data`.
3. Open the `.jasp` project files located in `/analysis` to inspect and reproduce statistical tests (correlations, ANOVA comparisons, and regression models).

---

## 🗓️ Key Project Deadlines
- **Repository Setup & Link Submission:** November 25, 2026
- **Final Research Report & Deliverables:** December 13, 2026
