# Machine Learning Practice: weekwise question mapping

The source corpus is the **43 official MLP papers** (quizzes and end-term exams, Jan 2022 to May 2026 terms) with **1227 questions**. The week PDFs keep **1125 questions**; **102 repeats** are left out because the same question appears in a newer paper. Original question numbers are kept in every question header (for example `Q209`).

## Syllabus

| Week | Official syllabus | Site title |
|---:|---|---|
| 1 | End-to-end machine learning project on scikit-learn | End-to-end ML project: data loading and exploration |
| 2 | End-to-end machine learning project on scikit-learn (Continued) | End-to-end ML project: data preprocessing and pipelines |
| 3 | Regression on scikit-learn - Linear regression, Gradient descent - batch and stochastic | Linear regression and gradient descent |
| 4 | Polynomial regression, Regularized models | Polynomial regression and regularized models |
| 5 | Logistic regression | Logistic regression |
| 6 | Classification on scikit-learn - Binary classifier | Binary classification |
| 7 | Classification on scikit-learn - Multiclass classifier | Multiclass classification, Naive Bayes and KNN |
| 8 | Support Vector Machines using scikit-learn | Support vector machines |
| 9 | Decision Trees, Ensemble Learning and Random Forests | Decision trees |
| 10 | Decision Trees, Ensemble Learning and Random Forests (Continued) | Ensemble learning and random forests |
| 11 | Neural networks models in scikit-learn | Neural networks in scikit-learn |
| 12 | Unsupervised learning | Unsupervised learning |

## Assignment rules

- Each question goes to the week of the main concept it tests, not to the exam it came from.
- Week 1: pandas, data loading, train/test split, EDA, the scikit-learn API and data snooping. Week 2: imputers, scalers, encoders, vectorizers, feature selection, PCA, Pipeline and ColumnTransformer.
- Week 3: LinearRegression, SGDRegressor, gradient descent, dummy models, regression metrics and cross-validation splitters. Week 4: polynomial features, Ridge/Lasso/ElasticNet and grid/randomized search.
- A grid search over a decision tree is placed in Week 9 and over a random forest in Week 10.
- Week 5: logistic regression. Week 6: Perceptron, RidgeClassifier, SGDClassifier and classification metrics. Week 7: multiclass/multilabel, Naive Bayes, KNN and large-scale learning (partial_fit, chunks).
- Week 8: SVM. Week 9: decision trees. Week 10: ensembles. Week 11: MLP neural networks, images and augmentation. Week 12: clustering, recommenders, similarity and time series.
- All sub-questions of one comprehension block stay in the same week, and the shared data is printed once, before the first of them.
- Questions, options, code, tables, figures and answer keys are copied from the official papers. Nothing is reworded; only page layout changes.

## Order inside a week

Newest exam first. Each exam heading gives the exam date (for example `2025 Apr13 ET (AN)`) or, where the date is not known, the term (for example `2023 Jan-Term Quiz-2`). Inside an exam, questions follow the original question numbers.

## Source papers

