# W1-C | Reuse and Technology Assessment

**Project title:** PaveSight: A Web-Based Road Damage Detection and Geospatial Reporting System for San Pablo City, Laguna  
**Project arrangement:** Individual project  
**Prepared by:** Camille Jean M. Ongkiatco  
**Status:** Preliminary assessment. Final framework versions, model configurations, and the complete dependency list will be confirmed during implementation.

## 1. Purpose and scope of the assessment

This assessment identifies existing road-damage detection approaches and reusable technologies that can support PaveSight. It compares candidate object-detection methods, application frameworks, image-processing libraries, and geospatial tools. The purpose is to select technologies based on suitability, computing requirements, maintainability, and licensing obligations, while distinguishing reused resources from components that will be developed for the project.

PaveSight is intended to let residents submit road-damage photographs and location information. An object-detection component will identify visible damage categories and return predicted labels, bounding boxes, and confidence scores. Administrators will review reports, verify submitted information, and update report statuses. A geospatial map and dashboard will present report locations and summaries.

The system is a reporting and monitoring support tool. It will not assess structural severity, automatically rank repairs, schedule maintenance, estimate costs, or dispatch repair crews.

## 2. Existing methods and related solutions

### 2.1 RDD2022 and established road-damage detection research

The Road Damage Dataset 2022 (RDD2022) is a multi-national dataset released through the Crowdsensing-based Road Damage Detection Challenge. Its published data article describes 47,420 road images collected from Japan, India, the Czech Republic, Norway, the United States, and China, with more than 55,000 damage annotations. Its target categories include longitudinal cracks, transverse cracks, alligator cracks, and potholes. These categories correspond to PaveSight's four target classes: D00, D10, D20, and D40 (Arya et al., 2022; Arya et al., 2024).

The CRDDC-2022 challenge provides evidence that more than one object-detection family is relevant to this problem. The challenge summary describes submissions using one-stage and two-stage detectors. Its leading combined-country solution used an ensemble of YOLO-series and Faster R-CNN-series models and achieved an F1 score of approximately 0.76 on the challenge's combined test data (Arya et al., 2022). This result demonstrates the relevance of these detector families, but it is not a performance target or a directly comparable baseline for PaveSight because the challenge's data partitions, training procedures, and ensemble design differ from the planned experiment.

Other published work has adapted YOLO architectures for road-damage detection. For example, Jiang (2024) reported an optimized YOLOv8-based approach evaluated on RDD2022. The study indicates that YOLO-family models remain an active approach for this problem. Its reported results should not be directly compared with PaveSight's future results unless the same dataset partition, preprocessing, evaluation protocol, and metric definitions are used.

### 2.2 Detection-method comparison

Object detectors are commonly grouped into one-stage and two-stage methods. One-stage detectors predict object classes and locations directly from an image in a single detection pass. YOLO is an example of this approach. Two-stage detectors first generate candidate object regions and then classify and refine those regions. Faster R-CNN uses a Region Proposal Network for the proposal stage (Redmon et al., 2016; Ren et al., 2015).

| Candidate method | Detection approach | Advantages for PaveSight | Limitations / trade-offs |
|---|---|---|---|
| Ultralytics YOLO | One-stage object detection. Predicts classes and bounding boxes through one model pipeline. | Provides an integrated workflow for training, validation, prediction, and export. Compact model sizes can be evaluated for a balance of accuracy and inference time. | Results depend on model size, input resolution, and training configuration. Ultralytics' community software/model licensing requires an explicit open-source compliance decision. |
| Faster R-CNN through TorchVision | Two-stage detection using a Region Proposal Network followed by object classification and box refinement. | Provides a useful alternative detection architecture and an established implementation in TorchVision. Can serve as a comparison candidate if computing resources allow. | Its proposal-and-refinement workflow can require more computation and implementation effort than a compact one-stage model. |
| SSD / SSDLite through TorchVision | One-stage detection using predictions from feature maps at multiple scales. SSDLite is a lightweight SSD variant. | Provides a lighter alternative to investigate and is available in TorchVision's detection model collection. | Actual road-damage accuracy and inference time must be established experimentally; model availability alone does not guarantee suitability. |

YOLO and Faster R-CNN are therefore relevant methods to consider, while SSD/SSDLite provides another possible lightweight alternative. The project will not assume that a published model is automatically the best choice. Performance must be measured using PaveSight's documented data partitions and evaluation procedure.

