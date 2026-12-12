# HackBio Biocoding Internship (2025)

**Sakshi Mohta · Team Leucine · February–March 2025**

My Python work from the HackBio Biocoding Internship, a remote, team-based training program in coding for biology. Each stage built on the last, from basic data structures to analyzing real biological and public-health datasets.

| Stage | Topic | What I worked on |
|---|---|---|
| [Stage 0](stage-0/) | Syntax, data types and data structures | Stored team information in a nested Python list |
| [Stage 1](stage1/) | Functions for biology | Codon translation, logistic growth simulation, time to 80% of carrying capacity, Hamming distance |
| [Stage 2](stage2/) | Data analysis and visualization | Bacterial growth curves with Welch's t-test, SIFT and FoldX mutation analysis, CDC NHANES health survey data |

## Highlights

- **Growth-curve analysis:** calculated the time each knockout and knock-in bacterial strain took to reach 95% of its carrying capacity from OD600 data, then compared the 2 groups with Welch's t-test.
- **Mutation impact:** merged SIFT (function) and FoldX (stability) predictions and flagged mutations likely to disrupt both (SIFT < 0.05 and FoldX > 2). Then I counted which amino acids carried them most often.
- **Public-health data:** loaded the CDC NHANES dataset and its data dictionary as a starting point for health risk-factor analysis.

## Tools

Python · pandas · NumPy · SciPy · Matplotlib · seaborn

## How to run

```bash
git clone https://github.com/sakshimohta17/hackbio-biocoding-internship.git
cd hackbio-biocoding-internship
pip install -r requirements.txt
```

Then open the script or notebook in any stage folder. Stage 2 loads its datasets from HackBio's public GitHub repositories. The SIFT and FoldX files go in `stage2/external_data/`.

## Team Leucine

Team members: Sakshi Mohta, Abdulrahman Olamilekan Raji, Oghenemaero Olori, Ange Maxime Tchoutang, and Goodness Umunakwe. Shared tasks were team submissions, and each stage README notes the original source where a teammate hosted the code.
