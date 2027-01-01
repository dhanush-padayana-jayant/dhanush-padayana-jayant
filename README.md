<p align="center">
  <img src="banner.svg" alt="Dhanush Padayana Jayant: machine learning for wireless networks and data science" width="100%">
</p>

<p align="center">
  <img src="typing.svg" alt="ML surrogates for 28 GHz mmWave arrays · CSI feedback compression · O-RAN energy saving · open to wireless AI/ML and data science roles">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dhanush-padayana-jayant"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Bengaluru%2C%20India-E4405F?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Bengaluru, India">
  <img src="https://img.shields.io/badge/IIT%20Bhilai-8A2BE2?style=for-the-badge" alt="IIT Bhilai">
  <img src="https://img.shields.io/badge/Open%20to-Wireless%20AI%20%C2%B7%20ML%20%C2%B7%20Data%20Science-2EA44F?style=for-the-badge" alt="Open to wireless AI, ML and data science roles">
</p>

---

## 🧑‍💻 About me

```python
class Dhanush:
    role = "M.Tech ECE @ IIT Bhilai · ML for wireless networks & data science"
    education = ["M.Tech, Electronics & Communication Engineering, IIT Bhilai (2024-26)",
                 "B.Tech, CSE (Data Science), Presidency University (2020-24)"]
    location = "Bengaluru, India 🇮🇳"
    supervisor = "Dr. Aditya Singh"

    research = [
        "ML surrogates for 28 GHz mmWave antenna-array SINR",
        "CSI feedback compression on 3GPP CDL channels (NVIDIA Sionna, PyTorch)",
        "Forecasting, anomaly detection and energy saving for O-RAN cells",
    ]
    languages = ["Python (main)", "SQL (CTEs, window functions)", "C / C++ / JS (basic)"]
    open_to = "Wireless AI/ML R&D · ML engineer · data science roles (India)"
```

## 🔬 Featured projects

| Project | What it does |
|---|---|
| 📡 [**mmwave-upa-sinr-emulator**](https://github.com/dhanush-padayana-jayant/mmwave-upa-sinr-emulator) | M.Tech thesis. 28 GHz Monte Carlo simulator for base-station antenna arrays, plus ML surrogates that predict SINR directly. Benchmarks Random Forest, LightGBM, XGBoost and a PyTorch MLP on a random split and on **unseen antenna arrays**, with split-conformal 90% intervals and speed measurements. |
| 🛰️ [**csi-feedback-sionna**](https://github.com/dhanush-padayana-jayant/csi-feedback-sionna) | CSI feedback compression on Sionna CDL-A/B/C channels: SVD and DFT baselines versus an attention autoencoder with a 4/6-bit STE quantiser, evaluated with NMSE, cosine similarity, spectral efficiency and BER. Honest result: SVD wins on clean feedback, the autoencoder is ahead with noisy (bit-flipped) feedback. |
| 🗼 [**oran-energy-saving-rapp**](https://github.com/dhanush-padayana-jayant/oran-energy-saving-rapp) | SQL (DuckDB) features, LightGBM 1 h / 24 h forecasts (about 25% lower sMAPE than a seasonal baseline), Isolation Forest fault detection and a cell sleep policy with an energy vs SLA trade-off. Synthetic data, FastAPI + MLflow, 17 tests. |
| 📈 [**churnops**](https://github.com/dhanush-padayana-jayant/churnops) | End-to-end churn ML workflow: calibration, cost-based thresholds, REST API, drift monitoring, tests and CI. |
| 🌫️ [**image-dehazing-unet**](https://github.com/dhanush-padayana-jayant/image-dehazing-unet) · [**dcp-dehazing-cli**](https://github.com/dhanush-padayana-jayant/dcp-dehazing-cli) | PyTorch U-Net dehazing, and a dark-channel-prior dehazing command-line tool with tests. |
| 🛒 [**ecommerce-sql-analytics**](https://github.com/dhanush-padayana-jayant/ecommerce-sql-analytics) | Business analytics in SQL using CTEs and window functions. |

<details>
<summary>📊 Thesis numbers, stated carefully</summary>

<br>

The thesis reports Random Forest at **0.68% nRMSE (0.24 dB RMSE, R² = 0.9990)** and Linear Regression at 1.51% nRMSE (0.52 dB, R² = 0.9949) on a held-out 70/30 split of a 1.58 M-record, 80-configuration dataset. That dataset is not in the public repo. The repo's reproducible benchmark (about 393 k records, 80 configurations) gives a best-model nRMSE of 4.43% on the random split and 4.35% on unseen antenna arrays; its README explains the difference in setup.

</details>

## 🛠️ Tech

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,fastapi,flask,latex,git,github&perline=8" alt="Python, PyTorch, scikit-learn, FastAPI, Flask, LaTeX, Git, GitHub">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LightGBM-9ACD32?style=for-the-badge" alt="LightGBM">
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge" alt="XGBoost">
  <img src="https://img.shields.io/badge/NVIDIA%20Sionna-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Sionna">
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB">
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib">
</p>

**Focus areas:** machine learning for wireless · 5G mmWave · massive MIMO · CSI feedback · O-RAN · time-series forecasting · SQL analytics

## 📊 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=dhanush-padayana-jayant&theme=tokyonight&hide_border=true" alt="GitHub streak">
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=dhanush-padayana-jayant&label=Profile%20views&color=blueviolet&style=for-the-badge" alt="Profile views">
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=110&section=footer" alt="" width="100%">
