# Initial Requirements

**Project title:** PaveSight: A Web-Based Road Damage Detection and Geospatial Reporting System for San Pablo City, Laguna

These are preliminary planning requirements based on the currently agreed project scope. They require review by the project owner and instructor before being treated as final specifications.

## Functional requirements

| ID | Requirement | Actor | Priority |
|---|---|---|---|
| FR-01 | Allow a resident to submit a road-damage report with required details. | Resident | High |
| FR-02 | Accept a road photograph as part of a report. | Resident | High |
| FR-03 | Allow a report location to be captured through GPS or selected on a map. | Resident | High |
| FR-04 | Validate required fields before accepting a report. | System | High |
| FR-05 | Process a submitted image using the selected object-detection configuration. | System | High |
| FR-06 | Return supported class labels, bounding boxes, and confidence scores when detections are produced. | System | High |
| FR-07 | Associate report information, image references, location, and detection output. | System | High |
| FR-08 | Provide an administrator interface for reviewing submitted reports. | Administrator | High |
| FR-09 | Allow an administrator to verify or reject a report based on the review process. | Administrator | High |
| FR-10 | Allow an administrator to update a report's status. | Administrator | High |
| FR-11 | Present report locations on a geospatial map. | Resident / Administrator | High |
| FR-12 | Provide a dashboard or summary view of available report information. | Administrator | Medium |
| FR-13 | Preserve report status and relevant review information for monitoring. | System | Medium |

## Preliminary non-functional requirements

| ID | Quality area | Initial requirement |
|---|---|---|
| NFR-01 | Usability | Reporting and review workflows should be understandable to intended users. |
| NFR-02 | Performance | Image processing and map display should be measured during testing; no unverified performance target is assumed. |
| NFR-03 | Reliability | The system should validate submissions and handle failed uploads or detection requests without silently losing report information. |
| NFR-04 | Security | Access to administrative functions and report data should be restricted according to user roles. |
| NFR-05 | Privacy | Collect only necessary report and location information and document how uploaded data is handled. |
| NFR-06 | Compatibility | Test the web interface on the browsers and devices selected by the team. |
| NFR-07 | Maintainability | Organize and version-control source code, configuration, and documentation. |

## Detection and evaluation requirements

- Target categories: D00 (longitudinal crack), D10 (transverse crack), D20 (alligator crack), and D40 (pothole).
- Compare at least two feasible object-detection configurations under the same data partitions and evaluation settings.
- Report precision, recall, F1-score, mAP@0.5, mAP@0.5:0.95, and inference time.
- Use validation data for configuration/model selection and reserve the held-out test partition for final evaluation.
- Record preprocessing, postprocessing, confidence/IoU settings, hardware, and inference measurement procedure.
- Do not describe detector output as a structural-severity assessment or automated repair priority.

## Scope exclusions

The current project does not provide automated structural-severity assessment, repair-priority ranking, maintenance scheduling, cost estimation, crew dispatch, or a guarantee of repair. Any geographic clustering is supplementary analysis only.

## Open decisions

The project owner must still confirm the technology stack, hosting arrangement, user roles and access rules, report fields and status values, image limits and retention policy, detector configurations and training environment, and instructor-approved schedule.