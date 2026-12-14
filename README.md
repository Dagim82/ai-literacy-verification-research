# The Relationship Between AI Literacy and University Students’ Verification of AI-Generated Academic Information

> **Group Research Project**  
> **Course:** Research and Technical Writing  
> **Section:** 1  
> **Department:** Department of Information Systems  
> **College:** College of Natural and Computational Sciences  
> **Institution:** Addis Ababa University  

---

## 📌 Project Overview
This repository documents the end-to-end execution, empirical data, statistical analysis, and deliverables for the academic research project: **"The Relationship Between AI Literacy and University Students’ Verification of AI-Generated Academic Information"**.

Generative artificial intelligence tools (such as ChatGPT) are increasingly integrated into undergraduate academic workflows for drafting, summarization, and literature searching. However, large language models frequently produce inaccurate content, fabrications, and hallucinated citations. This study examines the relationship between students' **AI literacy**—measured across four dimensions: **awareness, usage, evaluation, and ethics**—and their **verification behavior** regarding AI-generated academic information.

The study employs a quantitative, cross-sectional correlational survey design targeting undergraduate students at Addis Ababa University who have used generative AI in their academic work ($N = 152$ raw responses; **$N = 144$ valid responses** after excluding 8 non-consenting/ineligible responses).

---

## 👥 Group Members & Roles

| No. | Full Name | Student ID | Primary Roles & Contributions |
| :--- | :--- | :--- | :--- |
| 1 | **Meles Dejene** | UGR/5052/17 | Research design (`proposal/Research_Design1.docx`), meeting minutes (`meeting-notes/`), data cleaning & anonymization summary, and final coordination |
| 2 | **Blen Tsegaye** | UGR/6274/17 | Analysis plan & results template (`analysis/Analysis_Plan.docx`), pilot testing, report writing, and presentation slides |
| 3 | **Dagim Yeneneh** | UGR/0986/17 | Repository setup & `README.md`, instrument refinement (`v1.1`), Chapter 1 draft, APA 7th references (`references/references_apa7.md`), and submission declarations |
| 4 | **Dawit Nigussie** | UGR/4605/17 | Google Form setup, questionnaire `v2`/`v3`, pilot change logs, data collection records, cleaned dataset, and JASP statistical analysis (`analysis/final_analysis.jasp`) |
| 5 | **Elilta Workineh** | UGR/4170/17 | Initial questionnaire & informed consent draft (`instruments/instrument_v1_draft.docx`), pilot testing, participant recruitment, and report writing |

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

```text
/
├── proposal/                          # Approved research design (Research_Design1.docx)
├── instruments/                       # Questionnaire evolution (v1 draft, v1.1, v2, v3) & scoring keys
├── pilot-study/                       # Pilot testing logs & revision history (pilot_change_log.md, pilot_change_log2.md)
├── data/                              # Raw & cleaned anonymized datasets and collection logs
│   ├── raw_Survey_response.xlsx       # Unmodified Google Forms export (N = 152)
│   ├── Cleaned_survey_response.xlsx   # Cleaned & anonymized dataset for analysis (N = 144)
│   ├── data_collection_record.md      # Collection log (v1.1, Dec 3–5)
│   └── data_collection_record2.md     # Full collection log (v1.1, v2, v3; Dec 3–12)
├── analysis/                          # JASP project, HTML export, analysis plan & summary tables
│   ├── Analysis_Plan.docx             # Pre-analysis statistical plan
│   ├── final_analysis.jasp            # Complete JASP analysis file
│   ├── final_analysis.html            # Exported JASP statistical output
│   └── Final_result_analysis.md       # Formatted results tables (Tables 1–2+)
├── report/                            # Chapter drafts, cleaning summary & final report PDF
├── presentation/                      # Defense presentation slides (PDF / PPTX)
├── meeting-notes/                     # Group meeting minutes (01, 02, 03)
├── references/                        # Compiled APA 7th master reference list (references_apa7.md)
├── Group_Contribution_Statement.md    # Individual member contribution summary (≤ 1 page)
├── AI_Usage_Declaration.md            # Generative AI usage & verification declaration
└── README.md                          # Project overview, datasets, and reproduction steps
```

---

## 🛠️ Methodology, Datasets & Software Tools
- **Research Design:** Quantitative cross-sectional, correlational survey design
- **Datasets:**
  - Raw export: `data/raw_Survey_response.xlsx` ($N = 152$ responses, collected Dec 8–12, 2026)
  - Cleaned & anonymized dataset: `data/Cleaned_survey_response.xlsx` ($N = 144$ valid responses; 8 non-consenting/ineligible responses excluded)
- **Data Collection:** Google Forms (anonymous, no personal identifiers collected)
- **Statistical Software:** **JASP**
  - **Download JASP:** [https://jasp-stats.org/download/](https://jasp-stats.org/download/)
  - **JASP Documentation & Guides:** [https://jasp-stats.org/how-to-use-jasp/](https://jasp-stats.org/how-to-use-jasp/) and [https://jasp-stats.org/jasp-materials/](https://jasp-stats.org/jasp-materials/)
- **Reference Standard:** APA 7th Edition (`references/references_apa7.md`)

---

## 🔬 Reproducing the Analysis in JASP

1. **Download and install JASP:**
   - Install JASP from [https://jasp-stats.org/download/](https://jasp-stats.org/download/).
   - For interface help and statistical guides, refer to the official documentation at [https://jasp-stats.org/how-to-use-jasp/](https://jasp-stats.org/how-to-use-jasp/) and [https://jasp-stats.org/jasp-materials/](https://jasp-stats.org/jasp-materials/).
2. **Clone this repository:**
   ```bash
   git clone https://github.com/Dagim82/ai-literacy-verification-research.git
   cd ai-literacy-verification-research
   ```
3. **Open the saved JASP analysis:**
   - Launch JASP and open `analysis/final_analysis.jasp` (`File → Open → Computer`).
   - This file contains the cleaned dataset (`N = 144`) along with all saved descriptive statistics, reliability checks, correlations, group comparisons, and regression models.
4. **Alternative (from raw/cleaned spreadsheet):**
   - Inspect `data/Cleaned_survey_response.xlsx` (or save as `.csv` to import into a new JASP project) and follow the scoring rules documented in `meeting-notes/03_Final_Data_and_Scoring_Meeting.md` and `analysis/Analysis_Plan.docx`.
5. **View pre-exported outputs:**
   - Open `analysis/final_analysis.html` in any web browser or view `analysis/Final_result_analysis.md`.

---

## 🗓️ Project Milestones
- **Repository Setup & Link Submission:** November 25, 2026
- **Pilot Testing (`v1.1` & `v2`):** December 3 – December 8, 2026
- **Main Data Collection (`v3`):** December 8 – December 12, 2026
- **Final Report & Deliverables:** December 13–14, 2026
