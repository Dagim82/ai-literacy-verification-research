The Relationship Between AI Literacy and University Students’ Verification of AI-Generated Academic Information
> \*\*Group Research Project\*\*  
> \*\*Course:\*\* Research and Technical Writing  
> \*\*Section:\*\* 1  
> \*\*Instructor:\*\* Ermias Abebe  
> \*\*Department:\*\* Department of Information Systems  
> \*\*College:\*\* College of Natural and Computational Sciences  
> \*\*Institution:\*\* Addis Ababa University  

📌 Project Overview
This repository documents the end-to-end execution, empirical data, analysis scripts, and deliverables for the academic research project: "The Relationship Between AI Literacy and University Students’ Verification of AI-Generated Academic Information".
Generative artificial intelligence tools (such as ChatGPT) are increasingly integrated into undergraduate academic workflows for drafting, summarization, and literature searching. However, large language models frequently produce inaccurate content, fabrications, and hallucinated citations. This study examines the relationship between students' AI literacy—measured across four dimensions: awareness, usage, evaluation, and ethics—and their verification behavior regarding AI-generated academic information.
The study employs a quantitative, cross-sectional correlational survey design targeting undergraduate students at Addis Ababa University who use generative AI in their academic work.
---
📝 Abstract
The rapid adoption of generative AI tools in higher education has changed how university students access, understand, and use academic information. These tools are useful for learning, but they can also generate inaccurate, misleading, or fabricated information, which makes verifying AI-generated content an important academic skill. This study examined the relationship between AI literacy (awareness, usage, evaluation, and ethics) and the verification of AI-generated academic information among undergraduate students at Addis Ababa University, using a structured questionnaire analysed in JASP through descriptive statistics, reliability analysis, correlation, ANOVA, and multiple regression. Overall AI literacy was only weakly related to verification, and the Evaluation dimension showed the clearest (small) positive association. See Summary of Findings and the full report in `report/`.
Keywords: Artificial Intelligence, AI Literacy, AI-Generated Academic Information, Information Verification, University Students.
---
👥 Group Members & Roles
No.	Full Name	Student ID
1	Meles Dejene	UGR/5052/17
2	Blen Tsegaye	UGR/6274/17
3	Dagim Yeneneh	UGR/0986/17
4	Dawit Nigussie	UGR/4605/17
5	Elilta Workineh	UGR/4170/17
> The repository owner is \*\*Dagim Yeneneh\*\* (GitHub: `Dagim82`). Add each member's specific role (for example: instrument design, data collection, analysis, writing) in this table if your instructor requires it.
---
🎯 Research Questions & Objectives

Research Questions

RQ1: What is the relationship between university students’ AI literacy (overall and in its four dimensions of awareness, usage, evaluation, and ethics) and their verification of AI-generated academic information?
RQ2: Do students’ verification practices differ across levels of AI literacy (low, moderate, high), and which AI-literacy dimension is the strongest predictor of verification after accounting for year of study, field of study, and frequency of AI use?

General Objective

To examine the relationship between AI literacy and university students’ verification of AI-generated academic information.

Specific Objectives

