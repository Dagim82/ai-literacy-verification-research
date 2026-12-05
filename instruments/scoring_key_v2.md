## Scoring Key:&#32;

Applies to `instrument_v2.md`.&#32;

## Section B: AI Literacy&#32;

Each answer is scored 1 (basic) to 4 (expert). In the questionnaire document the options are listed in order 1 to 4.

| Item | Dimension | 1 = Basic | 2 = Intermediate | 3 = Advanced | 4 = Expert |
| --- | --- | --- | --- | --- | --- |
| Question 1 | Awareness | "single best website answer" | "written by an AI system that combines patterns" | "AI guess built from different online sources" | "text summary created from online patterns without human fact checking" |
| Question 2 | Awareness | "faster internet connection" | "writes fresh responses each time" | "predicts the next likely words one by one" | "word patterns and probability rather than looking up fixed facts" |
| Question 3 | Awareness | "understands the real meaning ... human teacher" | "built in digital dictionary" | "predicts patterns of words based on millions" | "calculates word relationships ... imitates human thinking" |
| Question 4 | Usage | "type the title and ask the AI to tell me everything" | "upload or paste the text and ask the AI to summarize" | "pull out only the research method" | "read the paper section by section" |
| Question 5 | Usage | "accept the general outline" | "click regenerate" | "rewrite my request by adding my course level" | "guide the AI step by step" |
| Question 6 | Usage | "paste the question, copy the final answer" | "show the step by step solution" | "show the AI my own attempt first" | "use the AI like a tutor" |
| Question 7 | Evaluation | "copy the references directly" | "quickly look over the author names" | "search for each title on Google Scholar" | "find the full original papers" |
| Question 8 | Evaluation | "trust them completely" | "mostly trust them" | "stay cautious because AI can make up" | "treat AI numbers as unverified guesses" |
| Question 9 | Evaluation | "assume the summary is completely neutral" | "read it carefully to see if the wording sounds emotional" | "AI reflects biases from its training data" | "compare the summary against several peer reviewed sources" |
| Question 10 | Ethics | "names, phone numbers, and locations, into any free public AI chatbot" | "then delete the chat history" | "Remove all names, phone numbers, and personal details from the notes" | "check whether the AI platform saves prompts" |
| Question 11 | Ethics | "without mentioning AI" | "tell a friend I used AI" | "short note at the end of my assignment" | "naming the tool I used" |
| Question 12 | Ethics | "AI company's fault" | "Only the teammate who used the AI" | "Because all of our names are on the report" | "All group members are responsible for every claim" |

### Scores

- **AI literacy score:** mean of all 12 AI literacy questions, range 1.00-4.00.&#32;
- **Subscales:** Awareness (questions 1-3), Usage (questions 4-6), Evaluation (questions 7-9), Ethics (questions 10-12), each the mean of three questions.
- **Descriptive levels:** 1.00-1.75 Basic | 1.76-2.50 Intermediate | 2.51-3.25 Advanced | 3.26-4.00 Expert. These equal-width bands are a convention, so say so in the report.
- **Sensitivity check:** Questions 7 and 8 ask about checking references and statistics, which overlaps with the verification questions. Report the main result with all 12 questions and again with questions 7 and 8 removed. If the results differ, discuss it.

## Section C: Verification (8 items)

- Coding: Never = 1, Rarely = 2, Sometimes = 3, Often = 4, Always = 5.
- **Verification score:** mean of all 8 verification questions, range 1.00-5.00.

## Section A (background) coding

- Gender, age group, year of study, department: categorical, keep the labels as text.
- How often AI is used (background question 5): Never = 1 ... Very Often = 5. Respondents who answer "Never" have not used AI, so check eligibility and exclude them if the study requires prior use. Record each exclusion in the codebook.
- AI tools used (background question 6): one column per tool (1 = selected, 0 = not selected), plus a free-text "Other" column.

## Analysis plan

1. Remove non-consent and ineligible rows, and log them in the codebook.
2. Descriptive: demographics, AI literacy score, subscales, verification score (mean, standard deviation, range).
3. Reliability: Cronbach's alpha (a measure of how consistently the questions work together) for the 12 AI literacy questions and for the 8 verification questions (state the small-sample limitation).
4. Main test: check whether students with higher AI literacy scores also tend to have higher verification scores (this is called a correlation). Google Forms saves each answer as text, so first convert every answer to its number in Google Sheets (using the option wording in the table above and the Never-to-Always scale), then average each respondent's scores. Sheets has no built-in Spearman function: rank each score column with RANK.AVG, then run CORREL on the two rank columns to get Spearman's rho. Running CORREL directly on the scores gives Pearson's r, which is acceptable if both scores are roughly bell-shaped (normally distributed). Get the p-value from the t-statistic using T.DIST.2T, where t = r x square root of ((n - 2) / (1 - r squared)). Report the correlation value, the p-value (how likely a result this strong is to appear by chance), the number of respondents (n) and a scatterplot (in Sheets: Insert, then Chart, then Scatter chart).
5. Optional: correlations for each subscale with the verification score, and a median split into high/low AI literacy and high/low verification to describe profiles.

## Limitations to state in the report

- The 12 AI literacy questions are researcher-developed, not a validated scale.
- Higher options can look more socially desirable, and expert options are longer. Shuffling reduces but does not remove this.
- Verification is self-reported.
- Small sample, one university, mostly one department.
