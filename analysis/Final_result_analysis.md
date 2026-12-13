# Results Tables 

## Table 1. Participant characteristics 

|Variable|Category|n|%|
|-|-|-|-|
|Gender|Female|43|29.9|
||Male|101|70.1|
|Year of study|First|25|17.4|
||Second|45|31.3|
||Third|50|34.7|
||Fourth|18|12.5|
||Fifth|6|4.2|
|Frequency of generative AI use|Rarely|10|6.9|
||Sometimes|39|27.1|
||Often|62|43.1|
||Very often|33|22.9|
|Department|Information Systems|49|34.0|
||Biology|21|14.6|
||Chemistry|18|12.5|
||Computer Science|17|11.8|
||Mathematics|9|6.3|
||Statistics|8|5.6|
||Geology|6|4.2|
||Social Science|5|3.5|
||Other|5|3.5|
||Engineering|3|2.1|
||Sport Science|2|1.4|
||Health Science|1|0.7|

AI tools used (Dataset; multiple answers allowed, so percentages exceed 100): ChatGPT 93 (64.6%), Google Gemini 75 (52.1%), Claude 51 (35.4%), Microsoft Copilot 50 (34.7%), DeepSeek 23 (16.0%), Grok 18 (12.5%), Perplexity 15 (10.4%).



## Table 2. AI literacy scores 



|Score|Possible range|Mean|SD|Median|Min|Max|
|-|-|-|-|-|-|-|
|Awareness (Q1-Q2)|0-2|0.68|0.72|1|0|2|
|Usage (Q3-Q4)|0-2|0.81|0.73|1|0|2|
|Evaluation (Q5-Q6)|0-2|0.88|0.74|1|0|2|
|Ethics (Q7-Q8)|0-2|0.74|0.71|1|0|2|
|Overall AI literacy (Q1-Q8)|0-8|3.12|1.93|3|0|8|

AI literacy groups (JASP-final): Low (0-2) n = 62 (43.1%); Moderate (3-5) n = 61 (42.4%); High (6-8) n = 21 (14.6%). Cutoffs are equal-width thirds of the 0-8 range, set after viewing the score distribution.

Percent answering each question correctly (Dataset): Q1 31.9 (n = 46); Q2 36.1 (52); Q3 41.7 (60); Q4 39.6 (57); Q5 41.7 (60); Q6 46.5 (67); Q7 41.7 (60); Q8 32.6 (47).

## Table 3. Verification practices 

|Item|Mean|SD|Median|Alpha if item dropped|
|-|-|-|-|-|
|Verif1|2.49|1.17|3|.553|
|Verif2|3.03|1.03|3|.574|
|Verif3|2.70|1.12|3|.495|
|Verif4|2.82|1.07|3|.555|
|Verif5|2.61|1.14|3|.627|
|**Overall verification score (mean of 5 items)**|**2.73**|**0.70**|2.70||

Scale: 1 = Never to 5 = Always. Cronbach's alpha = .617, 95% CI \[.505, .730] (JASP-final). This is modest. Alpha rises only slightly (.627) if Verif5 is dropped, so all five items are kept.

Response percentages (Dataset), Never / Rarely / Sometimes / Often / Always:

|Item|1|2|3|4|5|
|-|-|-|-|-|-|
|Verif1|28.5|18.1|33.3|16.7|3.5|
|Verif2|9.7|15.3|44.4|23.6|6.9|
|Verif3|16.7|26.4|32.6|18.8|5.6|
|Verif4|13.2|21.5|41.7|17.4|6.2|
|Verif5|21.5|21.5|36.1|16.0|4.9|

## 

## Table 4. Correlations with verification score, N = 144 



|AI literacy|Pearson r|p|95% CI|Spearman rho|p|95% CI|
|-|-|-|-|-|-|-|
|Overall|.126|.133|\[-.076, .306]|.099|.238|\[-.085, .264]|
|Awareness|.106|.206|\[-.054, .233]|.087|.301|\[-.072, .215]|
|Usage|-.015|.855|\[-.174, .184]|.013|.877|\[-.139, .201]|
|Evaluation|.181|.030|\[.020, .375]|.188|.024|\[.022, .374]|
|Ethics|.062|.458|\[-.080, .215]|.071|.397|\[-.066, .229]|

Note: confidence intervals in this export are bootstrapped from 144 replicates. Increase the replicates to 1000 in JASP and re-export before submitting, because the intervals will shift slightly.



## Table 5. Verification score by AI literacy group

## &#x20;

|Group|n|Mean|SD|
|-|-|-|-|
|Low (0-2)|62|2.72|0.69|
|Moderate (3-5)|61|2.62|0.63|
|High (6-8)|21|3.09|0.82|

One-way ANOVA: F(2, 141) = 3.66, p = .028, eta squared = .049.

Levene p about .44; Tukey, Moderate vs High p about .02, Low vs High about .09, Low vs Moderate about .71; Welch F about 2.82, p about .07; Kruskal-Wallis p about .04. The ANOVA result is borderline and is not stable across methods, so report it as tentative.



## Table 6. Regression predicting verification score 



**Model A: overall AI literacy.** R-squared = .106, adjusted R-squared = .009, F(14, 129) = 1.09, p = .375. Overall AI literacy: b = 0.05, p = .16 (not significant). Controls: year of study, frequency of AI use, department.

**Model B: four dimensions.** R-squared = .128, adjusted R-squared = .010, F(17, 126) = 1.08, p = .376. Controls: year of study, frequency of AI use, department.



|Predictor|b|95% CI|p|
|-|-|-|-|
|Evaluation|0.150|\[-0.035, 0.334]|.111|
|AI-use frequency|-0.134|\[-0.277, 0.010]|.067|
|Usage|-0.108|\[-0.295, 0.079]|.257|
|Ethics|0.060|\[-0.120, 0.240]|.511|
|Awareness|0.057|\[-0.130, 0.244]|.545|
|Year of study|0.032|\[-0.084, 0.148]|.589|

Neither model is significant, and no predictor is individually significant. Evaluation has the largest standardized coefficient, but its interval includes zero, so it cannot be named the strongest predictor with confidence. Several departments have 1-5 students, so department coefficients are unreliable.

## 

