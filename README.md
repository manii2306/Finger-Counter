---
license: mit
tags:
- object-detection
- yolov8
- license-plate
- roboflow
library_name: ultralytics
language:
- en
pipeline_tag: object-detection
---


## Training
- Base model: YOLOv8n
- Dataset: Finger count Computer Vision Model, 1594 images
- Epochs: 59

## Results
| mAP50 | mAP50-95 | Precision | Recall |
|-------|----------|-----------|--------|
|0.938  | 0.845    | 0.939     | 0.888  |

## Working
https://adobe.ly/4m4ybHt


## Limitations
When the contrast between the fingers and the background is less, model performs poorly.
