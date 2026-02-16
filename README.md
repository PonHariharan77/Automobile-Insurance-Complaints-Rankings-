# Automobile-Insurance-Complaints-Rankings-
# 🚗 Automobile Insurance Complaints Analysis

> **Complaint Diagnostics, Premium Trends & Company Performance Benchmarking**
> New York State | 2009–2016 | Power BI Dashboard Project

[![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Dataset](https://img.shields.io/badge/Data%20Source-DFS%20NY%20State-blue?style=flat)](https://www.dfs.ny.gov/)
[![Years](https://img.shields.io/badge/Years%20Covered-2009--2016-green?style=flat)]()
[![Records](https://img.shields.io/badge/Records-1%2C358-purple?style=flat)]()
[![Companies](https://img.shields.io/badge/Companies-223-orange?style=flat)]()

---

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Dataset Description](#-dataset-description)
- [Data Highlights & Statistics](#-data-highlights--statistics)
- [Tools & Techniques](#-tools--techniques)
- [Dashboard & Visualizations](#-dashboard--visualizations)
- [Key Findings & Insights](#-key-findings--insights)
- [Recommendations](#-recommendations)
- [Conclusion](#-conclusion)
- [Repository Structure](#-repository-structure)
- [How to Use](#-how-to-use)
- [Contact](#-contact)

---

## 📌 Project Overview

The automobile insurance industry is one of the most heavily regulated and consumer-facing sectors in the financial services domain. When insurers fail to meet customer expectations — whether through claim denials, billing errors, or poor communication — consumers file formal complaints with the state regulator.

This project performs a **deep analytical investigation** into automobile insurance complaint data published by the **New York State Department of Financial Services (DFS)**. Using **Microsoft Power BI**, the project transforms raw complaint records spanning **8 filing years (2009–2016)** and covering **223 unique insurance companies** into an actionable, interactive intelligence platform.

The analysis addresses three core pillars:

- 🔍 **Complaint Diagnostics** — What types of complaints are most common? Which companies generate the most grievances? Are complaints being upheld or dismissed?
- 📈 **Premium Trend Analysis** — How have premiums written grown over time? What does this signal about market health?
- 🏆 **Company Performance Comparison** — Which insurers consistently rank at the top? Who has the worst complaint ratios? How do major players stack up against each other?

The final deliverable is an **interactive Power BI dashboard** that allows stakeholders — regulators, analysts, and insurers — to explore, filter, and benchmark performance data dynamically.

---

## ❓ Problem Statement

Despite regulatory oversight, many automobile insurance consumers in New York State face unresolved grievances. The volume, nature, and resolution outcomes of these complaints are publicly reported but rarely synthesized into accessible insights. Key questions driving this project include:

- Which insurance companies generate the **highest volume of complaints** relative to the premiums they write?
- Are consumer complaints typically being **upheld** (favoring the customer) or **not upheld** (favoring the insurer)?
- How have **complaint volumes changed year-over-year** from 2009 to 2016?
- What is the **relationship between premium size and complaint ratio** — do larger insurers perform better or worse?
- Which companies have **consistently ranked #1** in performance, and what makes them stand out?

---

## 📂 Dataset Description

### Source & Scope

| Attribute | Details |
|-----------|---------|
| **Data Source** | New York State Department of Financial Services (DFS) — Automobile Insurance Complaint Data |
| **Geographic Scope** | New York State (USA) |
| **Time Period** | 2009 – 2016 (8 filing years) |
| **Total Records** | 1,358 rows |
| **Unique Companies** | 223 insurance providers |
| **Premium Reporting Unit** | Millions of USD ($M) |

### Column Dictionary

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| `NAIC` | Numeric | National Association of Insurance Commissioners unique company identifier |
| `Company_Name` | Text | Full legal name of the insurance provider |
| `Ratio` | Decimal | Complaint ratio — number of upheld complaints per $1M in premiums written; the key performance metric |
| `Upheld_Complaints` | Integer | Complaints where the DFS ruled **in favor of the consumer** |
| `Question_of_Fact_Complaints` | Integer | Complaints involving **disputed facts** — neither clearly upheld nor dismissed |
| `Not_Upheld_Complaints` | Integer | Complaints where the DFS ruled **in favor of the insurer** |
| `Total_Complaints` | Integer | Sum of all complaint types filed against the company for that year |
| `Premiums_Written` | Decimal | Total value of insurance premiums underwritten (in $M) |
| `Ranking` | Integer | Performance ranking within the filing year (lower = better) |
| `Filing_Year` | Integer | The calendar year the data was submitted to DFS |

---

## 📊 Data Highlights & Statistics

### Complaint Volume Summary (2009–2016)

| Complaint Type | Total Count | Share of All Complaints |
|----------------|-------------|--------------------------|
| Not Upheld | 20,229 | ~56.3% |
| Question of Fact | 11,474 | ~32.0% |
| Upheld | 4,216 | ~11.7% |
| **Total** | **35,919** | 100% |

> **Key Insight:** Over half of all complaints were dismissed in favor of insurers, but nearly 1 in 8 complaints was upheld — meaning regulators found the insurer at fault. With 4,216 upheld complaints across 8 years, there is a consistent pattern of verifiable consumer harm.

---

### Complaints & Premiums by Year

| Filing Year | Total Complaints | Premiums Written | YoY Premium Growth |
|-------------|-----------------|------------------|---------------------|
| 2009 | 6,808 | $9,712.95M | — |
| 2010 | 6,426 | $10,027.53M | +3.2% |
| 2011 | 4,700 | $10,283.60M | +2.6% |
| 2012 | 4,023 | $10,609.53M | +3.2% |
| 2013 | 3,389 | $10,949.20M | +3.2% |
| 2014 | 4,487 | $11,290.65M | +3.1% |
| 2015 | 3,043 | $12,276.91M | +8.7% |
| 2016 | 3,043 | $12,276.91M | 0.0% |
| **Total** | **35,919** | **$87,426.38M** | **+26.4% overall** |

> **Key Insight:** While premiums grew by **26.4% overall** from 2009 to 2016, total annual complaints dropped from 6,808 to 3,043 — a **55.3% reduction**. This suggests the industry either improved customer service or became more effective at handling grievances before formal escalation.

---

### Top 10 Companies by Total Complaints (2009–2016)

| Rank | Company Name | Total Complaints |
|------|--------------|-----------------|
| 1 | Allstate Insurance Company | 4,949 |
| 2 | GEICO General Insurance Company | 3,898 |
| 3 | Country-Wide Insurance Company | 3,086 |
| 4 | State Farm Mutual Automobile Insurance Company | 2,629 |
| 5 | GEICO Indemnity Company | 2,057 |
| 6 | Government Employees Insurance Company | 1,797 |
| 7 | Liberty Mutual Fire Insurance Company | 1,113 |
| 8 | Allstate Property and Casualty Insurance Company | 923 |
| 9 | New York Central Mutual Fire Insurance Company | 725 |
| 10 | Progressive Casualty Insurance Company | 682 |

---

### Top 10 Companies by Premiums Written (2009–2016)

| Rank | Company Name | Total Premiums Written |
|------|--------------|------------------------|
| 1 | GEICO General Insurance Company | $13,514.38M |
| 2 | State Farm Mutual Automobile Insurance Company | $9,557.52M |
| 3 | Allstate Insurance Company | $7,951.47M |
| 4 | GEICO Indemnity Company | $6,099.02M |
| 5 | Government Employees Insurance Company | $4,281.05M |
| 6 | Allstate Property and Casualty Insurance Company | $3,887.04M |
| 7 | Liberty Mutual Fire Insurance Company | $3,405.32M |
| 8 | New York Central Mutual Fire Insurance Company | $1,971.81M |
| 9 | Allstate Fire and Casualty Insurance Company | $1,910.72M |
| 10 | Travelers Home and Marine Insurance Company | $1,837.75M |

---

### Worst Complaint Ratios (All-Time High per Company)

| Rank | Company Name | Peak Complaint Ratio |
|------|--------------|----------------------|
| 1 | New Hampshire Insurance Company | 1,364.88 |
| 2 | Clarendon National Insurance Company | 280.45 |
| 3 | Victoria Fire & Casualty Company | 152.94 |
| 4 | OneBeacon Insurance Company | 128.00 |
| 5 | Greater New York Mutual Insurance Company | 74.54 |
| 6 | Zurich American Insurance Company | 36.58 |
| 7 | Chartis Property Casualty Company | 33.71 |
| 8 | Infinity Casualty Insurance Company | 31.57 |
| 9 | Long Island Insurance Company | 25.89 |
| 10 | National Union Fire Insurance Company of Pittsburgh | 25.77 |

> **Note:** Complaint ratio = number of upheld complaints per $1M of premiums written. A higher ratio indicates significantly worse consumer outcomes relative to business volume.

---

### #1 Ranked Company Per Year

| Filing Year | Top Performing Company |
|-------------|------------------------|
| 2009 | Nationwide Mutual Insurance Company |
| 2010 | Erie Insurance Company |
| 2011 | Kemper Independence Insurance Company |
| 2012 | Progressive Advanced Insurance Company |
| 2013 | LM General Insurance Company |
| 2014 | Progressive Max Insurance Company |
| 2015 | Progressive Specialty Insurance Company |
| 2016 | Progressive Specialty Insurance Company |

> **Progressive Specialty Insurance Company** is the only company to hold the **#1 rank in consecutive years (2015–2016)**, demonstrating consistent, best-in-class performance.

---

## 🛠️ Tools & Techniques

### Tool: Microsoft Power BI

Power BI was chosen as the primary tool for this project due to its ability to handle large datasets, create dynamic visualizations, and produce shareable, interactive dashboards without requiring coding expertise.

**Power BI Features Used:**

| Feature | Application in This Project |
|---------|------------------------------|
| **Power Query (ETL)** | Cleaned raw CSV data — removed null fields (`FIELD11`, `FIELD12`), standardized data types, filtered invalid rows |
| **DAX Measures** | Created calculated metrics such as complaint ratio trends, year-over-year growth, and aggregated complaint totals by category |
| **Slicers & Filters** | Enabled dynamic filtering by company name, filing year, and complaint type across all dashboard pages |
| **Interactive Visuals** | Bar charts, line graphs, KPI cards, and comparison tables to visualize multi-dimensional data |
| **Drill-through** | Enabled users to click into a company or year to explore underlying data |

### Analytical Techniques

**1. Complaint Diagnostic Analysis**
Dissected the 35,919 total complaints by type (Upheld, Question of Fact, Not Upheld) across all 8 years and 223 companies. Identified which companies are most frequently found at fault by regulators.

**2. Trend Analysis**
Tracked year-over-year changes in complaint volumes and premium figures from 2009 to 2016. Revealed a meaningful inverse relationship — premiums growing while complaints declined.

**3. Comparative / Benchmarking Analysis**
Built a company comparison dashboard allowing side-by-side analysis of up to 5 companies simultaneously across metrics including total complaints, complaint ratio, premiums written, and performance ranking.

---

## 📊 Dashboard & Visualizations

The Power BI dashboard is organized into the following analytical views:

| Dashboard Page | Description |
|----------------|-------------|
| **Complaint Type Distribution** | Stacked bar/area chart showing Upheld, Question of Fact, and Not Upheld complaints broken down by filing year |
| **Premium Progress Over the Years** | Line chart tracking total premiums written from 2009 to 2016 with growth annotations |
| **Complaint Trend Over the Years** | Line chart tracking total annual complaint volume across the 8-year period |
| **Company Comparison Report** | Interactive comparison of 5 user-selected companies across all key metrics — complaint volume, ratio, premiums, and ranking |

---

## 🔍 Key Findings & Insights

### Finding 1 — Complaint Volumes Have Significantly Declined
Total annual complaints fell from **6,808 in 2009 to 3,043 in 2016**, a drop of over 55%. This can be attributed to improved industry practices, better policyholder communication, and stronger regulatory enforcement encouraging proactive resolution.

### Finding 2 — Most Complaints Are Not Upheld, But the Upheld Rate Is Still Concerning
With **11.7% of all complaints upheld** (4,216 out of 35,919), a meaningful share of complaints represent genuine insurer misconduct or error. Every upheld complaint represents a consumer who was wronged and had to escalate to state regulators to receive justice.

### Finding 3 — Industry Premiums Grew 26.4% Despite Falling Complaints
Premiums rose steadily from $9.7B to $12.3B across the period. This growth — particularly the **+8.7% spike in 2015** — reflects broader trends including increased vehicle ownership, rising repair costs, and expanded coverage mandates.

### Finding 4 — High Complaint Volume Does Not Equal Poor Performance
GEICO General Insurance Company writes the **most premiums ($13.5B)** and has **3,898 total complaints** — but their complaint *ratio* is relatively controlled given their scale. In contrast, smaller companies like New Hampshire Insurance Company have a catastrophically high ratio of **1,364.88**, meaning far more upheld complaints per dollar of premiums written.

### Finding 5 — Progressive Is the Standout Performer
Progressive companies dominated the **#1 ranking** in recent years (2012, 2014, 2015, 2016), with Progressive Specialty Insurance Company holding top position for two consecutive years. This points to consistent investment in customer experience and complaint management.

### Finding 6 — Question of Fact Complaints Represent a Grey Area
The **11,474 Question of Fact complaints** (32% of total) highlight a large grey zone in insurance dispute resolution — cases where the facts are genuinely disputed. This represents a significant opportunity for insurers to invest in clearer policy language, better documentation, and faster dispute resolution processes.

---

## 💡 Recommendations

Based on the analysis, the following actions are recommended:

**For Insurance Companies:**
1. **Improve policy transparency** — Simplify policy terms, coverage conditions, and exclusion clauses to reduce misunderstanding-driven complaints
2. **Strengthen customer communication** — Proactive outreach during claim processing reduces escalations; invest in omnichannel support
3. **Accelerate complaint resolution** — Build internal fast-track resolution processes to resolve grievances before they reach the DFS
4. **Monitor complaint ratio as a KPI** — Use complaint ratio as a leading indicator in quarterly business reviews, not just regulatory filings
5. **Study top performers** — Examine what Progressive Specialty Insurance Company and Erie Insurance Company do differently in customer service and claims handling

**For Regulators:**

6. **Maintain compliance oversight** — Continue enforcing consumer protection standards and make complaint data publicly accessible to drive accountability
7. **Focus on high-ratio outliers** — Companies with ratios above 25 (e.g., New Hampshire Insurance, Clarendon National) warrant closer regulatory scrutiny

---

## ✅ Conclusion

This project demonstrates that raw complaint data — when properly cleaned, structured, and visualized — can yield powerful insights into the health of an entire insurance market. Key takeaways include:

- The New York automobile insurance market grew significantly from **$9.7B to $12.3B** in premiums between 2009 and 2016
- Despite market growth, **annual complaints fell by 55%**, a positive signal for the industry
- **4,216 complaints were upheld** by regulators, confirming a persistent pattern of consumer harm at a subset of companies
- **Complaint ratio** is the most meaningful performance metric — not raw complaint count — as it normalizes grievances against business size
- **Progressive** emerged as the industry's most consistent high performer across the analysis period

The interactive Power BI dashboard empowers insurance executives, data analysts, compliance officers, and regulators to explore this data dynamically — filtering by company, year, and complaint type — to derive insights relevant to their specific context.

---

## 📁 Repository Structure

```
Automobile-Insurance-Complaints-Rankings/
│
├── automobile_insurance.csv                        # Raw dataset (1,358 records, 10 columns)
├── Automobile-Insurance-Complaints-Analysis.pptx   # Project presentation (12 slides)
└── README.md                                       # Project documentation (this file)
```

---

## 🚀 How to Use

**1. Clone the repository**
```bash
git clone https://github.com/PonHariharan77/Automobile-Insurance-Complaints-Rankings-.git
cd Automobile-Insurance-Complaints-Rankings-
```

**2. Explore the raw data**
```bash
# View dataset with Python
python3 -c "import csv; rows=list(csv.DictReader(open('automobile_insurance.csv'))); print(f'{len(rows)} records loaded')"
```

**3. Open in Power BI**
- Import `automobile_insurance.csv` into Power BI Desktop
- Use Power Query to clean and transform the data
- Recreate or extend the dashboards using the column descriptions above

**4. View the presentation**
- Open `Automobile-Insurance-Complaints-Analysis.pptx` for a full guided walkthrough of the analysis, methodology, and findings

---

## 📬 Contact

**Pon Hariharan. C**
📧 [ponhariharan325@gmail.com](mailto:ponhariharan325@gmail.com)
🔗 [GitHub — PonHariharan77](https://github.com/PonHariharan77)

---

*Data Source: New York State Department of Financial Services (DFS) — Automobile Insurance Complaint Rankings*
*Analysis Period: 2009–2016 | Tool: Microsoft Power BI*