## 3. Candidate frameworks and libraries

### 3.1 Object-detection framework

| Framework / library | Main use | Strengths | License and considerations |
|---|---|---|---|
| Ultralytics | YOLO model training, validation, prediction, and export. | Higher-level workflow reduces the amount of custom training code needed for an initial experiment. | Community software is offered under AGPL-3.0, with a separate Enterprise licensing option. Use requires reviewing the license obligations before it is incorporated into the application. |
| PyTorch and TorchVision | Model development and object detection, including Faster R-CNN, SSD, and SSDLite. | Flexible training and model configuration; multiple detector architectures are available within one ecosystem. | PyTorch and TorchVision use BSD-style / BSD 3-Clause licensing for their main code. Individual pretrained weights and other bundled components must still be checked separately. |

**Preliminary direction:** Ultralytics YOLO is the leading candidate for the initial detection experiment because it offers an integrated training and evaluation workflow and supports compact model configurations. The experiment may compare two compact model sizes from the same selected release to keep the training framework and evaluation process consistent. The exact release and model sizes have not yet been selected.

TorchVision remains the main alternative if the AGPL-3.0 obligations of Ultralytics are unsuitable or if a different detector architecture is required. A small feasibility test should be completed before finalizing the framework, because training time and inference speed depend on the model, image size, hardware, and batch configuration.

### 3.2 Image-processing library

OpenCV is a candidate library for image loading, resizing, format conversion, and image-preparation utilities. OpenCV versions 4.5.0 and later are licensed under Apache License 2.0; older versions use a different license (OpenCV, n.d.). The project should pin a compatible version and retain the required license notices.

Image processing will be limited to steps needed for preparing data, checking images, and passing images into the detector. Any resizing, normalization, or augmentation applied during experiments must be documented and applied consistently.

### 3.3 Web application technologies

The following technologies are candidates for the web portion of PaveSight. They are not yet recorded as final selections or installed dependencies.

| Candidate | Intended role | Reason for consideration | Main license |
|---|---|---|---|
| React | Front-end user interface | Component-based interface suitable for report submission, administrator review, and dashboards. | MIT |
| Vite | Front-end development and build tooling | Provides a development server and build process for a modern front-end project. | MIT |
| Express | Back-end web framework and API | Lightweight Node.js framework for handling report, user, and application API requests. | MIT |
| PostgreSQL | Relational database | Suitable for structured report records, user information, status history, and geographic coordinates. | PostgreSQL License |

The final web stack should be selected after checking the developer's familiarity, required integration with the Python detection service, hosting needs, and the project's implementation workload. PostgreSQL can store latitude and longitude as numeric coordinate fields. A spatial extension should only be added if its features are required and its license is reviewed.

### 3.4 Geospatial mapping

Leaflet is a candidate JavaScript library for presenting an interactive map, markers, and report locations. Leaflet is distributed under the BSD 2-Clause license. It provides map interaction functionality but does not itself provide map imagery; a separate tile provider is required (Leaflet, n.d.).

OpenStreetMap (OSM) is a possible source of map data. OSM data is licensed under the Open Data Commons Open Database License (ODbL), which requires appropriate attribution and has share-alike conditions for certain adapted databases (OpenStreetMap Foundation, n.d.). The public OSM tile server also has a separate usage policy, offers best-effort availability without a service-level guarantee, and may block use that does not follow its policy. Therefore, the project must not assume that the public tile server is an unrestricted production hosting service. The selected tile provider and its terms must be documented separately.

## 4. Selection rationale and preliminary technology direction

The preliminary direction is to use a compact YOLO configuration for the initial detection experiments, OpenCV for image preparation, and a web interface connected to an application API, database, and Leaflet-based map. These technologies match the planned functions of image-based detection, report submission, administrator review, and location visualization.

The selection remains provisional for three reasons:

1. **Computing feasibility:** the selected detector must be trainable or fine-tunable within available computing resources. A small pilot should be used to determine practical input size, batch size, and training configuration. Cloud GPU access may be necessary for training; inference should also be measured on the intended deployment hardware.
2. **License compatibility:** Ultralytics' AGPL-3.0 community license requires a deliberate decision about releasing the complete corresponding application source under AGPL-3.0 or obtaining an appropriate Enterprise license. If those terms are unsuitable, TorchVision provides an alternative with a more permissive BSD 3-Clause license for its main code.
3. **Integration and maintainability:** the web framework, database, map library, and detector service must be able to exchange report metadata, image references, coordinates, and detection outputs without unnecessary complexity.

