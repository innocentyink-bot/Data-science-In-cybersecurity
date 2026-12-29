# Data Science in Cybersecurity

Coursework for **Data Science in Cybersecurity**, BSc Cybersecurity, University of Mines and Technology (UMaT), Tarkwa.

This repository has three assignments: finding and checking cybersecurity datasets, making visualizations from cybersecurity data, and a threat intelligence investigation using OSINT and Maltego.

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

## Assignment 3: Threat Intelligence Analysis Using OSINT and Maltego

A practical investigation of a live phishing domain impersonating a cryptocurrency wallet brand. The report is **`Assignment3_Threat_Intelligence_Report.pdf`**.

- **Seed indicator:** a lookalike wallet domain (written in the report). I first tried domains from a 2022 campaign against the African Development Bank, but they had expired, so I replaced them with a live domain and explain the substitution in the report.
- **Tools:** who.is (WHOIS), VirusTotal, AbuseIPDB, Maltego Community Edition 4.14, ipinfo.io and DNSChecker.org.
- **Findings:** 16 of 94 VirusTotal vendors flagged the domain; it was fronted by Cloudflare; two sibling domains used the same registrar and naming pattern, pointing to a short-lived, bulk-registered credential harvesting campaign rather than malware delivery.
- **Rating:** Medium severity for this one domain, High for the underlying technique.
- **Report contents:** executive summary, methodology, indicators of compromise, infrastructure analysis (Maltego graph), threat actor behaviour, risk assessment and recommendations.
- **Safe handling:** all lookups were passive queries to third party services. I did not visit the domains, scan them or interact with anything hosted on them.
- **Limit I hit:** the Maltego free tier ran out of transform credits, so I looked up the IP addresses manually and added them to the graph by hand. The report says so.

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
| `Assignment3_Threat_Intelligence_Report.pdf` | Assignment 3 OSINT and Maltego report |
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
