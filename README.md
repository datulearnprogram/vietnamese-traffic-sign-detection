# Vietnamese Traffic Sign Recognition (Object Detection)

Đồ án nhận diện biển báo giao thông Việt Nam theo hướng phát hiện đối tượng đầu-cuối (end-to-end Object Detection), so sánh kiến trúc Two-stage (`Faster R-CNN MobileNetV3-Large FPN`) với One-stage (`YOLOv8n`, `YOLOv8s`, `YOLOv8m`).

## 1. Dữ liệu và Tiền xử lý

- **Nguồn dữ liệu:** [Vietnamese Traffic Signs (maitam/vietnamese-traffic-signs)](https://www.kaggle.com/datasets/maitam/vietnamese-traffic-signs) trên Kaggle.
- **Lọc lớp & kiểm tra chất lượng:** Giữ lại **45/52 lớp** (`MIN_TRAIN_SAMPLES = 15`, chỉ lọc trên tập Train), `SEED = 42`, **0 ảnh trùng tên** giữa Train/Test và **0 bounding box suy biến**.
- **Tắt lật ngang (`fliplr = 0.0`):** Giữ nguyên hướng ngữ nghĩa của các biển báo rẽ trái/phải.

| Tập dữ liệu | Số ảnh | Số bounding box |
| :--- | :---: | :---: |
| Train | 2,169 | 5,693 |
| Validation (`VAL_SIZE = 0.15`) | 383 | 922 |
| Test | 639 | 1,617 |
| **Tổng cộng** | **3,191** | **8,232** |

## 2. Kết quả trên tập Test (639 ảnh, 1,617 box, 640×640)

| Model | Precision (%) | Recall (%) | mAP@50 (%) | mAP@50-95 (%) | FPS | File Size (MB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Faster R-CNN MobileNetV3 | 86.43 | 78.42 | 80.91 | 44.82 | 33.39 | 73.36 (FP32) |
| YOLOv8n | 94.53 | 95.50 | 97.37 | 73.80 | **56.72** | **6.23** (FP16) |
| **YOLOv8s (đề xuất)** | 94.71 | **97.78** | 98.28 | 76.92 | 51.47 | 21.51 (FP16) |
| YOLOv8m | **96.82** | 97.69 | **98.67** | **79.38** | 28.95 | 49.67 (FP16) |

**Lựa chọn mô hình:** `YOLOv8s` đạt điểm cân bằng tối ưu với `mAP@50 = 98.28%`, **Recall cao nhất (97.78%)**, tốc độ **51.47 FPS** (gồm cả thời gian đọc ảnh `cv2.imread`) và dung lượng tệp **21.51 MB**.

## 3. Lưu ý kỹ thuật

- `Faster R-CNN` huấn luyện 25 epochs (`AdamW`, lưu `.pth` ở FP32, đánh giá P/R tại ngưỡng cố định `conf = 0.5` bằng `torchmetrics`), trong khi `YOLOv8` huấn luyện tối đa 50 epochs (`patience = 15`, lưu `.pt` ở FP16, đánh giá P/R tại ngưỡng tối ưu F1 của Ultralytics).
- FPS đo trên đơn ảnh bao gồm cả thao tác đọc ảnh `cv2.imread` từ ổ đĩa.

## 4. Cấu trúc repository

- `notebooks/`: Notebook huấn luyện và đánh giá trên Kaggle GPU.
- `report/`: Báo cáo chi tiết đồ án (`Báo cáo_TrafficsignRegc.docx`).
- `results/`: Bảng CSV tổng hợp và biểu đồ trực quan.

## 5. Tài liệu tham khảo chính

1. Mai Tam, *Vietnamese Traffic Signs*, Kaggle Dataset.
2. `iamdinhthuan`, *Traffic-sign-VietNam-recognition*, GitHub.
3. Dinh Thuan Nguyen, Minh Khanh Phan, Duc Ngoc Minh Dang, *"Vietnamese Traffic Sign Recognition Using Deep Learning,"* ICIIT 2024 (`10.1145/3654522.3654528`).
4. *Traffic Sign Detection in Vietnam: An Experimental Study*, ResearchGate, 2025.