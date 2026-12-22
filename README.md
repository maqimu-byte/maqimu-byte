# Hi, I'm Qianmeng (Laura) Ma 👋

**Master of AI student at Seneca Polytechnic (Toronto) · CLU® · 7 years in life insurance and estate planning**

I'm building machine-learning skills on top of a quantitative background (Applied Mathematics in Economics & Finance, University of Toronto) and hands-on industry experience. As a licensed life insurance advisor, I've spent years on needs analysis, term life recommendations and estate planning, so I know where the data comes from, how decisions get made and what clients actually need explained.

🎯 **Looking for a co-op starting May 2027** in **AI risk, governance and compliance**, **AI for insurance and finance**, or **applied research**.

---

### 🔨 Projects

| Project | What it is | Status |
|---|---|---|
| [**canada-mortality-forecasting**](https://github.com/maqimu-byte/canada-mortality-forecasting) | Lee-Carter vs. gradient boosting for forecasting Canadian death rates (StatCan, 1980–2024), with a 10-year backtest and a term-life pricing case study. **Finding:** assuming mortality would keep improving under-priced 10-year term by ~22% for a 40-year-old man; model choice mattered far less | ✅ Analysis complete |
| [**life-insurance-needs-ai**](https://github.com/maqimu-byte/life-insurance-needs-ai) | Tested capital-needs engine (pydantic, 31 unit tests) plus an LLM layer that turns meeting notes into a fact-find and drafts explanations, with a checker that verifies every number. **Evaluated two Claude models on 14 synthetic clients:** extraction got the coverage amount right in 55 of 56 cases; the evaluation exposed an income-wording error in up to 10/14 drafts, traced to my engine's wording, fixed, and re-tested to 0/14. [**Live web app**](https://laura-needs-analysis.streamlit.app/) | ✅ Complete |
| [**credit-card-fraud-detection**](https://github.com/maqimu-byte/credit-card-fraud-detection) | Five classifiers, including two neural networks, on 120,000 card transactions with 9.5% fraud (average precision 0.674 vs. 0.095 baseline). **Finding:** lowering the alert threshold catches 302 more frauds for 506 more false alerts, so the right setting depends on business cost | ✅ Complete |
| [**telco-churn-prediction**](https://github.com/maqimu-byte/telco-churn-prediction) | Churn model for 7,043 telecom customers (ROC-AUC 0.843; MAI103 group project), with an imbalance and augmentation study and a leakage demonstration; a close analogue of insurance lapse prediction | ✅ Complete |
| [**used-vehicle-ml**](https://github.com/maqimu-byte/used-vehicle-ml) | Two MAI101 assignments: price regression (test R² ≈ 0.93) and an imbalanced "sells on schedule" classifier with leak-free pipelines | ✅ Complete |
<!-- COURSE PROJECTS: uncomment each row once its repo is made public
| [**perceptron-gd-from-scratch**](https://github.com/maqimu-byte/perceptron-gd-from-scratch) | Perceptron and gradient descent in NumPy: why linear models solve OR but not XOR | ✅ Complete |
-->

### 🧰 Skills

- **Languages and tools:** Python, pandas, NumPy, scikit-learn, SciPy, matplotlib, seaborn, Jupyter, Git
- **Machine learning:** regression and classification, neural networks (MLP), data cleaning and EDA, leak-free pipelines, cross-validation and tuning, imbalanced data (class weights, SMOTE), model evaluation (ROC/PR-AUC, bootstrap CIs), error analysis
- **Forecasting and model risk:** mortality modelling (Lee-Carter), time-based backtesting against benchmarks, validation windows, permutation importance
- **Applied LLMs:** structured extraction with schema validation, output verification, evaluation harnesses, pydantic, pytest
- **Domain:** life insurance (term products, client fact-finding, needs analysis, pricing), estate planning, financial mathematics, OSFI E-23 model risk

### 🎓 Education and credentials

- **Master of Artificial Intelligence**, Seneca Polytechnic, Toronto (expected December 2027); President's Honour List, Fall 2026
- **BSc, Applied Mathematics in Economics and Finance**, University of Toronto, 2018
- **CLU®** (Chartered Life Underwriter)

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/laura-ma-clu-993069135/)
