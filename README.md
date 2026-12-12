# HackBio Biocoding Internship (2025)

**Sakshi Mohta · Team Leucine · February–March 2025**

My Python work from the HackBio Biocoding Internship, a remote, team-based training program in coding for biology. The stages move from basic data structures to analyzing real biological and public-health datasets.

| Stage | Topic | What I worked on |
|---|---|---|
| [Stage 0](stage-0/) | Syntax, data types and data structures | Stored team information in a nested Python list |
| [Stage 1](stage1/) | Functions for biology | Codon translation, logistic growth simulation, time to 80% of carrying capacity, Hamming distance |
| [Stage 2](stage2/) | Data analysis and visualization | Bacterial growth curves with Welch's t-test, SIFT and FoldX mutation analysis, CDC NHANES data |

**Tools:** Python · pandas · NumPy · SciPy · Matplotlib · seaborn

---

## Stage 0: Data structures

**Task:** store each team member's name, Slack username, hobby, country, discipline and preferred programming language in a data structure.

**Approach:** a nested Python list. Each inner list holds one category, and each position across the lists is one team member. A `print` statement combines the strings to show every member's details. For example, `hackBio_interns[x][0]` returns the first member's value for category `x`.

---

## Stage 1: Functions for biology

Team Leucine's submission. The original team code is hosted at [Gooddy07/hackbbio-biocoding-internship](https://github.com/Gooddy07/hackbbio-biocoding-internship).

| Task | Function | What it does |
|---|---|---|
| 1 | `dna(seq)` | Takes a 3-letter RNA codon and prints the amino acid it codes for, including start and stop codons |
| 2 | `simulate_logistic_growth()` | Simulates a lag phase followed by logistic growth (K = 1,000, starting population 10, r = 0.2), and builds 100 curves |
| 3 | `time_to_80_percent_growth(K, N0, r)` | Calculates how long a population takes to reach 80% of its carrying capacity |
| 4 | `hamming_distance(str1, str2)` | Counts the positions where 2 strings differ, applied to each member's Slack username and Twitter handle |

---

## Stage 2: Analyzing biological and public-health data

### Knockout vs. knock-in bacterial growth (Task 2.1)

**Question:** does knocking a gene out (−) or in (+) change how quickly a strain reaches its carrying capacity?

**Data:** OD600 growth measurements over time for several strains, each grown as a knockout and a knock-in ([`mcgc.tsv`](https://raw.githubusercontent.com/HackBio-Internship/2025_project_collection/refs/heads/main/Python/Dataset/mcgc.tsv)).

**What I did:**
1. Plotted each strain's growth curve, with knockout and knock-in on the same axes.
2. Defined carrying capacity as the maximum OD600, then found the first time point where each strain reached **95%** of it.
3. Compared the 2 groups with a scatter plot, a box plot and **Welch's t-test**, which doesn't assume equal variances.

### Mutations that disrupt protein structure and function (Tasks 2.3–2.4)

**Question:** which mutations are predicted to damage both protein function and stability, and which amino acids are affected most?

**What I did:**
1. Merged SIFT scores (effect on function) and FoldX scores (change in stability) on a shared protein–amino acid key.
2. Kept mutations with **SIFT < 0.05**, predicted to affect function, and **FoldX > 2**, predicted to destabilize the structure.
3. Counted the original amino acid at each position, plotted the counts as bar and pie charts, and listed amino acids with more than 100 high-impact mutations.

### CDC NHANES public-health data (Task 2.7)

The National Health and Nutrition Examination Survey (NHANES), run by the CDC, combines interviews, physical exams and lab tests to measure health and nutrition in the U.S. I loaded the HackBio NHANES dataset and its data dictionary, inspected the columns, and pulled out variable names and descriptions for later analysis.

---

## How to run

```bash
git clone https://github.com/sakshimohta17/hackbio-biocoding-internship.git
cd hackbio-biocoding-internship
pip install -r requirements.txt
```

Then open the script in any stage folder. Stage 2 loads its growth and NHANES datasets from HackBio's public repositories. Place `sift.csv` and `foldx.csv` in `stage2/external_data/` before running the mutation analysis.

## Team Leucine

Sakshi Mohta, Abdulrahman Olamilekan Raji, Oghenemaero Olori, Ange Maxime Tchoutang and Goodness Umunakwe. Shared tasks were team submissions.