| Exam heading | Paper id | Questions | Kept |
|---|---|---:|---:|
| 2026 Sept13 ET (AN) | 2026-May_an | 29 | 29 |
| 2026 Sept13 ET (FN) | 2026-May_fn | 30 | 30 |
| 2026 May10 ET (AN) | 2026-Jan_an | 25 | 25 |
| 2026 May10 ET (FN) | 2026-Jan_fn | 25 | 25 |
| 2025 Dec21 ET (AN) | 2025-Sep_an | 30 | 30 |
| 2025 Dec21 ET (FN) | 2025-Sep_fn | 30 | 29 |
| 2025 Aug31 ET (AN) | 2025-May_an | 26 | 26 |
| 2025 Aug31 ET (FN) | 2025-May_fn | 26 | 25 |
| 2025 Apr13 ET (AN) | 2025-Jan_an | 30 | 30 |
| 2025 Apr13 ET (FN) | 2025-Jan_fn | 30 | 21 |
| 2025 Feb23 Quiz-1 | 2025-Jan_q1 | 20 | 19 |
| 2024 Dec22 ET (AN) | 2024-Sep_an | 38 | 38 |
| 2024 Dec01 Quiz-2 | 2024-Sep_q2 | 21 | 21 |
| 2024 Oct27 Quiz-1 | 2024-Sep_q1 | 22 | 22 |
| 2024 Sept01 ET (AN) | 2024-May_an | 37 | 32 |
| 2024 Sept01 ET (FN) | 2024-May_fn | 37 | 34 |
| 2024 Aug04 Quiz-2 | 2024-May_q2 | 22 | 21 |
| 2024 July07 Quiz-1 | 2024-May_q1 | 24 | 22 |
| 2024 Apr28 ET (FN) | 2024-Jan_fn | 39 | 34 |
| 2024 Mar24 Quiz-2 | 2024-Jan_q2 | 22 | 19 |
| 2024 Feb25 Quiz-1 | 2024-Jan_q1 | 24 | 16 |
| 2023 Dec24 ET (AN) | 2023-Sep_an | 37 | 36 |
| 2023 Dec24 ET (FN) | 2023-Sep_fn | 38 | 30 |
| 2023 Dec03 Quiz-2 | 2023-Sep_q2 | 23 | 22 |
| 2023 Oct29 Quiz-1 | 2023-Sep_q1 | 23 | 19 |
| 2023 Sept03 ET (AN) | 2023-May_an | 34 | 30 |
| 2023 Sept03 ET (FN) | 2023-May_fn | 34 | 21 |
| 2023 Aug06 Quiz-2 | 2023-May_q2 | 23 | 21 |
| 2023 July16 Quiz-1 | 2023-May_q1 | 24 | 21 |
| 2023 Apr30 ET (AN) | 2023-Jan_an | 36 | 34 |
| 2023 Apr30 ET (FN) | 2023-Jan_fn | 36 | 29 |
| 2023 Jan-Term Quiz-2 | 2023-Jan_q2 | 24 | 22 |
| 2023 Feb26 Quiz-1 | 2023-Jan_q1 | 23 | 20 |
| 2022 Dec11 ET (AN) | 2022-Sep_an | 38 | 37 |
| 2022 Dec11 ET (FN) | 2022-Sep_fn | 38 | 35 |
| 2022 Sep-Term Quiz-2 | 2022-Sep_q2 | 24 | 24 |
| 2022 Oct16 Quiz-1 | 2022-Sep_q1 | 20 | 19 |
| 2022 Aug07 ET | 2022-May_fn | 40 | 40 |
| 2022 July10 Quiz-2 | 2022-May_q2 | 21 | 21 |
| 2022 Jun05 Quiz-1 | 2022-May_q1 | 23 | 21 |
| 2022 Apr03 ET | 2022-Jan_fn | 40 | 36 |
| 2022 Jan-Term Quiz-2 | 2022-Jan_q2 | 21 | 19 |
| 2022 Jan-Term Quiz-1 | 2022-Jan_q1 | 20 | 20 |

## Questions per week

| Week | Topic | Questions |
|---:|---|---:|
| 1 | End-to-end ML project: data loading and exploration | 129 |
| 2 | End-to-end ML project: data preprocessing and pipelines | 187 |
| 3 | Linear regression and gradient descent | 124 |
| 4 | Polynomial regression and regularized models | 117 |
| 5 | Logistic regression | 35 |
| 6 | Binary classification | 118 |
| 7 | Multiclass classification, Naive Bayes and KNN | 114 |
| 8 | Support vector machines | 50 |
| 9 | Decision trees | 56 |
| 10 | Ensemble learning and random forests | 56 |
| 11 | Neural networks in scikit-learn | 45 |
| 12 | Unsupervised learning | 94 |
| | **Total** | **1125** |

## Repeats left out

A repeat has the same stem, data and options (sometimes in a different order) and the same correct answer. The newest copy is kept, except where an older copy has the correct key (see below).

