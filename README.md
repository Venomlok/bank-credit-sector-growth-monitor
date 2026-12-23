# Bank Credit Sector Growth Monitor
**An RBI-Based Sectoral Credit Analytics and Monitoring Framework**  
*MBA Finance Capstone Project | Chitkara University, Punjab*  
*Individual Repository Owner: Ansh Chaudhary*

---

## Project Overview
Headline bank credit growth alone hides which sectors are driving expansion and where concentration is building. The **Bank Credit Sector Growth Monitor** converts Reserve Bank of India (RBI) sectoral deployment statistics into a structured, reproducible financial monitoring framework. It tracks outstanding balances, year-on-year (YoY) growth, absolute credit increments, sub-sector signals, and data-quality caveats across India's scheduled commercial banks.

---

## Objectives
- Analyse sector-wise bank credit outstanding and growth across the four principal sectors (Agriculture, Industry, Services, and Personal Loans) and key sub-sectors.
- Calculate and reconcile May 2026 YoY growth rates against the May 2025 base and RBI-reported figures.
- Identify high-growth sub-sectors and flag data-quality issues, coverage gaps, and classification breaks.
- Provide a repeatable monitoring workflow and management recommendations for credit portfolio review.

---

## Verified Data Sources & Links
- **Primary Data Authority:** Reserve Bank of India (RBI)
  - *RBI Handbook of Statistics on the Indian Economy* (Table 168 – Outstanding amounts): [RBI Annual Publications](https://rbi.org.in/Scripts/AnnualPublications.aspx?head=Handbook%20of%20Statistics%20on%20Indian%20Economy)
  - *RBI Bulletin* (July 2026, Table 15 – May 2025 bases & May 2026 reported YoY growth)
  - *Sectoral Deployment of Bank Credit*: [RBI SIBC Portal](https://rbi.org.in/Scripts/Data_Sectoral_Deployment.aspx)
  - *Historical Time-Series Discovery*: [RBI DBIE Statistics](https://dbie.rbihub.in/statistics)
  - *Supporting Press Releases*: [PRID 63697](https://rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=63697) | [PRID 63739](https://www.rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=63739)
- **Analytical Panel:** 451 observations, 14 columns, 41 sector/category labels, and 11 reporting dates from **25 July 2025 to 31 May 2026** (unit: ₹ crore).
- **Project Workspace Links:**
  - **NotebookLM Research Workspace:** [Open in NotebookLM](https://notebook.google.com/notebook/682402ef-d078-41e7-8ef7-e089910df64a)
  - **Google Colab Notebook (Group):** [Open in Google Colab](https://colab.research.google.com/drive/1PMUYGP-DJiY6WYyHZVMqmavJNwJfSRIZ?usp=sharing)

---

## Tools Used
- **Data Processing & Analytics:** Python, Pandas, NumPy, Google Colab
- **Visualisation & Reporting:** Matplotlib, Seaborn, Microsoft Excel (dashboard design), Google Docs / MS Word
- **AI-Assisted Research & Synthesis:** NotebookLM (source-grounded Q&A), Gemini, Perplexity
- **Version Control & Publishing:** GitHub

---

## Key Findings (31 May 2026 Snapshot)
- **System-Level Non-Food Credit:** **₹21,378,960 crore** (₹213.8 lakh crore), up **17.4% YoY** (calculated: 17.36%).
- **Largest Principal Sector (Size):** **Personal Loans** at **₹7,015,041 crore** (34.5% share of four-sector credit; 15.4% YoY).
- **Fastest-Growing Principal Sector (Speed):** **Services** at **20.4% YoY**, adding **₹10.25 lakh crore** and contributing **34.2%** of the combined four-sector credit increase. *(Note: During verification, the team corrected an earlier draft calculation that divided by all non-food credit instead of the four-sector increment, which had understated Services' share as 32.4%.)*
- **NBFCs Drive Half of Services Growth:** Lending to NBFCs grew **33.7% YoY** (₹15.62 lakh crore to ₹20.88 lakh crore), accounting for **51%** of the one-year rise in Services credit. Without NBFCs, Services grew 14.4%.
- **Sub-Sector Signals:**
  - **Gold Jewellery Loans:** **105.5% YoY** (₹5.14 lakh crore) — *flagged with a classification-break caveat from May 2024.*
  - **Micro & Small Industry:** **26.2% YoY**, outpacing Large Industry (14.4%).
  - **Weak/Slow Categories:** Credit cards (+1.3% YoY) and consumer durables (−2.6% YoY).
- **Data Quality & Coverage:** Zero exact duplicate rows and zero duplicate Sector–Date keys across all 451 rows. The sum of the four principal sectors (₹20,325,605 crore) sits **4.93% below** the headline non-food credit total due to different reporting universes (select-bank SIBC vs. all-SCB Section-42 returns).

---

## Management Recommendations
1. **Review NBFC Exposure Limits First:** With 33.7% YoY growth driving over half of the Services increase, assess counterparty concentration and funding linkages against internal bank limits.
2. **Validate Gold-Loan Reclassification:** Separate reclassified agricultural loans from organic lending before acting on the 105.5% headline growth rate.
3. **Monitor Personal Loan Mix:** As the largest book (₹70.2 lakh crore), track secured vs. unsecured composition, delinquency, and vintage performance using internal portfolio data.
4. **Institutionalise Governance Controls:** Maintain a monthly RBI refresh cadence, exclude overlapping priority-sector memo rows from totals, and treat system-level growth as a review priority—not a standalone underwriting or default-risk signal.

---

## Individual Contribution
As the owner of this individual repository and Capstone Project Report:
- Structured the end-to-end **MBA Finance Capstone Project Report** (`Bank_Credit_Sector_Growth_Monitor_Ansh_Chaudhary.docx`), consolidating source governance, data engineering controls, analytical methodology, sector/sub-sector results, and an implementation roadmap.
- Documented the verification and reconciliation framework comparing calculated YoY growth rates against RBI-reported one-decimal figures (within ±0.05 percentage points).
- Formulated the management dashboard specification, risk/limitation register, and governance controls to ensure responsible interpretation of system-level RBI data.
- Maintained the reproducible project structure, verified source references, and compiled this GitHub repository with all group and individual deliverables.

---

## Skills Acquired
- **Financial & Banking Analytics:** Interpreting RBI sectoral deployment data, YoY growth, absolute increments, credit mix shares, and contribution-to-increment calculations.
- **Data Quality & Reconciliation:** Identifying duplicate keys, irregular reporting intervals, coverage gaps (SIBC vs. Section-42), memo-row double counting, and classification breaks.
- **Python & Data Storytelling:** Staging reproducible workflows in Google Colab/Pandas and translating numerical outputs into executive visuals and decision-support recommendations.
- **AI Governance & Research:** Using NotebookLM for source-grounded Q&A while independently verifying all AI-assisted figures against primary RBI publications.

---

## Deliverables Included in This Repository
1. `Bank_Credit_Sector_Growth_Monitor_Ansh_Chaudhary.docx` — Capstone Project Report (Individual)
2. `Bank_Credit_Sector_Growth_Monitor_7_pages.pdf` — Capstone Presentation (Group)
3. `Bank_Credit_Sector document.docx` — Case Study & Prompt Engineering Log (Group)
4. `Bank_Credit_Sector_Growth_Monitor.ipynb` — Google Colab Notebook (Group)
```[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9]

---

### Step 4: Add Repository Topics (Optional Polish)
On the right side of your GitHub repository page, click the gear icon next to **About** and add these topics: `rbi`, `banking-analytics`, `credit-growth`, `python`, `pandas`, `mba-finance`, `financial-analysis`.[cite: 9]
