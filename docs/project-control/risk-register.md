# Initial Risk Register

**Project:** PaveSight: A Web-Based Road Damage Detection and Geospatial Reporting System for San Pablo City, Laguna

Likelihood and impact are preliminary judgments and should be reviewed by the project owner and instructor.

| ID | Risk | Likelihood | Impact | Mitigation / response | Owner role | Status |
|---|---|---|---|---|---|---|
| R-01 | Limited computing resources may make local model training slow or impractical. | High | High | Run a small feasibility pilot; consider an approved cloud GPU or shared compute resource; record hardware and costs. | Sole Project Member | Open |
| R-02 | Annotation issues or duplicate/near-duplicate images may affect dataset quality or cause data leakage. | Medium | High | Document known validation issues; keep suspected duplicate groups in the same partition; do not silently alter source annotations. | Sole Project Member | Open |
| R-03 | Visually related images may be split across partitions. | Medium | High | Use grouped splitting for identified near-duplicate candidates and document the split procedure. | Sole Project Member | Open |
| R-04 | Class imbalance may reduce performance on less frequent damage categories. | High | Medium | Report per-class metrics and class counts; justify any training strategies without changing evaluation partitions. | Sole Project Member | Open |
| R-05 | Predictions may be mistaken for confirmed engineering assessments. | Medium | High | Label predictions clearly; require administrator review; state system limitations in the interface and documentation. | Sole Project Member | Open |
| R-06 | GPS readings or manually selected locations may be inaccurate. | Medium | Medium | Allow users to review or adjust the map pin before submission. | Sole Project Member | Open |
| R-07 | Uploaded photographs and location information may expose personal or sensitive information. | Medium | High | Minimize collected data, restrict access, define retention practices, and avoid unnecessary personal information in public views. | Sole Project Member | Open |
| R-08 | Integration between the web app, storage, database, map, and detector may take longer than expected. | Medium | High | Define interfaces early; integrate incrementally; test components with sample data. | Sole Project Member | Open |
| R-09 | Schedule slippage may occur due to experiments, availability, or integration problems. | High | Medium | Maintain a prioritized backlog, assign owners, review progress weekly, and protect time for integration and testing. | Sole Project Member | Open |
| R-10 | A model/configuration may not meet practical accuracy or inference-time needs. | Medium | High | Compare at least two feasible configurations using consistent validation procedures and report limitations honestly. | Sole Project Member | Open |
| R-11 | Hosting or map services may have usage limits or availability constraints. | Medium | Medium | Check applicable service terms and quotas; document dependencies and fallback behavior. | Sole Project Member | Open |
| R-12 | A single-person workload may create bottlenecks or delay parallel work. | High | Medium | Prioritize critical tasks, keep the backlog realistic, work in milestones, and raise schedule risks early. | Sole Project Member | Open |

## Review cadence

Review this register at each project milestone and after major technical or schedule changes. Update likelihood, impact, mitigation, owner, and status based on evidence.