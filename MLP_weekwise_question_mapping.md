# Machine Learning Practice: weekwise question mapping

The source corpus is the **43 official MLP papers** (quizzes and end-term exams, Jan 2022 to May 2026 terms) with **1227 questions**. The week PDFs keep **1068 questions**; **159 repeats** are left out because another paper has the same question. Original question numbers are kept in every question header (for example `Q209`).

## PYQ audit — 22 December 2026

All 43 papers were compared again with the site, question by question.

- **Missing papers:** none found; every MLP paper available in the archive is included.
- **Repeats:** 64 more repeats were found and left out, mostly a question typed in one paper and photographed in another. 7 questions left out earlier turned out to be different and were put back. The PDFs now have 1,068 questions.
- **Text:** in some 2022 to 2026 questions, inline code words were printed in the wrong order or without spaces, powers and subscripts were flat, and in five questions the next exam section's title was attached to the last option. These now match the papers.
- **Answers:** keys are the official ones and none was changed.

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
| 2025 Aug31 ET (AN) | 2025-May_an | 26 | 25 |
| 2025 Aug31 ET (FN) | 2025-May_fn | 26 | 26 |
| 2025 Apr13 ET (AN) | 2025-Jan_an | 30 | 30 |
| 2025 Apr13 ET (FN) | 2025-Jan_fn | 30 | 22 |
| 2025 Feb23 Quiz-1 | 2025-Jan_q1 | 20 | 19 |
| 2024 Dec22 ET (AN) | 2024-Sep_an | 38 | 38 |
| 2024 Dec01 Quiz-2 | 2024-Sep_q2 | 21 | 21 |
| 2024 Oct27 Quiz-1 | 2024-Sep_q1 | 22 | 21 |
| 2024 Sept01 ET (AN) | 2024-May_an | 37 | 32 |
| 2024 Sept01 ET (FN) | 2024-May_fn | 37 | 33 |
| 2024 Aug04 Quiz-2 | 2024-May_q2 | 22 | 20 |
| 2024 July07 Quiz-1 | 2024-May_q1 | 24 | 21 |
| 2024 Apr28 ET (FN) | 2024-Jan_fn | 39 | 33 |
| 2024 Mar24 Quiz-2 | 2024-Jan_q2 | 22 | 17 |
| 2024 Feb25 Quiz-1 | 2024-Jan_q1 | 24 | 15 |
| 2023 Dec24 ET (AN) | 2023-Sep_an | 37 | 35 |
| 2023 Dec24 ET (FN) | 2023-Sep_fn | 38 | 28 |
| 2023 Dec03 Quiz-2 | 2023-Sep_q2 | 23 | 22 |
| 2023 Oct29 Quiz-1 | 2023-Sep_q1 | 23 | 18 |
| 2023 Sept03 ET (AN) | 2023-May_an | 34 | 27 |
| 2023 Sept03 ET (FN) | 2023-May_fn | 34 | 15 |
| 2023 Aug06 Quiz-2 | 2023-May_q2 | 23 | 19 |
| 2023 July16 Quiz-1 | 2023-May_q1 | 24 | 18 |
| 2023 Apr30 ET (AN) | 2023-Jan_an | 36 | 32 |
| 2023 Apr30 ET (FN) | 2023-Jan_fn | 36 | 16 |
| 2023 Jan-Term Quiz-2 | 2023-Jan_q2 | 24 | 19 |
| 2023 Feb26 Quiz-1 | 2023-Jan_q1 | 23 | 16 |
| 2022 Dec11 ET (AN) | 2022-Sep_an | 38 | 36 |
| 2022 Dec11 ET (FN) | 2022-Sep_fn | 38 | 32 |
| 2022 Sep-Term Quiz-2 | 2022-Sep_q2 | 24 | 24 |
| 2022 Oct16 Quiz-1 | 2022-Sep_q1 | 20 | 20 |
| 2022 Aug07 ET | 2022-May_fn | 40 | 39 |
| 2022 July10 Quiz-2 | 2022-May_q2 | 21 | 21 |
| 2022 Jun05 Quiz-1 | 2022-May_q1 | 23 | 20 |
| 2022 Apr03 ET | 2022-Jan_fn | 40 | 30 |
| 2022 Jan-Term Quiz-2 | 2022-Jan_q2 | 21 | 20 |
| 2022 Jan-Term Quiz-1 | 2022-Jan_q1 | 20 | 20 |

