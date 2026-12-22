# PaveSight

**Project title:** PaveSight: A Web-Based Road Damage Detection and Geospatial Reporting System for San Pablo City, Laguna

PaveSight is an individual academic project focused on road-damage detection, geospatial reporting, and administrative monitoring. The proposed system is intended to support road-damage documentation and monitoring in San Pablo City, Laguna through image-based damage detection, geospatial reporting, and administrative review.

## Project overview

The planned platform allows a resident to submit a road-damage report with a photograph, a location captured through GPS or selected on a map, and relevant report details. An object-detection component identifies visible road-damage categories and returns bounding boxes and confidence scores. Administrators review submitted reports, verify information, and update report statuses. A map and dashboard present the geographic distribution and status of reports.

## Detection classes

| Code | Category |
|---|---|
| D00 | Longitudinal crack |
| D10 | Transverse crack |
| D20 | Alligator crack |
| D40 | Pothole |

The detector identifies visible categories in submitted images. Its output is not a structural engineering assessment and should not be interpreted as a certified evaluation of road condition.

## Research component

The research compares at least two feasible object-detection configurations using the same labeled dataset partitions and evaluation settings. Planned evaluation measures include precision, recall, F1-score, mAP@0.5, mAP@0.5:0.95, and inference time. Validation data will guide model/configuration selection; a held-out test partition will be reserved for final evaluation.

The RDD2022 official test folders contain images without public ground-truth annotations. Quantitative evaluation will therefore use a documented split of the labeled data. Dataset validation findings and known unresolved annotation issues must be documented rather than silently treated as corrected.

## System boundaries

PaveSight is a reporting and monitoring support tool. The current scope does **not** include automated structural-severity assessment, repair-priority ranking, maintenance scheduling, cost estimation, crew dispatch, or guarantees that a submitted road report will be repaired. Any geographic clustering (such as DBSCAN) is supplementary and does not determine damage severity or repair priority.

## Current project status

This repository currently stores project planning and control artifacts. System implementation, model training, and final evaluation results should only be described as completed after they have actually been performed and verified.

## Repository guide

- `README.md` — project overview and repository guide.
- `docs/project-control/` — requirements, architecture, risk register, schedule, and reuse/technology assessment.
- `planning/` — individual task allocation and project backlog.

## Project details

- **Project name:** PaveSight
- **Repository name:** PaveSight
- **Study location:** San Pablo City, Laguna
- **Dataset basis:** Road Damage Detection 2022 (RDD2022)
- **Research focus:** comparative evaluation of feasible object-detection configurations and a geospatial road-reporting prototype
- **Project arrangement:** Individual project; one project member is responsible for all workstreams.

## Project member

This is an individually completed project. All planning, research, dataset preparation, model experimentation, web development, geospatial integration, testing, and documentation responsibilities are assigned to the sole project member. The task-allocation file records the responsibilities under one owner.

See `docs/project-control/` and `planning/` for the initial requirements, architecture sketch, schedule, risk register, backlog, and task-allocation record.