The final selections will be recorded after the feasibility pilot and license review. No exact package versions, model weights, or dependency set are claimed as finalized in this assessment.

## 5. Dependency licenses and compliance considerations

The following license review covers the main candidates identified at this stage. It is not a complete dependency audit. Exact versions, transitive dependencies, pretrained weights, model files, and hosted services must be checked when the implementation dependencies are selected.

| Component / resource | Current license information found | Action required |
|---|---|---|
| Ultralytics YOLO | AGPL-3.0 community license; Enterprise option available. | Decide whether the complete corresponding source will be released under AGPL-3.0 or whether another detector framework is more suitable. Do not treat public repository visibility alone as proof of license compliance. |
| PyTorch / TorchVision | BSD-style / BSD 3-Clause for the main project code. | Retain license notices and check individual pretrained-weight terms and bundled third-party components. |
| OpenCV 4.5.0+ | Apache License 2.0. | Pin the version and preserve the license and attribution notices. |
| React | MIT. | Preserve the copyright and license notice. |
| Vite | MIT. | Preserve the copyright and license notice. |
| Express | MIT. | Preserve the copyright and license notice. |
| PostgreSQL | PostgreSQL License, a permissive license similar to BSD/MIT. | Preserve the required notice and review any added extensions separately. |
| Leaflet | BSD 2-Clause. | Retain copyright and license notices. |
| OpenStreetMap data | ODbL. | Display appropriate attribution and follow the database license conditions. |
| OpenStreetMap public tile service | Separate tile usage policy; best-effort service without an SLA. | Follow the tile policy or select another suitable tile provider. |

### RDD2022 dataset license issue

The RDD2022 dataset requires special attention. The Sekimoto Lab repository states that the dataset images are available under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). The same GitHub repository also displays an MIT license for its repository code; the code license should not be confused with the separate license stated for the dataset images. A third-party dataset catalog record for the Figshare dataset lists Creative Commons Attribution 4.0 International (CC BY 4.0). These records therefore show different license descriptions for the dataset.

Before redistributing dataset images, annotations, or derived dataset packages, the project owner should verify the authoritative license information attached to the original Figshare record and, where applicable, the individual image records. Until this is resolved, the project should use the dataset for research only in accordance with the applicable terms, cite the dataset article, retain source information, and avoid republishing the raw dataset in the PaveSight repository.

## 6. Reuse plan

| Existing resource | Planned reuse | Work to be performed specifically for PaveSight |
|---|---|---|
| RDD2022 images and annotations | Use the selected labeled training subsets as the research dataset, subject to license verification. | Prepare a documented class mapping, inspect annotations, identify duplicate groups, and create leakage-aware train/validation/test partitions. |
| Existing object-detection framework | Reuse the selected framework's model architecture, training utilities, validation tools, and prediction functions. | Configure the four target classes, prepare data in the required format, run the controlled experiments, and record metrics and settings. |
| Pretrained model weights, if used | Use only weights whose terms permit the intended research use and whose source is recorded. | Fine-tune on the selected road-damage data and evaluate on the held-out test partition. |
| OpenCV | Reuse image I/O and preprocessing functions. | Define and document image preprocessing used in the experiment and application. |
| Web framework and database, once selected | Reuse established routing, UI, data-access, and persistence functions. | Develop the PaveSight report workflow, administrator review workflow, API integration, data schema, and status management. |
| Leaflet and selected map tiles | Reuse map display, markers, and map interaction features. | Connect report coordinates to map markers, implement location selection, and provide appropriate map attribution. |
| Published research and documentation | Use as theoretical and technical references; cite the original sources. | Conduct the PaveSight-specific comparison, analyze results, and explain limitations. |

The project will not claim ownership of reused datasets, pretrained weights, or third-party libraries. Source citations, license notices, and version information will be kept with the project documentation. Custom contributions will include the data preparation procedure, experiment configuration, evaluation records, application integration, report workflows, and geospatial reporting features.

## 7. Planned evaluation and decision procedure

