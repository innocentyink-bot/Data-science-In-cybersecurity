# Data Science in Cybersecurity

Coursework for **Data Science in Cybersecurity**, BSc Cybersecurity, University of Mines and Technology (UMaT), Tarkwa.

This repository has two assignments: finding and checking cybersecurity datasets, and making visualizations from cybersecurity data.

## Assignment 1: Dataset Sourcing and Preliminary Profiling

I picked three datasets from three repositories and checked each one with Python (pandas) in Jupyter Notebook: number of rows and columns, missing values, duplicate rows and labels.

| Dataset | Repository | Type | Rows | Columns |
|---|---|---|---|---|
| CIC-MalMem-2022 | CIC | Malware memory features | 850 | 56 |
| RT-IoT2022 | UCI | IoT network traffic | 123,117 | 85 |
| Web page Phishing Detection | Kaggle | Phishing URL features | 11,430 | 89 |

Note: the CIC page mentions 58,596 records, but the three files I downloaded had 850 rows in total and no label column.

## Assignment 2: Practical Visualization of Cybersecurity Data

**Task 1 (Python, Matplotlib and Seaborn)** uses the RT-IoT2022 dataset:
- Bar chart of records per traffic type (log scale)
- Pie chart of attack vs normal traffic (89.8% / 10.2%)
- Heatmap of traffic type by network protocol

**Task 2 (cyber-specific diagrams)** uses small simulated data. No real systems were attacked or scanned. IP addresses are from reserved documentation ranges, and domains end in `.example`.
- Security incident timeline, made in Grafana Cloud (TestData data source, State timeline)
- Attack path graph, drawn with Python (`graphs.py`)
- Email, domain and IP address linkage graph, drawn with Python (`graphs.py`)

## Folder contents

| File | What it is |
|---|---|
| `*.ipynb` | Jupyter notebooks for profiling and charts |
| `graphs.py` | Code for the attack path and linkage graphs |
| `fig*.png` | Saved charts and graphs |
| `timeline.txt` | Simulated events used in the Grafana timeline |
| `attack_nodes.txt`, `attack_edges.txt` | Simulated attack path data |
| `links_nodes.txt`, `links_edges.txt` | Simulated email, domain and IP link data |
| `grafana_graphs.json` | Optional Grafana dashboard import file (untested) |
| Reports | Assignment 1 and Assignment 2 write-ups |

## Datasets

The datasets are **not included** because of their size and licences. Download them from the original sources:

- **CIC-MalMem-2022:** https://www.unb.ca/cic/datasets/malmem-2022.html
- **RT-IoT2022:** https://doi.org/10.24432/C5P338 (UCI Machine Learning Repository)
- **Web page Phishing Detection:** https://www.kaggle.com/datasets/shashwatwork/web-page-phishing-detection-dataset (original: https://doi.org/10.17632/c2gw7fy2j4.3)

## How to run

1. Install [Anaconda](https://www.anaconda.com/download), which includes Python, Jupyter, pandas, Matplotlib and Seaborn.
2. Put the downloaded dataset files in the same folder as the notebooks.
3. Open Jupyter Notebook in that folder and run the cells.

## Author

Kasabilik Innocent Yin, BSc Cybersecurity, Level 400, UMaT.
