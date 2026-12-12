# 🎯 Lead Scoring Model: Finding X Education's Hot Leads

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Model](https://img.shields.io/badge/Model-Logistic_Regression-2EA44F?style=flat-square)

> A logistic regression model that gives every lead a 0 to 100 score, so the sales team calls the people most likely to buy first.

## 📌 Business problem

X Education sells online courses to working professionals. It gets plenty of leads, but only about **30% convert**. The CEO wants a way to find the "hot leads" and push conversion on that group towards **80%**.

## 📊 Data

- **9,240 leads**, **37 attributes**: lead origin and source, website visits, time on site, last activity, occupation, email and call preferences
- Target: `Converted` (1 = became a paying customer)

## 🛠️ Approach

1. **Clean:** handled missing values and placeholder categories, and dropped columns with little information.
2. **Prepare:** dummy-encoded categorical fields, split into train and test sets, and scaled numeric features.
3. **Model:** built a logistic regression in statsmodels and removed weak features step by step, using p-values and multicollinearity checks.
4. **Choose the cut-off:** compared accuracy, sensitivity and specificity across probability cut-offs and picked the point where they balance.
5. **Score:** converted the predicted probability into a 0 to 100 lead score.

## ✅ Results

| Metric | Train | Test |
| --- | --- | --- |
| Accuracy | 79.1% | 78.5% |
| Sensitivity (converted leads caught) | 79.3% | 78.0% |
| Specificity | 78.9% | 78.9% |
| ROC AUC | 0.86 | |

Train and test results are within about 1 point of each other, so the model generalises well.

## 🔍 What drives conversion

From the final model's coefficients:

| Raises the chance of converting | Lowers it |
| --- | --- |
| Lead came through the **Lead Add Form** | Lead is **unemployed** |
| More **time spent on the website** | Lead is a **student** |
| More **total visits** | Lead opted for **Do Not Email** |
| Last activity was a **phone conversation** or **SMS sent** | |
| Source is **Welingak Website** or **Olark Chat** | |

## 💡 Recommendations for the sales team

- **Call first:** leads scoring above the cut-off, especially Lead Add Form and Welingak leads who spend long on the site.
- **Follow up fast:** leads whose last activity was an SMS or phone call are warm, so contact them the same day.
- **Deprioritise:** Do Not Email leads, students and unemployed leads, unless capacity is free.

## 📁 Files

| File | What it is |
| --- | --- |
| `Lead Scoring Case study assignment (1).ipynb` | Full analysis and model |
| `lead_score_study_ppt_pdf.pdf` | Presentation for business stakeholders |
| `Summary.pdf` | One-page summary |
| `Assignment Subjective Questions.pdf` | Written answers on model choices |

---

**Gaurav Chaudhary** · Senior BI Data Analyst · [LinkedIn](https://www.linkedin.com/in/swarndata/) · [All projects](https://github.com/gauravdata007)