At least two feasible detector configurations will be evaluated using the same labeled data partitions and evaluation settings. The validation set will be used for model/configuration selection, while the held-out test partition will be reserved for the final evaluation.

The planned metrics are precision, recall, F1-score, mAP@0.5, mAP@0.5:0.95, and median inference time per image. Inference timing will use batch size one, the same hardware and preprocessing/postprocessing procedure, and a warm-up period before measurement. The confidence threshold used for F1-score will be selected using validation data and fixed before test evaluation.

The preferred configuration will be the feasible candidate with the higher validation mAP@0.5:0.95. If the difference is 0.01 or less, the faster median inference time will be used as the tie-breaker. Final test metrics will be reported only after the model and evaluation procedure are fixed. Published scores from other studies will be used as context and not as direct substitutes for PaveSight's own experimental results.

## 8. Conclusion

Existing research and tools provide a practical foundation for PaveSight. YOLO, Faster R-CNN, and SSD/SSDLite represent relevant object-detection approaches, while OpenCV, web frameworks, relational databases, Leaflet, and OpenStreetMap provide reusable components for image processing, application development, and geospatial reporting.

The preliminary direction is a compact YOLO-based detection experiment with an application architecture that connects resident reporting, image storage, detection results, administrator review, and map visualization. Final technology choices remain subject to a computing feasibility pilot and license verification, particularly the AGPL-3.0 conditions for Ultralytics and the conflicting RDD2022 dataset license descriptions.

## References

Arya, D., Maeda, H., Ghosh, S. K., Toshniwal, D., & Sekimoto, Y. (2022). *RDD2022: A multi-national image dataset for automatic road damage detection*. arXiv. https://arxiv.org/abs/2209.08538

Arya, D., Maeda, H., Ghosh, S. K., Toshniwal, D., Sharma, M., Pham, V. V., Zhong, J., Al-Hammadi, M., Shami, M. B., Nguyen, D., Cheng, H., Zhang, J., Klein-Paste, A., Mork, H., Lindseth, F., Seto, T., Mraz, A., Kashiyama, T., & Sekimoto, Y. (2022). *Crowdsensing-based Road Damage Detection Challenge (CRDDC-2022)*. arXiv. https://arxiv.org/abs/2211.11362

Arya, D., et al. (2024). RDD2022: A multi-national image dataset for automatic road damage detection. *Geoscience Data Journal, 11*(4), 846–862. https://doi.org/10.1002/gdj3.260

Jiang, Y. (2024). Road damage detection and classification using deep neural networks. *Discover Applied Sciences, 6*, Article 421. https://doi.org/10.1007/s42452-024-06129-0

Leaflet. (n.d.). *License*. https://github.com/Leaflet/Leaflet/blob/main/LICENSE

OpenCV. (n.d.). *License*. https://opencv.org/license/

OpenStreetMap Foundation. (n.d.). *Copyright and license*. https://www.openstreetmap.org/copyright

OpenStreetMap Foundation. (n.d.). *Tile usage policy*. https://operations.osmfoundation.org/policies/tiles/

PostgreSQL Global Development Group. (n.d.). *PostgreSQL license*. https://www.postgresql.org/about/licence/

PyTorch. (n.d.). *License*. https://github.com/pytorch/pytorch/blob/main/LICENSE

PyTorch. (n.d.). *TorchVision object detection models*. https://docs.pytorch.org/vision/stable/models.html

Redmon, J., Divvala, S., Girshick, R., & Farhadi, A. (2016). You only look once: Unified, real-time object detection. *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition*, 779–788. https://openaccess.thecvf.com/content_cvpr_2016/html/Redmon_You_Only_Look_CVPR_2016_paper.html

Ren, S., He, K., Girshick, R., & Sun, J. (2015). Faster R-CNN: Towards real-time object detection with region proposal networks. *Advances in Neural Information Processing Systems, 28*. https://arxiv.org/abs/1506.01497

React. (n.d.). *License*. https://github.com/react/react/blob/main/LICENSE

Sekimoto Lab. (n.d.). *RoadDamageDetector*. https://github.com/sekilab/RoadDamageDetector

Ultralytics. (n.d.). *License*. https://www.ultralytics.com/license

Vite. (n.d.). *License*. https://github.com/vitejs/vite/blob/main/LICENSE

Express. (n.d.). *License and repository*. https://github.com/expressjs/express