Measure the levels of AI literacy (awareness, usage, evaluation, ethics) and the verification practices of university students.
Determine the strength and direction of the association between AI literacy, overall and by dimension, and verification of AI-generated academic information.
Compare verification practices among students with low, moderate, and high AI literacy.
Identify which AI-literacy dimension best predicts verification after controlling for year of study, field of study, and frequency of AI use.
Provide evidence that can inform decisions by universities and lecturers on AI-literacy education and verification guidance.
---
---
📁 Repository Structure
Organized in strict accordance with the course research project requirements:
```text
/
├── proposal/          # Approved research proposal and study design documentation
├── instruments/       # Structured questionnaires, AI literacy tests, and verification scales
├── pilot-study/       # Pilot testing datasets, reliability checks, and revision notes
├── data/              # Cleaned, anonymized survey response data (CSV, Excel)
├── analysis/          # Statistical analysis scripts, JASP files, outputs, and model logs
├── report/            # Drafts and final research report (PDF, Word, Markdown)
├── presentation/      # Defense presentation slides (PowerPoint / PDF)
├── meeting-notes/     # Weekly group meeting minutes and sprint logs
├── references/        # Literature sources, citation database (APA 7th edition)
└── README.md          # Project overview, group information, and reproduction steps
```
---
📄 Documents Added
File	Folder	What it is for
`instrument\_v2.md`	`instruments/`	The revised questionnaire and consent form (second version). It has background questions, 12 situation-based AI literacy questions, and 8 verification questions.
`scoring\_key\_v2.md`	`instruments/`	How to score each answer and the plan for analysing the results. For researchers only; do not show it to participants.
`pilot\_change\_log.md`	`pilot-study/`	The problems found in the first version (v1.1) of the questionnaire and the changes made in the second version.
`data\_collection\_record.md`	`data/`	When and how the questionnaire was shared, who shared it, and how many responses came in.
`AI\_Literacy\_Verification\_Final\_Report.md`	`report/`	Markdown version of the final research report (the Word/PDF versions are the official submission).
> \*\*Note:\*\* `scoring\_key\_v2.md` should not be visible to participants. Keep this repository private until data collection ends.
> \*\*Which questionnaire version was analysed?\*\* The final report analyses the \*\*first-version (v1.1) responses collected on Dec 4–5\*\*: 8 AI-literacy knowledge questions (2 per dimension, scored 0–8) and 5 verification items (`Verif1`–`Verif5`, scored 1–5). Version 2 (12 literacy questions, 8 verification questions) is the revised instrument produced after the pilot. State clearly in `data/data\_collection\_record.md` which version each dataset came from.
---
🛠️ Methodology
Item	Detail
Research design	Quantitative, cross-sectional, correlational survey
Population	Undergraduate students at Addis Ababa University who have used generative AI for academic purposes
Planned sample	$N = 150$ (Cochran formula, 95% confidence level, ±8% margin of error)
Final sample	144 valid responses (6 of the 150 intended responses were not usable); no missing values in the analysed variables
Instrument	Structured questionnaire: background questions, AI-literacy knowledge questions (awareness, usage, evaluation, ethics), and self-reported verification items
AI-literacy score	0–8 (one point per correct answer; two questions per dimension). Groups: low (0–2), moderate (3–5), high (6–8)
Verification score	Mean of five items, range 1–5
Analysis	Descriptive statistics, Cronbach’s alpha, Spearman/Pearson/Kendall correlations, one-way ANOVA (with Kruskal-Wallis check), multiple linear regression
Significance level	α = 0.05
Referencing standard	APA 7th Edition
---
💻 Software & Downloads
Tool	Purpose	Download
JASP (free, open-source)	All statistical analysis in this project (reliability, descriptives, correlation, ANOVA, regression)	Download JASP → https://jasp-stats.org/download/
JASP is available for Windows, macOS, and Linux. Install the latest stable version and open the `.jasp` files in `analysis/`.
Record the JASP version you used (for example: `JASP 0.xx.x`) in `analysis/` so results can be reproduced exactly.
Data files are provided as CSV/Excel in `data/`, and both can be opened directly in JASP.
---
📊 Summary of Findings
Results are based on 144 valid responses.
Respondents: 70.1% male (101) and 29.9% female (43); mostly third-year (34.7%) and second-year (31.3%) students; Information Systems was the largest department (34.0%). About two thirds (66.0%) used generative AI often or very often.
Scores: Mean AI literacy was 3.12 out of 8 (SD = 1.93) and mean verification was 2.73 out of 5 (SD = 0.70). Students used AI heavily but scored low on knowledge and checked AI output only moderately.
Reliability: Cronbach’s alpha was .563 (AI literacy) and .617 (verification), both modest.
Research question	Test	Result
RQ1 – Overall AI literacy vs. verification	Spearman correlation	ρ = .099, p = .238 (weak, not significant)
RQ1 – Evaluation dimension vs. verification	Spearman correlation	ρ = .188, p = .024 (small positive; unadjusted for multiple tests)
RQ1 – Awareness, Usage, Ethics	Spearman correlation	Not significant (ρ = .087, .013, .071)
RQ2 – Verification across low / moderate / high groups	One-way ANOVA	F(2, 141) = 3.66, p = .028, η² = .049 (small effect). Means: low 2.72, moderate 2.62, high 3.09
RQ2 – Strongest predictor of verification	Multiple regression	Model not significant (R² = .128, adjusted R² = .010, F(17, 126) = 1.08, p = .376). No predictor was significant; Evaluation had the largest coefficient (b = 0.150, p = .111)
Overall conclusion: In this sample, AI literacy as measured here is at most weakly related to how often students report checking AI-generated information, and the ability to evaluate AI output is the dimension most related to verification.
---
⚠️ Limitations
Cross-sectional design: shows association only, not cause and effect.
Self-reported verification: students may over- or under-state how often they check AI output.
Measurement: the questionnaire was built by the research group and not independently validated; reliability was modest (alpha .563 and .617), and each dimension has only two questions.
Sample: one university, 144 students, mostly male and Information Systems students, so results may not generalise.
Statistical power and multiple tests: with 144 students only correlations of about r = .23 or larger could be reliably detected, and the significant Evaluation result is unadjusted for multiple comparisons.
---
🔬 Reproducing the Analysis
Clone this repository:
```bash
   git clone https://github.com/Dagim82/ai-literacy-verification-research.git
   cd ai-literacy-verification-research
   ```
Download and install JASP.
Datasets and codebooks are located in `/data`.
Open the `.jasp` project files located in `/analysis` to inspect and reproduce the statistical tests (reliability, correlations, ANOVA comparisons, and regression models).
To rebuild from the raw CSV instead, load the file in JASP and apply the scoring rules in `instruments/scoring\_key\_v2.md` (researchers only).
---
🔒 Data, Privacy & Ethics
Participation was voluntary and responses are used for academic purposes only.
The dataset contains no names or personal identifiers; only coded research variables.
`scoring\_key\_v2.md` must stay hidden from participants, and the repository should remain private until data collection ends.
The questionnaire includes a consent form (see `instruments/`).
---
🗓️ Project Timeline
Date	Milestone
Nov 25, 2026	Repository setup and link submission
Dec 4–5, 2026	First-version questionnaire shared and responses collected
Dec 5, 2026	Revised questionnaire (v2), scoring key, pilot change log, and data collection record added
Dec 13, 2026	Final research report and deliverables submitted
---
