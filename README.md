# &lt;span style="color: #006630;"&gt;BMS CHIP: Document Verification Monitoring Setup&lt;/span&gt;

&lt;img src="https://www.google.com/search?q=https://fonts.gstatic.com/s/i/short-term/release/materialsymbolsoutlined/info/default/48px.svg" width="24" height="24" /&gt; **Overview**

Welcome to the ModelOp repository for the BMS Cell Therapy Decision Engine (CHIP). This repository contains the reference schema, synthetic dataset examples, and step-by-step instructions required to establish automated, out-of-the-box (OOTB) governance monitors for your Claude 3 Sonnet implementation.

Because the CHIP validation process acts as a critical quality gateway for pharmaceutical manufacturing, these monitors provide an automated safety net. They ensure your AI remains consistent, verify that its predictions accurately align with Human-in-the-Loop (HITL) ground truth, and detect any shifts in human review standards over time (policy drift).

### Repository Taxonomy

This repository contains synthetic sample data representing what your production data pipeline should output, along with statistical analyses of that data.

    📁 BMS_CHIP_Monitoring/
    ├── SCHEMA.md    # Required flattened data dictionary 
    ├── chip_synth_baseline.csv    # 100% compliant reference dataset
    ├── chip_synth_baseline.txt    # Statistical analysis of baseline
    ├── synthetic_bms_chip_comparator_95.csv    # Production mock (95% concordance)
    ├── synthetic_bms_chip_comparator_95.txt    # Analysis of 95% prod data
    ├── synthetic_bms_chip_comparator_90.csv    # Production mock (90% concordance)
    ├── synthetic_bms_chip_comparator_90.txt    # Analysis of 90% prod data
    ├── synthetic_bms_chip_comparator_99_human_drift.csv    # Production mock showing QA drift
    └── synthetic_bms_chip_comparator_99_human_drift.txt    # Analysis of human drift data

### Data Architecture Prerequisites

To ensure data integrity and avoid duplicating complex ETL (Extract, Transform, Load) logic, ModelOp does not natively fetch and transform raw logs from CloudWatch or ECS.

Instead, your team will need to land the Claude AI outputs and the HITL Camunda decisions into a **single, directly queryable endpoint** (such as an S3 Parquet file or an Amazon Redshift SQL table).

**The Flattened Schema Requirement:**Because Claude's native output contains nested JSON arrays (e.g., the `analyses` array for individual tests), this data must be flattened. **Each row in your target table must represent one specific test within a batch.** The document-level summary data and human decisions should be duplicated across the rows for that specific document.

Please thoroughly review the **`SCHEMA.md`** file in this repository for the exact required column names and categorical data types. You can use the provided `.csv` files as a literal example of how your final S3/SQL table should look.

### Getting Started: Your 3-Step Setup

Once your data is successfully landing in an accessible S3 or SQL location in the flattened format, follow these three steps to register your system and activate your monitors.

#### Step 1: Land Your Data

Ensure your automated pipeline is continuously exporting your flattened Claude JSON responses and the Human QA decisions into your designated S3 bucket or SQL table.

#### Step 2: Register Your Code (Implementation)

ModelOp governs your entire pipeline end-to-end (intelligent routing, PDF extraction, Claude reasoning, and Python post-processing). You will link your GitHub repository to ModelOp so we can track the model version.

- **Action:** Register your repository `https://github.com/bms-corp/CellTherapyPlatform_App` (Branch: dev) as an **Ensemble Implementation**.
- **Video Guide:** [How to Add an Implementation](https://modelop-ai-governance.wistia.com/medias/40t66zdx6l "null")

#### Step 3: Configure Your Monitors

With your implementation registered and your data mapped, you will configure your Job JSON to connect our three standard OOTB monitors.

- **Video Guide:** [Configuring and Running Monitors](https://modelop-ai-governance.wistia.com/medias/a9anjcf2q3 "null")

**Your 3 Target Monitors:**

1. **Monitor 1: Model Output Stability (PSI) Monitor**

    - *Purpose:* Tracks if the AI's rejection rate remains stable over time. (Compares historical AI `PASS`/`FAIL` decisions vs. recent AI decisions).
2. **Monitor 2: Approval Concordance - Performance Monitor**

    - *Purpose:* Ensures the LLM's recommendation and the Human QA's final decision are matching &gt;95% of the time. (Maps AI `ai_overall_status` as the Score, and `hitl_qa_decision` as the Label).
3. **Monitor 3: QA Calibration (Human Ground Truth) - Stability Monitor**

    - *Purpose:* Ensures human QA rejection rates remain consistent over time to detect any "policy drift" or reviewer fatigue. (Compares historical Human decisions vs. recent Human decisions).

### Support

If you encounter access issues, LDAP registration blockers, or need assistance mapping your landed data to the monitor Job JSON, please reach out to your ModelOp account representative.