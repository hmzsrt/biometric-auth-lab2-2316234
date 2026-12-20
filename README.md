# biometric-auth-lab2-2316234

# Lab 2 - Face System
Name: Hamza Mohammed
Student ID: 2316234

## Quiz answers
Q1: B  Q2: C  Q3: D  Q4: B
Q5: A  Q6: D  Q7: B  Q8: C
Q9: D  Q10: C  Q11: B  Q12: D
Q13: C  Q14: C  Q15: B  Q16: D

## My results
Genuine average score: 0.77
Impostor average score: -0.03
EER: 4.7% at threshold 0.48
Rank-1 accuracy: 90.0%
My threshold for a phone: 0.40 (FMR 8.41% FNMR 2.0%)
My threshold for a bank vault: 0.70 (FMR 0.28% FNMR 24.0%)

## Reflection (2 sentences each)
1. What was the most difficult step and how did you solve it?
The most difficult step was understanding why the face detector failed on tightly cropped images and how partial occlusions caused the pipeline to break. I solved this by examining how adding a border gives the Haar cascade enough background context to detect faces reliably, and by analyzing how missing facial features affect PCA reconstruction.

2. Why is identification (1:N) harder than verification (1:1)?
Verification only requires comparing a probe against one specific claimed template, keeping the false match rate low. Identification compares the probe against all N templates in the database, which multiplies the chances of a stranger getting a lucky high match score by pure chance.

3. Where could a face system like this be used, and what could go wrong (privacy, bias, wrong matches)?
A face system like this could be used for convenient device unlocking or low-security office attendance tracking. However, it can suffer from wrong matches due to lighting or pose changes, algorithmic bias across different demographic groups, and privacy risks if stored templates are leaked and reconstructed back into face images.
