# Selected technical projects

A public overview of advanced projects completed during my B.S. Computer Science degree, prepared for recruiters and technical interview discussions. The original project implementations are maintained separately; the case studies below omit university assessment directions, supplied course data and private documents.

## Customer churn prediction

**Completed machine learning capstone · Python, pandas, scikit-learn, Streamlit, Matplotlib**

### Problem
Explore how observed customer characteristics can support an estimate of telecom churn risk and help prioritize customer-retention analysis.

### Implementation
Cleaned the IBM Telco Customer Churn sample from 7,043 to 7,032 records. Selected eight numerical and categorical input features, built a scikit-learn preprocessing and logistic regression pipeline, and used a stratified 80/20 holdout split. Built a Streamlit dashboard with descriptive visualizations, model evaluation and interactive probability predictions.

### Validation
The portfolio preparation independently reran the original notebook's computational cells with the original data.

| Metric | Result |
| --- | ---: |
| Test records | 1,407 |
| Accuracy | 78.82% |
| Churn precision | 0.62 |
| Churn recall | 0.53 |
| Churn F1 | 0.57 |

The original notebook and application source are organized in a separate repository, along with reproducible data-preparation instructions. The model is educational, not production-ready. Full UI re-testing remains pending; the model has limited recall for the churn class. The public source dataset is [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv).

## Delivery routing simulation

**Completed algorithmic application · Python, object-oriented programming, data structures**

### Problem
Plan delivery routes under deadlines, capacity limits and package availability constraints, while tracking mileage and package status.

### Implementation
Used a custom hash table with separate chaining for package lookup and a deadline-aware greedy strategy to select feasible stops, with mileage as a tie-breaker. Modeled packages and trucks as objects and built a command-line interface for querying status at different times.

### Verified outcome
The original implementation was rerun using authorized local data: 40 distinct packages delivered within their deadlines over 119.20 total miles. The program is a constrained simulation with scenario-specific assignments; it does not guarantee a globally optimal route. Supplied university data is not publicly redistributed.

## Applied artificial intelligence

**Three completed academic exercises · AIML, robotics simulation and ML design**

| Project | What it demonstrates |
| --- | --- |
| Career-advising chatbot | Rule-based AIML patterns, dialogue flows, responses and fallback behavior |
| Reactive disaster-response robot | Sensor-driven obstacle avoidance in a CoppeliaSim educational simulation |
| Oncology readmission risk proposal | Supervised learning design, model selection, evaluation planning and responsible implementation considerations |

The chatbot excerpt's XML was validated; the full chatbot export and robot scene were not located for independent execution. The readmission study was a project design proposal, not a trained clinical model or deployed system. No patient data or medical recommendations are included.

## Additional projects

- [JavaFX inventory management](https://github.com/Nrobi71/Inventory-System-Java) — desktop interfaces and object-oriented application modeling.
- [PostgreSQL rental analytics](https://github.com/Nrobi71/DVD-Rentals-PostgreSQL) — relational reporting and data integration concepts.
- [C++ student roster](https://github.com/Nrobi71/Student-Roster) — classes, records, operations and validation.
- [Relational database design](https://github.com/Nrobi71/Coffee-Bagel-Database-Design) — normalization, relationships and SQL reporting.
- [UI design](https://github.com/Nrobi71/UI-Design) and [UX design](https://github.com/Nrobi71/UX-Design) — information architecture, prototypes and usability.
- [CRM software proposal](https://github.com/Nrobi71/Video-Game-Software-Project-Proposal) and [technical communication](https://github.com/Nrobi71/Dance-Studio-Tech-Comm) — requirements, planning and stakeholder communication.

Early learning projects are intentionally retained in my profile to show my progression. Original academic implementations and reports are distinguished from post-graduation portfolio documentation and verification, which were prepared with AI assistance.

[Return to my profile](https://github.com/Nrobi71).
