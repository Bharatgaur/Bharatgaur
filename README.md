<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Bharat%20Gaur&fontSize=62&fontColor=ffffff&fontAlignY=36&desc=Data%20Analyst%20%E2%86%92%20Data%20Scientist%20%7C%20ML%20Engineer&descSize=22&descAlignY=58&animation=fadeIn" alt="Bharat Gaur" />

<a href="https://github.com/Bharatgaur">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=00D9FF&center=true&vCenter=true&width=900&height=60&lines=Turning+raw+data+into+decisions+people+can+trust;Building+ML+pipelines+that+are+measured%2C+tested+and+documented;Python+%7C+SQL+%7C+Spark+%7C+TensorFlow+%7C+MLflow+%7C+Docker;M.S.+Computer+Science+(ML+%26+AI+Engineering)+%E2%80%94+IIT+Guwahati;Open+to+Data+Science+%7C+ML+%7C+AI+Engineer+roles+(Remote)" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/bharat-gaur/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://enchanting-gymnast-985.notion.site/Bharat-Gaur-b9178419ef3d4a428dc805b3c8fa0876"><img src="https://img.shields.io/badge/Portfolio-View-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.kaggle.com/rajdootbharatgaur"><img src="https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
<a href="mailto:bgaurbharat@gmail.com"><img src="https://img.shields.io/badge/Email-bgaurbharat%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/Experience-2.5%2B%20years%20in%20data%20analytics-2e75b6?style=flat-square" alt="Experience" />
<img src="https://img.shields.io/badge/Projects-10%20documented%20with%20measured%20results-2ea44f?style=flat-square" alt="Projects" />
<img src="https://img.shields.io/badge/Availability-Remote%20%7C%20Delhi%20NCR-orange?style=flat-square" alt="Availability" />

</div>

---

## About Me

I am a data analyst moving into **data science and machine learning engineering**. I started in analytics, MIS reporting and dashboarding, and I now build end-to-end ML systems: data preparation, modelling, evaluation, serving and automation.

What sets my work apart is how I treat results. For every project below I re-ran the code, checked it for **data leakage and train/serve mismatch**, fixed what I found, and published the **measured numbers together with the limitations**. When a metric turned out lower than first reported, the repository says so.

- 🎓 **M.S. in Computer Science (Machine Learning & AI Engineering)**, IIT Guwahati
- 📊 2.5+ years of experience in data analysis, MIS and BI reporting
- 🔎 Strong habit of validating models: baselines, leakage checks, per-class metrics, reproducible logs
- 🌍 Open to **remote roles** (Data Scientist, ML Engineer, AI Engineer, Data Analyst), including IST night-shift or US-overlap schedules

---

## What I Bring

<table>
<tr>
<td width="25%" valign="top">

### 📊 Analytics
SQL (star schema, window functions), Python, Excel, Power BI, Tableau, Looker Studio. KPI dashboards, automated reporting, EDA, RFM, hypothesis testing

</td>
<td width="25%" valign="top">

### 🤖 Machine Learning
Regression, classification, clustering, time-series forecasting, recommenders, class imbalance, model evaluation

</td>
<td width="25%" valign="top">

### 🧠 Deep Learning and LLMs
TensorFlow/Keras, CNNs, NLP, transfer learning, Hugging Face, QLoRA fine-tuning

</td>
<td width="25%" valign="top">

### ⚙️ Data and MLOps
PySpark and Spark ML, MLflow, FastAPI, Docker, GitHub Actions CI, Cloud Run, Kubernetes, Airflow, Jenkins, Flask

</td>
</tr>
</table>

---

## Featured Projects

Ordered by impact, strongest first. Every project has its code re-run, results measured and limitations written down in the README.

<table>
<tr>
<th align="left" width="24%">Project</th>
<th align="left" width="52%">What I built and what I measured</th>
<th align="left" width="24%">Stack</th>
</tr>

<tr>
<td valign="top">