| Week | Left out | Kept copy |
|---:|---|---|
| 1 | 2023 Oct29 Quiz-1 Q185 | 2024 Feb25 Quiz-1 Q200 |
| 1 | 2023 Feb26 Quiz-1 Q200 | 2024 Feb25 Quiz-1 Q201 |
| 1 | 2024 Sept01 ET (AN) Q358 | 2025 Apr13 ET (FN) Q67 |
| 1 | 2024 Sept01 ET (AN) Q359 | 2025 Apr13 ET (FN) Q68 |
| 1 | 2024 Sept01 ET (AN) Q361 | 2025 Apr13 ET (FN) Q69 |
| 1 | 2024 Feb25 Quiz-1 Q197 | 2025 Apr13 ET (AN) Q197 |
| 1 | 2024 Feb25 Quiz-1 Q198 | 2025 Apr13 ET (AN) Q198 |
| 2 | 2022 Dec11 ET (AN) Q193 | 2022 Dec11 ET (FN) Q193 |
| 2 | 2023 Sept03 ET (AN) Q248 | 2023 Dec03 Quiz-2 Q216 |
| 2 | 2023 Dec24 ET (FN) Q202 | 2024 Feb25 Quiz-1 Q215 |
| 2 | 2023 Aug06 Quiz-2 Q178 | 2024 Aug04 Quiz-2 Q141 |
| 2 | 2024 Feb25 Quiz-1 Q204 | 2024 Oct27 Quiz-1 Q46 |
| 2 | 2023 Dec24 ET (FN) Q176 | 2024 Oct27 Quiz-1 Q46 |
| 2 | 2024 Feb25 Quiz-1 Q199 | 2024 Oct27 Quiz-1 Q48 |
| 2 | 2023 July16 Quiz-1 Q204 | 2024 Oct27 Quiz-1 Q48 |
| 2 | 2024 Feb25 Quiz-1 Q216 | 2025 Feb23 Quiz-1 Q153 |
| 2 | 2023 Sept03 ET (FN) Q244 | 2025 Feb23 Quiz-1 Q153 |
| 2 | 2023 Oct29 Quiz-1 Q200 | 2025 Apr13 ET (AN) Q194 |
| 2 | 2025 Apr13 ET (FN) Q43 | 2025 Apr13 ET (AN) Q172 |
| 2 | 2024 Sept01 ET (FN) Q319 | 2025 Dec21 ET (FN) Q29 |
| 2 | 2023 Apr30 ET (AN) Q284 | 2025 Dec21 ET (FN) Q29 |
| 2 | 2025 Apr13 ET (FN) Q65 | 2025 Dec21 ET (FN) Q27 |
| 2 | 2024 Apr28 ET (FN) Q283 | 2025 Dec21 ET (FN) Q27 |
| 2 | 2024 Sept01 ET (AN) Q370 | 2025 Dec21 ET (FN) Q31 |
| 3 | 2023 Sept03 ET (FN) Q258 | 2023 Oct29 Quiz-1 Q202 |
| 3 | 2022 Jun05 Quiz-1 Q215 | 2023 Dec24 ET (FN) Q189 |
| 3 | 2023 Dec24 ET (FN) Q177 | 2024 Feb25 Quiz-1 Q205 |
| 3 | 2023 July16 Quiz-1 Q193 | 2024 Feb25 Quiz-1 Q208 |
| 3 | 2023 Oct29 Quiz-1 Q204 | 2024 July07 Quiz-1 Q152 |
| 3 | 2022 Oct16 Quiz-1 Q207 | 2024 July07 Quiz-1 Q152 |
| 3 | 2023 Oct29 Quiz-1 Q203 | 2024 July07 Quiz-1 Q151 |
| 3 | 2023 Feb26 Quiz-1 Q204 | 2024 Sept01 ET (FN) Q298 |
| 3 | 2024 July07 Quiz-1 Q156 | 2024 Oct27 Quiz-1 Q47 |
| 3 | 2024 Feb25 Quiz-1 Q207 | 2024 Oct27 Quiz-1 Q47 |
| 3 | 2024 July07 Quiz-1 Q154 | 2025 Feb23 Quiz-1 Q152 |
| 3 | 2023 July16 Quiz-1 Q206 | 2025 Feb23 Quiz-1 Q152 |
| 3 | 2024 Feb25 Quiz-1 Q214 | 2025 Feb23 Quiz-1 Q154 |
| 3 | 2025 Feb23 Quiz-1 Q151 | 2025 Aug31 ET (FN) Q171 |
| 3 | 2024 Sept01 ET (FN) Q303 | 2025 Aug31 ET (FN) Q171 |
| 3 | 2024 Mar24 Quiz-2 Q210 | 2025 Aug31 ET (FN) Q186 |
| 4 | 2022 Jun05 Quiz-1 Q211 | 2023 Oct29 Quiz-1 Q190 |
| 4 | 2023 Sept03 ET (FN) Q246 | 2024 Apr28 ET (FN) Q274 |
| 4 | 2023 Dec24 ET (FN) Q203 | 2024 Dec22 ET (AN) Q356 |
| 4 | 2023 Feb26 Quiz-1 Q205 | 2025 Feb23 Quiz-1 Q150 |
| 5 | 2023 Sept03 ET (FN) Q252 | 2024 Mar24 Quiz-2 Q216 |
| 6 | 2023 Apr30 ET (AN) Q283 | 2023 Aug06 Quiz-2 Q191 |
| 6 | 2022 Apr03 ET Q314 | 2023 Dec24 ET (AN) Q192 |
| 6 | 2023 Sept03 ET (AN) Q264 | 2024 Mar24 Quiz-2 Q214 |
| 6 | 2022 Jan-Term Quiz-2 Q82 | 2024 Aug04 Quiz-2 Q137 |
| 6 | 2024 Feb25 Quiz-1 Q212 | 2024 Oct27 Quiz-1 Q39 |
| 6 | 2024 Aug04 Quiz-2 Q134 | 2024 Dec01 Quiz-2 Q137 |
| 6 | 2024 Mar24 Quiz-2 Q207 | 2025 Aug31 ET (AN) Q3 |
| 7 | 2023 Sept03 ET (FN) Q262 | 2024 Mar24 Quiz-2 Q221 |
| 7 | 2023 Sept03 ET (FN) Q261 | 2024 Apr28 ET (FN) Q282 |
| 7 | 2023 Dec03 Quiz-2 Q194 | 2024 Aug04 Quiz-2 Q138 |
| 7 | 2023 Aug06 Quiz-2 Q177 | 2024 Aug04 Quiz-2 Q140 |
| 7 | 2023 Sept03 ET (AN) Q256 | 2024 Sept01 ET (FN) Q321 |
| 7 | 2023 Dec24 ET (AN) Q204 | 2024 Sept01 ET (FN) Q326 |
| 7 | 2024 Mar24 Quiz-2 Q212 | 2024 Sept01 ET (AN) Q368 |
| 7 | 2023 Apr30 ET (FN) Q261 | 2024 Sept01 ET (AN) Q368 |
| 7 | 2023 Apr30 ET (FN) Q282 | 2024 Sept01 ET (AN) Q388 |
| 7 | 2023 Apr30 ET (FN) Q277 | 2024 Sept01 ET (AN) Q389 |
| 7 | 2023 Apr30 ET (FN) Q283 | 2024 Sept01 ET (AN) Q390 |
| 7 | 2025 Apr13 ET (FN) Q47 | 2025 Apr13 ET (AN) Q176 |
| 7 | 2025 Apr13 ET (FN) Q50 | 2025 Apr13 ET (AN) Q179 |
| 7 | 2025 Apr13 ET (FN) Q52 | 2025 Apr13 ET (AN) Q181 |
| 7 | 2025 Apr13 ET (FN) Q53 | 2025 Apr13 ET (AN) Q182 |
| 7 | 2023 Sept03 ET (FN) Q239 | 2025 Apr13 ET (AN) Q187 |
| 8 | 2022 Jan-Term Quiz-2 Q97 | 2022 Apr03 ET Q318 |
| 8 | 2023 Jan-Term Quiz-2 Q195 | 2024 Aug04 Quiz-2 Q144 |
| 8 | 2023 Dec24 ET (FN) Q201 | 2024 Aug04 Quiz-2 Q142 |
| 8 | 2023 Apr30 ET (FN) Q284 | 2024 Sept01 ET (FN) Q322 |
| 8 | 2025 Apr13 ET (FN) Q59 | 2025 Apr13 ET (AN) Q189 |
| 9 | 2022 Dec11 ET (FN) Q196 | 2022 Dec11 ET (AN) Q195 |
| 9 | 2022 Dec11 ET (FN) Q190 | 2022 Dec11 ET (AN) Q190 |
| 9 | 2023 Dec24 ET (FN) Q206 | 2024 Apr28 ET (FN) Q277 |
| 9 | 2023 Sept03 ET (FN) Q267 | 2024 Apr28 ET (FN) Q266 |
| 9 | 2023 Dec24 ET (FN) Q194 | 2024 Sept01 ET (AN) Q376 |
| 9 | 2023 Apr30 ET (FN) Q272 | 2024 Sept01 ET (AN) Q377 |
| 9 | 2023 Jan-Term Quiz-2 Q186 | 2024 Sept01 ET (AN) Q371 |
| 10 | 2023 Sept03 ET (FN) Q266 | 2024 Apr28 ET (FN) Q269 |
| 10 | 2023 Dec24 ET (FN) Q196 | 2024 Sept01 ET (FN) Q315 |
| 10 | 2024 Sept01 ET (FN) Q316 | 2024 Sept01 ET (AN) Q378 |
| 10 | 2024 Apr28 ET (FN) Q268 | 2024 Dec22 ET (AN) Q351 |
| 10 | 2023 Sept03 ET (FN) Q265 | 2024 Dec22 ET (AN) Q351 |
| 10 | 2024 Apr28 ET (FN) Q267 | 2024 Dec22 ET (AN) Q352 |
| 10 | 2023 Sept03 ET (FN) Q268 | 2024 Dec22 ET (AN) Q352 |
| 10 | 2023 Sept03 ET (AN) Q280 | 2024 Dec22 ET (AN) Q352 |
| 10 | 2025 Apr13 ET (FN) Q54 | 2025 Apr13 ET (AN) Q183 |
| 10 | 2025 Apr13 ET (FN) Q61 | 2025 Apr13 ET (AN) Q190 |
| 10 | 2025 Aug31 ET (FN) Q192 | 2025 Aug31 ET (AN) Q23 |
| 11 | 2022 Apr03 ET Q321 | 2023 Dec24 ET (AN) Q211 |
| 11 | 2022 Apr03 ET Q322 | 2023 Dec24 ET (AN) Q212 |
| 11 | 2023 Sept03 ET (FN) Q255 | 2024 Apr28 ET (FN) Q261 |
| 11 | 2023 Apr30 ET (FN) Q279 | 2024 Sept01 ET (AN) Q385 |
| 11 | 2024 Sept01 ET (AN) Q391 | 2024 Dec22 ET (AN) Q361 |
| 12 | 2022 Dec11 ET (FN) Q192 | 2022 Dec11 ET (AN) Q192 |
| 12 | 2022 Apr03 ET Q292 | 2023 Dec24 ET (FN) Q192 |
| 12 | 2023 Sept03 ET (FN) Q241 | 2024 Apr28 ET (FN) Q260 |
| 12 | 2024 Apr28 ET (FN) Q263 | 2024 Sept01 ET (FN) Q311 |
| 12 | 2024 Apr28 ET (FN) Q262 | 2024 Sept01 ET (FN) Q310 |
| 12 | 2025 Dec21 ET (FN) Q12 | 2025 Dec21 ET (AN) Q23 |

## Key conflicts between copies

- **2022 Dec11 ET (FN) Q193** kept: same question as 2022-Sep_an|193 (options reordered); the AN paper's key marks 'CountVectorizer alleviates dependence...' and misses 'HashingVectorizer does not store vocabulary'; kept the FN copy whose key is correct
- **2024 Aug04 Quiz-2 Q144** kept: same as 2023-Jan_q2|195 whose key (large C underfits) is inverted; kept 2024 copy with correct key

## Notes printed in the PDFs

- **2023 Dec24 ET (AN) Q190** (Week 3): option (C) mentions salary and years of experience, which are not part of the question (as printed in the official paper); the official key (A, C) is printed as given, with a note.
