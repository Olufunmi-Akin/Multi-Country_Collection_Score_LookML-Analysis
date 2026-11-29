# Multi-Country End-of-Month (EOM) Collection Score Analysis (Looker & LookML)

**Tools Used:** Looker (Portfolio Explore) • LookML • GitHub 

**Data Confidentiality Note:** Because this project was completed using live corporate data models during a Data Analytics Internship, proprietary dashboard screenshots and raw portfolio figures are omitted to maintain strict company data privacy. All LookML logic validation, analytical methodology, and strategic regional findings are documented below. 

### Project Objective

This project leverages the **Portfolio Explore** in Looker to evaluate **End-of-Month (EOM) Collection Scores** across multiple international markets over a 6-month window. By auditing the underlying **LookML** definitions and building a time-series Look filtered strictly to month-end snapshots, the analysis benchmarks regional portfolio health and uncovers strategic opportunities to lift underperforming markets. 

### Data Source & LookML Validation

* **Source:** Internal **Portfolio Explore** in Looker.
* **Business Logic Audited:** Reviewed the LookML definition for the **"New Collection Score (04/25) Matrix"** to ensure exact alignment with corporate metric rules for month-end portfolio scoring.
* **Key Fields Analyzed:** Country, Collection Score (EOM snapshot), and Date (filtered to the final calendar day of each month over the trailing 6 months).

### Scope & Methodology

1. **LookML Metric Verification:** Inspected the LookML model logic behind the *"New Collection Score (04/25) Matrix"* to confirm how EOM snapshots and country aggregations are calculated.
2. **Time-Series Filtering:** Built a clean Look in Portfolio Explore isolating exact month-end dates across the past 6 months to prevent mid-month volatility from distorting comparisons.
3. **Visual Storytelling:** Selected a multi-series trend visualization to compare trajectory, momentum, and stability across all tracked countries.

### Key Deliverable

* **Collection Score EOM (6-Month Multi-Country Trend Look):** A reusable Looker report tracking month-end collection score trajectories across global operating markets.

### Key Findings & Strategic Recommendations

* **Sustain Top-Performing Markets (South Africa, Myanmar, Togo):** These markets demonstrated consistently strong EOM collection performance. Leadership should document and preserve current operational workflows and collections cadences to sustain momentum.
* **Replicate High-Momentum Turnaround Strategies (Uganda & Malawi):** Both **Uganda** and **Malawi** showed notable upward improvement in collection scores. Conducting a root-cause review of recent operational or field-agent changes in these markets can provide a proven playbook for neighboring regions.
* **Targeted Intervention for Flat or Declining Markets (Cameroon, India, Zambia, Nigeria):** These markets exhibited flat or downward collection trends over the 6-month period and require targeted strategic reviews, credit-policy audits, and localized recovery campaigns.

### Business Impact

* **Executive Portfolio Visibility:** Enabled regional leadership to compare 6-month EOM collection trajectories at a glance without manual spreadsheet consolidation.
* **Data-Driven Resource Allocation:** Pinpointed exact markets needing operational intervention while surfacing scalable best practices from improving regions.
