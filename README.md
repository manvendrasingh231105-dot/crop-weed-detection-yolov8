Crop & Weed Detection using YOLOv8


Project Overview->

This project implements an object detection model to detect crops and weeds in agricultural field images using YOLOv8.
The objective is to support precision agriculture by identifying weeds automatically.

Dataset->

1300 annotated images
Resolution: 512×512
Format: YOLO annotation format
Classes:
0 → Crop
1 → Weed

Model Details->

Model: YOLOv8n
Framework: Ultralytics
Epochs: 50
Batch size: 16
Image size: 512
Environment: Kaggle GPU

Training Results->

mAP50: 0.8989
Loss decreased steadily over epochs
Model successfully detected crops and weeds


How to Run->

pip install ultralytics
from ultralytics import YOLO
model = YOLO("best.pt")
model.predict("image.jpg", show=True)

Project Structure->
crop-weed-detection/
│
├── notebook.ipynb
├── best.pt
├── results.png
├── confusion_matrix.png
└── sample_predictions/

Author

Manvendra Singh
B.Tech(Informatin Technology) Student 