## Questions per week

| Week | Topic | Questions |
|---:|---|---:|
| 1 | End-to-end ML project: data loading and exploration | 127 |
| 2 | End-to-end ML project: data preprocessing and pipelines | 174 |
| 3 | Linear regression and gradient descent | 115 |
| 4 | Polynomial regression and regularized models | 110 |
| 5 | Logistic regression | 34 |
| 6 | Binary classification | 114 |
| 7 | Multiclass classification, Naive Bayes and KNN | 114 |
| 8 | Support vector machines | 43 |
| 9 | Decision trees | 52 |
| 10 | Ensemble learning and random forests | 56 |
| 11 | Neural networks in scikit-learn | 41 |
| 12 | Unsupervised learning | 88 |
| | **Total** | **1068** |

## Repeats left out

A repeat asks the same thing about the same data and has the same correct answer; the options may be in a different order or worded slightly differently. A question with different numbers, code, data or a different ask is kept. The newest copy is kept, except where an older copy has the correct key (see below).

| Week | Left out | Kept copy |
|---:|---|---|
| 1 | 2023 Feb26 Quiz-1 Q213 | 2023 Dec24 ET (FN) Q197 |
| 1 | 2023 Feb26 Quiz-1 Q200 | 2024 Feb25 Quiz-1 Q201 |
| 1 | 2023 Oct29 Quiz-1 Q185 | 2024 Feb25 Quiz-1 Q200 |
| 1 | 2023 Apr30 ET (FN) Q255 | 2024 Sept01 ET (AN) Q363 |
| 1 | 2024 Sept01 ET (AN) Q359 | 2025 Apr13 ET (FN) Q68 |
| 1 | 2024 Sept01 ET (AN) Q361 | 2025 Apr13 ET (FN) Q69 |
| 1 | 2024 Feb25 Quiz-1 Q194 | 2025 Apr13 ET (AN) Q196 |
| 1 | 2024 Feb25 Quiz-1 Q197 | 2025 Apr13 ET (AN) Q197 |
| 1 | 2024 Feb25 Quiz-1 Q198 | 2025 Apr13 ET (AN) Q198 |
| 2 | 2022 Dec11 ET (AN) Q193 | 2022 Dec11 ET (FN) Q193 |
| 2 | 2022 Dec11 ET (FN) Q203 | 2022 Dec11 ET (AN) Q207 |
| 2 | 2023 Sept03 ET (AN) Q248 | 2023 Dec03 Quiz-2 Q216 |
| 2 | 2023 Dec24 ET (FN) Q182 | 2023 Dec24 ET (AN) Q180 |
| 2 | 2023 Feb26 Quiz-1 Q206 | 2024 Feb25 Quiz-1 Q209 |
| 2 | 2023 Dec24 ET (FN) Q202 | 2024 Feb25 Quiz-1 Q215 |
| 2 | 2023 Apr30 ET (FN) Q263 | 2024 Mar24 Quiz-2 Q213 |
| 2 | 2023 Aug06 Quiz-2 Q178 | 2024 Aug04 Quiz-2 Q141 |
| 2 | 2023 Feb26 Quiz-1 Q196 | 2024 Sept01 ET (FN) Q299 |
| 2 | 2023 Apr30 ET (FN) Q281 | 2024 Sept01 ET (AN) Q387 |
| 2 | 2023 July16 Quiz-1 Q204 | 2024 Oct27 Quiz-1 Q48 |
| 2 | 2023 Dec24 ET (FN) Q176 | 2024 Oct27 Quiz-1 Q46 |
| 2 | 2023 Oct29 Quiz-1 Q183 | 2024 Oct27 Quiz-1 Q44 |
| 2 | 2024 Feb25 Quiz-1 Q199 | 2024 Oct27 Quiz-1 Q48 |
| 2 | 2024 Feb25 Quiz-1 Q204 | 2024 Oct27 Quiz-1 Q46 |
| 2 | 2023 Sept03 ET (FN) Q244 | 2025 Feb23 Quiz-1 Q153 |
| 2 | 2023 July16 Quiz-1 Q190 | 2025 Feb23 Quiz-1 Q163 |
| 2 | 2024 Feb25 Quiz-1 Q216 | 2025 Feb23 Quiz-1 Q153 |
| 2 | 2024 July07 Quiz-1 Q143 | 2025 Feb23 Quiz-1 Q148 |
| 2 | 2023 Sept03 ET (FN) Q247 | 2025 Apr13 ET (AN) Q172 |
| 2 | 2023 Sept03 ET (FN) Q248 | 2025 Apr13 ET (AN) Q173 |
| 2 | 2023 Oct29 Quiz-1 Q200 | 2025 Apr13 ET (AN) Q194 |
| 2 | 2025 Apr13 ET (FN) Q43 | 2025 Apr13 ET (AN) Q172 |
| 2 | 2023 Apr30 ET (AN) Q284 | 2025 Dec21 ET (FN) Q29 |
| 2 | 2024 Apr28 ET (FN) Q283 | 2025 Dec21 ET (FN) Q27 |
| 2 | 2024 Sept01 ET (AN) Q370 | 2025 Dec21 ET (FN) Q31 |
| 2 | 2024 Sept01 ET (FN) Q319 | 2025 Dec21 ET (FN) Q29 |
| 2 | 2025 Apr13 ET (FN) Q65 | 2025 Dec21 ET (FN) Q27 |
| 3 | 2023 Sept03 ET (FN) Q258 | 2023 Oct29 Quiz-1 Q202 |
| 3 | 2022 Jun05 Quiz-1 Q215 | 2023 Dec24 ET (FN) Q189 |
| 3 | 2023 July16 Quiz-1 Q193 | 2024 Feb25 Quiz-1 Q208 |
| 3 | 2023 Dec24 ET (FN) Q177 | 2024 Feb25 Quiz-1 Q205 |
| 3 | 2023 July16 Quiz-1 Q202 | 2024 July07 Quiz-1 Q157 |
| 3 | 2023 Oct29 Quiz-1 Q203 | 2024 July07 Quiz-1 Q151 |
| 3 | 2023 Oct29 Quiz-1 Q204 | 2024 July07 Quiz-1 Q152 |
| 3 | 2023 Feb26 Quiz-1 Q204 | 2024 Sept01 ET (FN) Q298 |
| 3 | 2023 Apr30 ET (FN) Q257 | 2024 Sept01 ET (AN) Q365 |
| 3 | 2023 Apr30 ET (FN) Q258 | 2024 Sept01 ET (AN) Q366 |
| 3 | 2023 Apr30 ET (FN) Q275 | 2024 Sept01 ET (AN) Q382 |
| 3 | 2022 Jun05 Quiz-1 Q208 | 2024 Dec01 Quiz-2 Q140 |
| 3 | 2023 July16 Quiz-1 Q195 | 2025 Feb23 Quiz-1 Q149 |
| 3 | 2023 July16 Quiz-1 Q206 | 2025 Feb23 Quiz-1 Q152 |
| 3 | 2024 Feb25 Quiz-1 Q207 | 2025 Feb23 Quiz-1 Q149 |
| 3 | 2024 Feb25 Quiz-1 Q214 | 2025 Feb23 Quiz-1 Q154 |
| 3 | 2024 July07 Quiz-1 Q154 | 2025 Feb23 Quiz-1 Q152 |
| 3 | 2024 July07 Quiz-1 Q156 | 2025 Feb23 Quiz-1 Q149 |
| 3 | 2024 Oct27 Quiz-1 Q47 | 2025 Feb23 Quiz-1 Q149 |
| 3 | 2023 Feb26 Quiz-1 Q207 | 2025 Aug31 ET (FN) Q171 |
| 3 | 2023 Jan-Term Quiz-2 Q181 | 2025 Aug31 ET (FN) Q186 |
| 3 | 2024 Mar24 Quiz-2 Q210 | 2025 Aug31 ET (FN) Q186 |
| 3 | 2024 Sept01 ET (FN) Q303 | 2025 Aug31 ET (FN) Q171 |
| 3 | 2025 Feb23 Quiz-1 Q151 | 2025 Aug31 ET (FN) Q171 |
| 4 | 2022 Dec11 ET (AN) Q203 | 2022 Dec11 ET (FN) Q199 |
| 4 | 2022 Jun05 Quiz-1 Q211 | 2023 Oct29 Quiz-1 Q190 |
| 4 | 2022 Apr03 ET Q288 | 2023 Dec24 ET (AN) Q198 |
| 4 | 2023 Apr30 ET (FN) Q266 | 2024 Mar24 Quiz-2 Q209 |
| 4 | 2023 Sept03 ET (FN) Q246 | 2024 Apr28 ET (FN) Q274 |
| 4 | 2024 Aug04 Quiz-2 Q125 | 2024 Sept01 ET (FN) Q302 |
| 4 | 2023 Apr30 ET (FN) Q270 | 2024 Sept01 ET (AN) Q372 |
| 4 | 2023 Dec24 ET (FN) Q203 | 2024 Dec22 ET (AN) Q356 |
| 4 | 2023 Feb26 Quiz-1 Q205 | 2025 Feb23 Quiz-1 Q150 |
| 4 | 2024 Sept01 ET (AN) Q383 | 2025 Dec21 ET (AN) Q28 |
| 5 | 2022 Aug07 ET Q251 | 2023 Dec03 Quiz-2 Q199 |
| 5 | 2023 Sept03 ET (FN) Q252 | 2024 Mar24 Quiz-2 Q216 |
| 5 | 2023 Dec03 Quiz-2 Q209 | 2024 Dec01 Quiz-2 Q146 |
| 6 | 2022 Dec11 ET (FN) Q182 | 2022 Dec11 ET (AN) Q206 |
| 6 | 2023 Apr30 ET (AN) Q283 | 2023 Aug06 Quiz-2 Q191 |
| 6 | 2022 Apr03 ET Q314 | 2023 Dec24 ET (AN) Q192 |
| 6 | 2023 Sept03 ET (AN) Q264 | 2024 Mar24 Quiz-2 Q214 |
| 6 | 2022 Jan-Term Quiz-2 Q82 | 2024 Aug04 Quiz-2 Q137 |
| 6 | 2023 Sept03 ET (FN) Q259 | 2024 Sept01 ET (FN) Q324 |
| 6 | 2024 Feb25 Quiz-1 Q212 | 2024 Oct27 Quiz-1 Q39 |
| 6 | 2024 Aug04 Quiz-2 Q134 | 2024 Dec01 Quiz-2 Q137 |
| 6 | 2023 Jan-Term Quiz-2 Q176 | 2025 Dec21 ET (AN) Q20 |
| 6 | 2024 Mar24 Quiz-2 Q207 | 2025 Dec21 ET (AN) Q20 |
| 6 | 2025 Aug31 ET (AN) Q3 | 2025 Dec21 ET (AN) Q20 |
| 7 | 2023 Sept03 ET (FN) Q261 | 2024 Apr28 ET (FN) Q282 |
| 7 | 2023 Sept03 ET (FN) Q262 | 2024 Apr28 ET (FN) Q273 |
| 7 | 2024 Mar24 Quiz-2 Q221 | 2024 Apr28 ET (FN) Q273 |
| 7 | 2023 Aug06 Quiz-2 Q177 | 2024 Aug04 Quiz-2 Q140 |
| 7 | 2023 Sept03 ET (AN) Q256 | 2024 Sept01 ET (FN) Q321 |
| 7 | 2023 Dec24 ET (AN) Q204 | 2024 Sept01 ET (FN) Q326 |
| 7 | 2023 Apr30 ET (FN) Q261 | 2024 Sept01 ET (AN) Q368 |
| 7 | 2023 Apr30 ET (FN) Q276 | 2024 Sept01 ET (AN) Q384 |
| 7 | 2023 Apr30 ET (FN) Q277 | 2024 Sept01 ET (AN) Q389 |
| 7 | 2023 Apr30 ET (FN) Q282 | 2024 Sept01 ET (AN) Q388 |
| 7 | 2023 Apr30 ET (FN) Q283 | 2024 Sept01 ET (AN) Q390 |
| 7 | 2024 Mar24 Quiz-2 Q212 | 2024 Sept01 ET (AN) Q368 |
| 7 | 2023 Sept03 ET (FN) Q239 | 2025 Apr13 ET (AN) Q187 |
| 7 | 2025 Apr13 ET (FN) Q47 | 2025 Apr13 ET (AN) Q176 |
| 7 | 2025 Apr13 ET (FN) Q52 | 2025 Apr13 ET (AN) Q181 |
| 7 | 2025 Apr13 ET (FN) Q53 | 2025 Apr13 ET (AN) Q182 |
| 7 | 2023 Sept03 ET (FN) Q238 | 2025 Dec21 ET (FN) Q30 |
| 8 | 2022 Apr03 ET Q307 | 2022 Sep-Term Quiz-2 Q219 |
| 8 | 2022 Dec11 ET (FN) Q188 | 2022 Dec11 ET (AN) Q189 |
| 8 | 2023 Dec24 ET (FN) Q205 | 2023 Dec24 ET (AN) Q193 |
| 8 | 2023 Sept03 ET (AN) Q250 | 2024 Mar24 Quiz-2 Q211 |
| 8 | 2023 Sept03 ET (AN) Q275 | 2024 Mar24 Quiz-2 Q223 |
| 8 | 2023 Sept03 ET (FN) Q263 | 2024 Apr28 ET (FN) Q272 |
| 8 | 2023 Jan-Term Quiz-2 Q193 | 2024 Aug04 Quiz-2 Q142 |
| 8 | 2023 Jan-Term Quiz-2 Q195 | 2024 Aug04 Quiz-2 Q144 |
| 8 | 2023 Dec24 ET (AN) Q187 | 2024 Aug04 Quiz-2 Q142 |
| 8 | 2023 Dec24 ET (FN) Q201 | 2024 Aug04 Quiz-2 Q142 |
| 8 | 2023 Apr30 ET (FN) Q284 | 2024 Sept01 ET (FN) Q322 |
| 8 | 2024 Mar24 Quiz-2 Q217 | 2024 Sept01 ET (AN) Q369 |
| 8 | 2025 Apr13 ET (FN) Q59 | 2025 Apr13 ET (AN) Q189 |
| 9 | 2022 Dec11 ET (FN) Q190 | 2022 Dec11 ET (AN) Q190 |
| 9 | 2022 Dec11 ET (FN) Q196 | 2022 Dec11 ET (AN) Q195 |
| 9 | 2023 Aug06 Quiz-2 Q187 | 2023 Dec24 ET (FN) Q183 |
| 9 | 2023 Apr30 ET (AN) Q275 | 2023 Dec24 ET (AN) Q199 |
| 9 | 2023 Aug06 Quiz-2 Q195 | 2023 Dec24 ET (AN) Q208 |
| 9 | 2023 Sept03 ET (FN) Q267 | 2024 Apr28 ET (FN) Q266 |
| 9 | 2023 Dec24 ET (FN) Q206 | 2024 Apr28 ET (FN) Q277 |
| 9 | 2023 Apr30 ET (FN) Q273 | 2024 Sept01 ET (FN) Q314 |
| 9 | 2023 Apr30 ET (FN) Q271 | 2024 Sept01 ET (AN) Q376 |
| 9 | 2023 Apr30 ET (FN) Q285 | 2024 Sept01 ET (AN) Q392 |
| 9 | 2023 Jan-Term Quiz-2 Q186 | 2024 Sept01 ET (AN) Q371 |
| 9 | 2023 Dec24 ET (FN) Q194 | 2024 Sept01 ET (AN) Q376 |
| 10 | 2023 Sept03 ET (FN) Q266 | 2024 Apr28 ET (FN) Q269 |
| 10 | 2024 Sept01 ET (FN) Q316 | 2024 Sept01 ET (AN) Q378 |
| 10 | 2023 Sept03 ET (AN) Q280 | 2024 Dec22 ET (AN) Q352 |
| 10 | 2023 Sept03 ET (FN) Q265 | 2024 Dec22 ET (AN) Q351 |
| 10 | 2023 Sept03 ET (FN) Q268 | 2024 Dec22 ET (AN) Q352 |
| 10 | 2024 Apr28 ET (FN) Q267 | 2024 Dec22 ET (AN) Q352 |
| 10 | 2024 Apr28 ET (FN) Q268 | 2024 Dec22 ET (AN) Q351 |
| 10 | 2025 Apr13 ET (FN) Q54 | 2025 Apr13 ET (AN) Q183 |
| 10 | 2025 Apr13 ET (FN) Q61 | 2025 Apr13 ET (AN) Q190 |
| 10 | 2023 Dec24 ET (FN) Q196 | 2025 Dec21 ET (FN) Q28 |
| 10 | 2024 Sept01 ET (FN) Q315 | 2025 Dec21 ET (FN) Q28 |
| 11 | 2022 Apr03 ET Q294 | 2023 Dec24 ET (FN) Q186 |
| 11 | 2022 Apr03 ET Q295 | 2023 Dec24 ET (FN) Q190 |
| 11 | 2022 Apr03 ET Q321 | 2023 Dec24 ET (AN) Q211 |
| 11 | 2022 Apr03 ET Q322 | 2023 Dec24 ET (AN) Q212 |
| 11 | 2023 Sept03 ET (FN) Q255 | 2024 Apr28 ET (FN) Q261 |
| 11 | 2023 Apr30 ET (AN) Q285 | 2024 Sept01 ET (AN) Q385 |
| 11 | 2023 Apr30 ET (FN) Q279 | 2024 Sept01 ET (AN) Q385 |
| 11 | 2023 Apr30 ET (FN) Q288 | 2024 Dec22 ET (AN) Q361 |
| 11 | 2024 Sept01 ET (AN) Q391 | 2024 Dec22 ET (AN) Q361 |
| 12 | 2022 Dec11 ET (FN) Q192 | 2022 Dec11 ET (AN) Q192 |
| 12 | 2022 Apr03 ET Q292 | 2023 Dec24 ET (FN) Q192 |
| 12 | 2022 Apr03 ET Q283 | 2023 Dec24 ET (AN) Q200 |
| 12 | 2022 Apr03 ET Q284 | 2023 Dec24 ET (AN) Q181 |
| 12 | 2023 Sept03 ET (FN) Q241 | 2024 Apr28 ET (FN) Q260 |
| 12 | 2024 Apr28 ET (FN) Q262 | 2024 Sept01 ET (FN) Q310 |
| 12 | 2024 Apr28 ET (FN) Q263 | 2024 Sept01 ET (FN) Q311 |
| 12 | 2024 Apr28 ET (FN) Q265 | 2024 Sept01 ET (FN) Q312 |
| 12 | 2023 Sept03 ET (FN) Q269 | 2024 Dec22 ET (AN) Q340 |
| 12 | 2023 Apr30 ET (FN) Q287 | 2025 Apr13 ET (AN) Q192 |
| 12 | 2023 Sept03 ET (AN) Q266 | 2025 Apr13 ET (AN) Q185 |
| 12 | 2025 Dec21 ET (FN) Q12 | 2025 Dec21 ET (AN) Q23 |

