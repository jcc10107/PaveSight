# Initial Architecture Sketch

**Project:** PaveSight: A Web-Based Road Damage Detection and Geospatial Reporting System for San Pablo City, Laguna  
**Repository:** PaveSight  
**Project name:** PaveSight

This is a conceptual architecture for planning. It does not claim that the components have already been implemented.

## 1. Main components

1. **Resident interface** — captures report details, road photographs, and a GPS- or map-selected location.
2. **Web application / API** — validates incoming data, coordinates uploads and report creation, and serves data to authorized interfaces.
3. **Image storage** — stores uploaded road photographs with access controls.
4. **Detection service** — runs the selected object-detection configuration and returns class labels, bounding boxes, and confidence scores.
5. **Application database** — stores report metadata, coordinates, image references, detection outputs, user roles, review decisions, and status history.
6. **Administrator interface** — supports report review, verification, and status updates.
7. **Geospatial map and dashboard** — displays report locations and relevant report summaries.

## 2. Conceptual data flow

```mermaid
flowchart TD
    A[Resident] --> B[Web Reporting Interface]
    B --> C[Application API]
    C --> D[Image Storage]
    C --> E[Detection Service]
    E --> F[Detected Classes, Boxes, Confidence]
    F --> G[Application Database]
    C --> G
    H[Administrator] --> I[Admin Review Interface]
    I --> C
    G --> I
    G --> J[Geospatial Map and Dashboard]
```

## 3. Report submission flow

1. A resident opens the reporting interface.
2. The resident adds a road photograph and report details.
3. The location is captured using GPS or selected on the map and may be reviewed before submission.
4. The application validates the submission and stores the image and report metadata.
5. The detection service processes the image and returns supported damage classes, bounding boxes, and confidence scores.
6. The application associates the detection output with the report.
7. An administrator reviews the report and updates its verification or status information.
8. The map and dashboard display report information according to access permissions and review state.

## 4. Important limitations

- Machine detections are predictions and are not equivalent to engineering assessments.
- Administrators remain responsible for report verification and status updates.
- The prototype does not automatically rank repairs, schedule maintenance, estimate costs, or dispatch crews.
- Technology choices and deployment details remain subject to project-owner decisions and instructor approval.
