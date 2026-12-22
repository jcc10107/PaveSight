# Initial Risk Register

**Project:** A Web-Based Road Damage Detection and Geospatial Reporting System for San Pablo City, Laguna

Likelihood and impact are preliminary judgments and should be reviewed by the team.

| ID | Risk | Likelihood | Impact | Mitigation / response | Owner role | Status |
|---|---|---|---|---|---|---|
| R-01 | Limited computing resources may make local model training slow or impractical. | High | High | Run a small feasibility pilot; consider an approved cloud GPU or shared compute resource; record hardware and costs. | ML / Research Lead | Open |
| R-02 | Annotation issues or duplicate/near-duplicate images may affect dataset quality or cause data leakage. | Medium | High | Document known validation issues; keep suspected duplicate groups in the same partition; do not silently alter source annotations. | Dataset Lead | Open |
| R-03 | Visually related images may be split across partitions. | Medium | High | Use grouped splitting for identified near-duplicate candidates and document the split procedure. | Dataset Lead | Open |
| R-04 | Class imbalance may reduce performance on less frequent damage categories. | High | Medium | Report per-class metrics and class counts; justify any training strategies without changing evaluation partitions. | ML / Research Lead | Open |
| R-05 | Predictions may be mistaken for confirmed engineering assessments. | Medium | High | Label predictions clearly; require administrator review; state system limitations in the interface and documentation. | Requirements / UX Lead | Open |
| R-06 | GPS readings or manually selected locations may be inaccurate. | Medium | Medium | Allow users to review or adjust the map pin before submission. | Web / GIS Lead | Open |
| R-07 | Uploaded photographs and location information may expose personal or sensitive information. | Medium | High | Minimize collected data, restrict access, define retention practices, and avoid unnecessary personal information in public views. | Security / Documentation Lead | Open |
| R-08 | Integration between the web app, storage, database, map, and detector may take longer than expected. | Medium | High | Define interfaces early; integrate incrementally; test components with sample data. | Integration Lead | Open |
| R-09 | Schedule slippage may occur due to experiments, availability, or integration problems. | High | Medium | Maintain a prioritized backlog, assign owners, review progress weekly, and protect time for integration and testing. | Project Coordinator | Open |
| R-10 | A model/configuration may not meet practical accuracy or inference-time needs. | Medium | High | Compare at least two feasible configurations using consistent validation procedures and report limitations honestly. | ML / Research Lead | Open |
| R-11 | Hosting or map services may have usage limits or availability constraints. | Medium | Medium | Check applicable service terms and quotas; document dependencies and fallback behavior. | Deployment Lead | Open |
| R-12 | Unclear team ownership may leave tasks incomplete. | Medium | Medium | Replace role placeholders in task allocation with named owners and agree on deliverables. | Project Coordinator | Open |

## Review cadence

Review this register at each project milestone and after major technical or schedule changes. Update likelihood, impact, mitigation, owner, and status based on evidence.