## Key conflicts between copies

- **2022 Dec11 ET (FN) Q193** kept, not the AN copy (Q193): the AN key marks "CountVectorizer alleviates any dependence" and leaves out "HashingVectorizer does not store vocabulary".
- **2022 Dec11 ET (FN) Q199** kept, not the AN copy (Q203): only the FN key matches the printed data.
- **2024 Aug04 Quiz-2 Q144** kept; the key of the older copy (2023 Jan-Term Quiz-2 Q195) is inverted.

## Source notes printed in the PDFs

The official key is always shown as printed. In 30 questions the printed code or data does not agree with it (or part of the paper is missing); a short "Source note" says so under the key.

| Week | Question | Note |
|---:|---|---|
| 2 | 2023 Sept03 ET (FN) Q240 | the two sentences have 16 different words, so the code prints (2, 16). |
| 2 | 2023 Apr30 ET (AN) Q269 | test_size=0.7 in option (A) puts 70% of the data in the test set, not in the training set. |
| 2 | 2023 Apr30 ET (FN) Q265 | the official paper prints no code for option (A); it is blank in the source paper. The official key marks (A). |
| 3 | 2025 Dec21 ET (FN) Q24 | with the printed data, 5W₁ + 3W₂ = 2 and W₂ = (3/5)W₁ give W₁ = 5/17 ≈ 0.294, which is outside the official range. |
| 3 | 2024 July07 Quiz-1 Q153 | test_size=0.3 of 10 samples gives 3 test and 7 training samples, which matches option (B). |
| 3 | 2023 Dec24 ET (AN) Q190 | option (C) mentions salary and years of experience, which are not part of this question (as printed in the official paper). The official key is kept as printed. |
| 3 | 2023 Dec24 ET (FN) Q204 | (F) cannot be printed either: each training split leaves out two neighbouring values. |
| 3 | 2023 July16 Quiz-1 Q194 | with warm_start=True, fit starts from the previous weights; it does not discard them. |
| 4 | 2023 Dec24 ET (FN) Q193 | alpha is the strength of the L2 penalty, so a larger alpha means stronger regularization, which is option (B). |
| 6 | 2024 Oct27 Quiz-1 Q39 | SGDClassifier also accepts loss='squared_error', so (A) is valid too. |
| 6 | 2023 Dec24 ET (AN) Q185 | loss='hinge' gives a linear SVM; logistic regression needs loss='log_loss'. So (B) does not hold for the printed code. |
| 6 | 2023 Jan-Term Quiz-2 Q188 | a precision-recall curve normally has recall on the X-axis and precision on the Y-axis, which is option (D) in place of (A). |
| 6 | 2022 Dec11 ET (AN) Q183 | loss='perceptron' is the perceptron loss, option (E). A linear SVM uses loss='hinge'. |
| 6 | 2022 Dec11 ET (AN) Q196 | (B) is also incorrect: a diagonal ROC line with AUC 0.5 is a random classifier, not an effective one. |
| 6 | 2022 Dec11 ET (FN) Q212 | the printed matrix gives accuracy 0.9889 and, for class 1, precision 0.9620 and recall 0.9235. No option has all three values, which is option (D). |
| 6 | 2022 Apr03 ET Q302 | scikit-learn's Perceptron predicts the positive class only when the decision function is greater than 0, which is option (A). The two differ only for points exactly on the boundary. |
| 7 | 2023 Dec24 ET (FN) Q200 | (B) is also generally true: a very small n_neighbors makes KNN overfit. |
| 7 | 2023 Apr30 ET (AN) Q273 | a larger n_neighbors gives a smoother boundary, so model2 (n_neighbors=5) is smoother, option (B). |
| 7 | 2022 Apr03 ET Q312 | iter starts at 1 and increases once for each of the 10 chunks, so the last line prints 11. The number of chunks is 10. |
| 8 | 2023 Apr30 ET (AN) Q266 | clf.support_ holds the indices of the support vectors, option (D). The vectors themselves are in clf.support_vectors_. |
| 8 | 2022 Dec11 ET (AN) Q209 | the test point is nearest to [10, 10], which belongs to class 0, so the code gives array([0]), option (D). |
| 8 | 2022 Apr03 ET Q306 | [1, 0] is itself a training point with label 2, and the fitted NuSVC predicts [2], option (D). |
| 8 | 2022 Jan-Term Quiz-2 Q86 | the point [-2, 2] lies on the same side as [0, 1] (class 1), which matches option (A). |
| 9 | 2026 May10 ET (FN) Q6 | 24 counts the cross-validation fits (6 combinations × 4 folds). With the default refit=True, the best model is trained once more. |
| 9 | 2024 Sept01 ET (AN) Q392 | in (D) the right child would have 3 samples, fewer than min_samples_leaf = 4, so that split cannot happen. Only (A) fits the printed code. |
| 9 | 2022 Dec11 ET (AN) Q210 | statement 3 includes clustering, which is not what a decision tree model is used for, and statement 4 is true. That gives 2 and 4, option (D). |
| 10 | 2023 Dec24 ET (FN) Q195 | the average probabilities are about 0.517 for class 0 and 0.483 for class 1, which gives class 0, option (A). |
| 10 | 2022 Dec11 ET (AN) Q215 | the task asks for a learning rate from 0.2 to 2.0 in steps of 0.2, but every option prints np.linspace(0.1, 1.0, 10). |
| 12 | 2025 Dec21 ET (FN) Q26 | the cosine similarity of the printed vectors is 5/√70 ≈ 0.598, just below the official range. |
| 12 | 2023 Dec24 ET (AN) Q194 | agglomerative and divisive are types of hierarchical clustering, not K-means, so (D) is the true statement in place of (C). |
