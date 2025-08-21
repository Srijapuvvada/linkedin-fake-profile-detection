\# LinkedIn Fake Profile Detection 🔍



Detecting \*\*fake LinkedIn profiles\*\* using Machine Learning. The project simulates realistic, noisy data and builds a production-style pipeline with \*\*Random Forest\*\* (primary) and \*\*XGBoost\*\* (comparison), including evaluation and clear visuals.



\## 📦 Dataset (features)

Each row is a LinkedIn-like profile with:

\- `connections` (int)

\- `endorsements` (int)

\- `job\_history\_consistency` (float 0–1)

\- `num\_jobs` (int)

\- `experience\_years` (float)

\- `summary\_length` (int, characters)

\- `has\_profile\_pic` (0/1)

\- `language\_sentiment` (float, -1 to 1)

\- `is\_fake` (target: 0=Real, 1=Fake)



> The dataset was intentionally \*\*noised\*\* to create overlap between classes (e.g., some real profiles look sparse; some fakes look polished) so models don’t hit 100% unreal accuracy.



\## 🧠 Models

\- \*\*Random Forest\*\* (main model)  

\- \*\*XGBoost\*\* (comparison)



\## 📊 Results (on noisy dataset)

\- \*\*Random Forest\*\*: ~0.95 accuracy with balanced precision/recall  

\- \*\*XGBoost\*\*: ~0.94 accuracy  

\- Confusion matrices and ROC curves are included in the notebook for transparency.



\## 🗂 Repository Contents

\- `Linked In Profile Verification.ipynb` – full, step-by-step notebook (EDA → preprocessing → RF → XGB → metrics → visuals → conclusion)

\- (optional) `models/` – saved models if you choose to track them

\- `.gitignore` – keeps large/derived files out of git



\## ▶️ How to Run Locally

```bash

\# 1) (optional) create a virtual environment

python -m venv .venv

\# Windows:

.venv\\Scripts\\activate



\# 2) install dependencies

pip install -r requirements.txt



\# 3) launch the notebook

jupyter notebook "Linked In Profile Verification.ipynb"