🎯 **[term-deposit-targeting-service](https://github.com/Bharatgaur/term-deposit-targeting-service)**

</td>
<td valign="top">

Ranks bank clients by how likely they are to say yes to a term-deposit call. Uses a **time-based split** (train 2008, validate 2009, test 2010 used once) and drops the post-call duration column, which leaks the answer. **XGBoost: ROC-AUC 0.70 on validation and 0.67 on the 2010 test** (95% range 0.65 to 0.70), six runs compared in MLflow.<br/>
Served with **FastAPI** (input validation, 7 pytest tests), packaged in **Docker**, checked by **GitHub Actions CI** and auto-deployed to **Google Cloud Run** ([live demo](https://term-deposit-targeting-service-887655881501.asia-south2.run.app/docs)).<br/>
**Reported the weak spots in the model card:** most of the score comes from the campaign month, and predicted probabilities drift between years (30% predicted vs 52% actual in 2010), so scores are for ranking only.

</td>
<td valign="top">

`XGBoost` `MLflow` `FastAPI` `Docker` `GitHub Actions` `Cloud Run` `SHAP` `pytest`

</td>
</tr>

<tr>
<td valign="top">

📨 **[complaint-triage-assistant](https://github.com/Bharatgaur/complaint-triage-assistant)**

</td>
<td valign="top">

Reads a consumer financial complaint and returns a triage card: product category, confidence, a route-or-review suggestion and the five most similar past complaints. Built on **78K public CFPB complaint narratives** (March to July 2026), split by month so every test month is later than its training data. **TF-IDF + logistic regression: accuracy 0.81 and macro F1 0.74 on the July test** (95% range 0.80 to 0.82; majority-class guess 0.24), used once.<br/>
**Found and fixed duplicate-text leakage:** 8,381 identical texts had inflated the first scores, so everything was re-measured and the lower numbers are the ones reported. Confidence is informative: **44% of complaints auto-routed at 0.94 accuracy**, the rest go to a person. Sentence embeddings find the right category in the top 5 similar complaints for 92% of June cases.<br/>
**Weak spots listed in the README:** the suggested issue is right only about 4 in 10 times, some categories are hard (credit reporting, prepaid card), lightly edited copies may remain, and the demo runs locally (Streamlit), not as a hosted service.

</td>
<td valign="top">

`scikit-learn` `TF-IDF` `sentence-transformers` `Streamlit` `pandas` `Parquet`

</td>
</tr>

<tr>
<td valign="top">

🛍️ **[retail-sql-rfm-analytics](https://github.com/Bharatgaur/retail-sql-rfm-analytics)**

</td>
<td valign="top">

SQL star-schema pipeline over 9 Olist tables (**96K delivered orders**, 13.2M BRL) with a one-command rebuild and **10 pytest checks** (no lost orders, no duplicate fact rows, revenue reconciles to source). One index cut 200 customer lookups from 7.9 s to 0.017 s.<br/>
**RFM segmentation** (cross-checked with K-Means) shows 30% of customers give 58% of revenue. Late deliveries (8% of orders) average 2.6 stars against 4.3 on time (Mann-Whitney U, p < 0.001; association only, not proof of cause).<br/>
ARIMA(1,1,0) backtest: MAPE 6.9% against 8.5% for a naive forecast (suggestive only). Delivered a Power BI dashboard and an Excel pack reconciled to the SQL totals.

</td>
<td valign="top">

`SQL` `SQLite` `Python` `pytest` `Power BI` `statsmodels` `scikit-learn`

</td>
</tr>

<tr>
<td valign="top">

🎬 **[videogen](https://github.com/Bharatgaur/videogen)**

</td>
<td valign="top">

One English-learning video a day, end to end: **Gemini** writes the script, **Google Text-to-Speech** narrates it, **Whisper** times the captions, **FFmpeg** builds the video and the **YouTube API** schedules it. Runs on **GitHub Actions**, with duplicate-upload protection and 7 offline tests.<br/>
Renders one caption image per word instead of every frame: a 6.3-minute 720p video in 77 s on 2 cores (test audio).<br/>
**Limit:** scripts are published without an automatic fact check.

</td>
<td valign="top">

`Gemini API` `Text-to-Speech` `faster-whisper` `FFmpeg` `YouTube API` `GitHub Actions` `pytest`

</td>
</tr>

<tr>
<td valign="top">

✈️ **[voyage-analytics-mlops](https://github.com/Bharatgaur/voyage-analytics-mlops)**

</td>
<td valign="top">

Flight-price regression, gender classification and hotel recommendation behind a Flask API in Docker, with MLflow experiment tracking.<br/>
Wrote a Jenkins pipeline, Airflow DAGs and Kubernetes manifests (written and reviewed; not run in production).<br/>
**Found and fixed target leakage** (a price feature derived from the target) and added 18 pytest tests.

</td>
<td valign="top">

`MLflow` `Docker` `Kubernetes` `Airflow` `Jenkins` `Flask` `pytest`

</td>
</tr>

<tr>
<td valign="top">

🤖 **[industrygpt-llm-chatbot](https://github.com/Bharatgaur/industrygpt-llm-chatbot)**

</td>
<td valign="top">

Fine-tuned **TinyLlama-1.1B with 4-bit QLoRA** on 58 education Q&A pairs (Colab T4) and compared it with the base model: ROUGE-1 **0.38 vs 0.33** on 5 held-out examples.<br/>
Documented hallucination failures openly; the README states the small-data limits.

</td>
<td valign="top">

`Transformers` `PEFT / QLoRA` `bitsandbytes` `TRL` `Streamlit`

</td>
</tr>

<tr>
<td valign="top">

🏬 **[retail-store-optimization](https://github.com/Bharatgaur/retail-store-optimization)**

</td>
<td valign="top">

Weekly demand forecasting on **421K store-department records** (SARIMA, Random Forest, XGBoost). **XGBoost cut RMSE by about 24%** against a last-week baseline.<br/>
Segmented 45 stores with K-Means and hierarchical clustering and analysed department co-movement for cross-selling.

</td>
<td valign="top">

`XGBoost` `ARIMA` `K-Means` `mlxtend` `scikit-learn`

</td>
</tr>

<tr>
<td valign="top">

⚡ **[bank-marketing-spark-ml](https://github.com/Bharatgaur/bank-marketing-spark-ml)**

</td>
<td valign="top">

PySpark pipeline on 4,521 bank-marketing records: EDA, feature engineering, logistic regression, decision tree and random forest, evaluated on a held-out test set against a majority-class baseline.<br/>
**Found that call duration leaked the answer**: removing it moved ROC-AUC from about 0.92 to **0.70**, and the repo reports the honest figure. Also fixed a wrong decision-tree AUC evaluation.<br/>
Structured Streaming demo (window, watermark) and HDFS/Hive scripts; both are labelled as a demo and as not run on a cluster.

</td>
<td valign="top">

`PySpark` `Spark ML` `Structured Streaming` `HDFS` `Hive`

</td>
</tr>

<tr>
<td valign="top">

🧠 **[deepfer-emotion-recognition](https://github.com/Bharatgaur/deepfer-emotion-recognition)**

</td>
<td valign="top">

Benchmarked a custom CNN against MobileNetV2 and VGG16 on FER-2013 (7 classes). **The custom CNN won: 60% validation accuracy and 0.56 macro F1**, versus 52% and 51% for the transfer-learning models.<br/>
Fixed an augmentation bug that turned training images white, handled imbalance with class weights, and built a real-time webcam demo with face detection.

</td>
<td valign="top">

`TensorFlow` `Keras` `OpenCV` `Streamlit` `Flask`

</td>
</tr>

<tr>
<td valign="top">

🛒 **[deepcsat-customer-satisfaction](https://github.com/Bharatgaur/deepcsat-customer-satisfaction)**

</td>
<td valign="top">

Neural network on 85,907 support tickets: 17 structured features plus 302 text features (TF-IDF and sentiment) for a 5-class CSAT target.<br/>
**Removed target leakage** (agent averages computed on test data), made preprocessing fit on training data only, and **proved serving matches training on all 319 features**.<br/>
Honest result: 54% accuracy and 0.27 macro F1 on a heavily imbalanced target (always predicting the top class scores 69%); the README presents it as a pipeline and audit project.

</td>
<td valign="top">

`TensorFlow` `Keras` `NLP` `TF-IDF` `Flask`

</td>
</tr>
</table>

---

## How I Work

| Principle | In practice |
|---|---|
| **Measure first** | Baselines, per-class metrics and PR-AUC where the target is imbalanced; no headline number without a baseline |
| **Hunt for leakage** | Splits happen before any fitting; features that are unknown at prediction time are removed |
| **Train and serve alike** | The same preprocessing in training and in the API, checked row by row |
| **Reproducible evidence** | Logs, metrics files and pinned library versions committed next to the code |
| **Honest documentation** | READMEs list measured results, known limitations and what was not run |

---

## Technical Skills

**Languages and Data**

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white" alt="SQL" />
<img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
</p>

**BI and Visualisation**

<p>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
<img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
<img src="https://img.shields.io/badge/Looker_Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white" alt="Looker Studio" />
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel" />
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly" />
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib" />
<img src="https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge" alt="Seaborn" />
</p>

**Machine Learning and Deep Learning**

<p>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/XGBoost-006400?style=for-the-badge" alt="XGBoost" />
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
<img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
</p>

**Big Data and Distributed Computing**

<p>
<img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark" />
<img src="https://img.shields.io/badge/Hadoop-66CCFF?style=for-the-badge&logo=apachehadoop&logoColor=black" alt="Hadoop" />
<img src="https://img.shields.io/badge/Apache_Hive-FDEE21?style=for-the-badge&logo=apachehive&logoColor=black" alt="Hive" />
</p>

**MLOps, APIs and Cloud**

<p>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow" />
<img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Cloud_Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Run" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</p>

**Cloud:** Google Cloud Run (live deployment), Google Colab (GPU training), AWS fundamentals

**Statistics and Methods:** hypothesis testing, A/B testing, confidence intervals, Monte Carlo simulation, regularisation, cross-validation, hyper-parameter tuning, class-imbalance handling, anomaly detection, PCA, model explainability

---

## Experience

| Role | Organisation | Period | Highlights |
|---|---|---|---|
| **Data Analyst** | Samatrix Consulting Pvt. Ltd., Gurugram | Jul 2025 to present | Analyses business data with Python and SQL; builds validated, analysis-ready datasets; automates recurring reports and dashboards; turns findings into recommendations for business teams |
| **Data Analyst / MIS Executive** | Moozza Footwear LLP, Bahadurgarh | Jul 2024 to Jun 2025 | Sales and inventory analysis that guided purchasing decisions; automated MIS reports and KPI dashboards for real-time visibility |
| **QA/QC Engineer** | ARC Infratech | 2022 to 2024 | Quality-inspection data analysis |
| **Supply Chain Engineer** | Shaurya Plastic Molding Works | 2018 to 2022 | Inventory and demand data analysis |

---

## Education and Certifications

- 🎓 **M.S. in Computer Science, Machine Learning & AI Engineering:** IIT Guwahati
- 🎓 **B.Tech in Mechanical Engineering:** Aligarh College of Engineering & Technology
- 📜 **Certified in Full Stack Data Science and Advanced Data Science & AI**

---

## GitHub Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Bharatgaur&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Bharatgaur&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

</div>

---

<div align="center">

## Let's Connect

I am looking for **Data Scientist, ML Engineer, AI Engineer or Data Analyst** roles. Remote-friendly, including night-shift and US-overlap schedules.

<a href="https://www.linkedin.com/in/bharat-gaur/"><img src="https://img.shields.io/badge/LinkedIn-Message_me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:bgaurbharat@gmail.com"><img src="https://img.shields.io/badge/Email-Write_to_me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://enchanting-gymnast-985.notion.site/Bharat-Gaur-b9178419ef3d4a428dc805b3c8fa0876"><img src="https://img.shields.io/badge/Portfolio-Open-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.kaggle.com/rajdootbharatgaur"><img src="https://img.shields.io/badge/Kaggle-Follow-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=Bharatgaur&label=Profile%20views&color=2e75b6&style=flat-square" alt="Profile views" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="footer" />

</div>
