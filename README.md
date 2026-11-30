# Anomaly Detection in IoT Using Fox Swarm Intelligence

> **Publication:** Published in *Recent Advances in Computational Intelligence Applications for Biometrics and Biomedical Devices* (Chapter 8, pp. 99–111), **Academic Press / Elsevier** (2026)  
> **DOI:** [10.1016/B978-0-443-33012-4.00014-8](https://doi.org/10.1016/B978-0-443-33012-4.00014-8)  
> **Authors:** Kirti Singh, Arunima Jaiswal, Tanisha Kindo, Vanshika — *Department of Computer Science and Engineering, Indira Gandhi Delhi Technical University for Women (IGDTUW), Delhi*

---

## 📌 Overview

This repository presents a hybrid swarm-intelligence and deep learning framework for network anomaly detection in Internet of Things (IoT) environments. We combine the **Fox Optimization Algorithm (FOA)** for optimal feature selection with recurrent neural network architectures—**LSTM**, **GRU**, and **Bidirectional GRU (BiGRU)**—evaluated on the **UNSW-NB15** network intrusion dataset, achieving **98.49%** accuracy with **FOA-BiGRU**.

---

## 🧠 Methodology & Pipeline

1. **Dataset & Preprocessing:**
   - Evaluated on the public **UNSW-NB15** network traffic dataset (`UNSW_NB15_training-set.csv`).
   - Filters numeric features (`select_dtypes(include=[np.number])`), handles missing values, and partitions the data into training and testing splits.
2. **Swarm Feature Selection (`FOA`):**
   - Applies the nature-inspired **Fox Optimization Algorithm (FOA)** to select the most informative network traffic features and reduce dimensionality.
3. **Recurrent Deep Learning Models:**
   - Trains and compares **Long Short-Term Memory (LSTM)**, **Gated Recurrent Unit (GRU)**, and **Bidirectional GRU (BiGRU)** models on the FOA-selected feature subset.

---

## 📊 Experimental Results (UNSW-NB15)

| Model | Feature Selection | Accuracy |
| :--- | :--- | :---: |
| **FOA-LSTM** | Fox Optimization Algorithm | 95.00% |
| **FOA-GRU** | Fox Optimization Algorithm | 97.94% |
| **FOA-BiGRU** | Fox Optimization Algorithm | **98.49%** |

---

## 📂 Repository Structure

```text
Anomaly-Detection-IoT-Fox-Swarm/
├── Paper2_SwarmIntelligence.ipynb   # Main notebook (preprocessing, FOA & LSTM/GRU/BiGRU)
├── UNSW_NB15_training-set.csv       # UNSW-NB15 dataset subset
├── requirements.txt                 # Python dependencies
└── README.md                        # Project & publication documentation
```

*(Note: In Cell 2 of the notebook, update `"sample_data/UNSW_NB15_training-set.csv"` to `"UNSW_NB15_training-set.csv"` if running from the repository root.)*

---

## 📖 Citation

```bibtex
@incollection{singh2026anomaly,
  title={Anomaly Detection in IoT Using Fox Swarm Intelligence},
  author={Singh, Kirti and Jaiswal, Arunima and Kindo, Tanisha and Vanshika},
  booktitle={Recent Advances in Computational Intelligence Applications for Biometrics and Biomedical Devices},
  pages={99--111},
  year={2026},
  publisher={Academic Press},
  doi={10.1016/B978-0-443-33012-4.00014-8}
}
```
