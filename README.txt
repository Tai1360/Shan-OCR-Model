============================================================
SHAN OCR SYSTEM
Line Segmentation and Text Recognition
Using CRNN + CTC
============================================================

1. PROJECT DESCRIPTION
------------------------------------------------------------

ระบบนี้เป็นระบบ Optical Character Recognition (OCR)
สำหรับภาษาไทใหญ่ (Shan Language)

พัฒนาขึ้นเพื่อแปลงภาพเอกสารภาษาไทใหญ่
ให้กลายเป็นข้อความ Unicode โดยอัตโนมัติ

ระบบประกอบด้วย 2 ส่วนหลัก

1. Line Segmentation
   ตรวจจับและแบ่งบรรทัดข้อความจากเอกสาร

2. Text Recognition
   อ่านข้อความจากภาพบรรทัดด้วยโมเดล CRNN

------------------------------------------------------------

OCR Pipeline

Document Image
      │
      ▼
Image Preprocessing
      │
      ▼
Line Detection
      │
      ▼
Line Cropping
      │
      ▼
CRNN Model
      │
      ▼
CTC Decoding
      │
      ▼
Shan Unicode Text

============================================================
2. PROJECT FILES
============================================================

shan_crnn_model_v1.2.keras

    โมเดล OCR หลัก
    ใช้สำหรับอ่านข้อความภาษาไทใหญ่

------------------------------------------------------------

char_map.json

    ตารางแปลง Character ↔ Index

    ใช้สำหรับแปลงผลลัพธ์จากโมเดล
    กลับเป็นข้อความ Unicode

------------------------------------------------------------

GreatHorKhamYangon.ttf

    ฟอนต์ภาษาไทใหญ่

    ใช้สำหรับแสดงผลข้อความ
    ใน Matplotlib และระบบแสดงผล

------------------------------------------------------------

ocr_output_wih_mm.txt

    ไฟล์ผลลัพธ์ OCR

============================================================
3. IMAGE PREPROCESSING
============================================================

Cell 0 : Image Loading

- แตกไฟล์ ZIP
- ค้นหารูปภาพ
- โหลดภาพแบบ Grayscale
- รองรับ Unicode Filename
- Resize ภาพเป็น

      1500 × 2000 pixels

------------------------------------------------------------

Cell 1 : Gaussian Blur + Otsu Threshold

Gaussian Blur

Kernel Size = (5,5)

เพื่อลด Noise

จากนั้นใช้

Otsu Threshold (Binary Inverted)

ผลลัพธ์

Background = Black
Text       = White

------------------------------------------------------------

Cell 2 : Erosion

Kernel = (2,2)

ใช้ลดความหนาของตัวอักษร

วัตถุประสงค์

- ลดการเชื่อมติดกันของตัวอักษร
- เตรียมภาพสำหรับ Dilate

------------------------------------------------------------

Cell 3 : Horizontal Dilation

Kernel Size

kx = max(15, width // 1300)

ใช้รวมตัวอักษรในบรรทัดเดียวกัน
ให้กลายเป็นก้อนข้อความเดียว

------------------------------------------------------------

Cell 4 : Morphological Closing

Kernel Size

ky = max(3, height // 300)

ใช้ปิดช่องว่างเล็ก ๆ

ช่วยให้ก้อนข้อความสมบูรณ์ขึ้น

------------------------------------------------------------

Cell 5 : Contour Detection

ใช้

cv2.findContours()

ค้นหากรอบข้อความ

เงื่อนไขการกรอง

MIN_H = 24 pixels
MIN_W = 90 pixels

กรอบที่เล็กกว่าค่านี้
จะถูกตัดออกเป็น Noise

============================================================
4. LINE SEGMENTATION
============================================================

หลังจากหา Contours แล้ว

ระบบจะรวม Contours
ให้กลายเป็นบรรทัดข้อความ

เงื่อนไขการรวม

Y_OVERLAP_RATIO = 0.30

หาก Bounding Box
มีการซ้อนทับกันในแกน Y

มากกว่า 30%

จะถือว่าอยู่ในบรรทัดเดียวกัน

ผลลัพธ์สุดท้าย

Detected Lines
(Line Bounding Boxes)

============================================================
5. OCR MODEL
============================================================

Architecture

CRNN
(Convolutional Recurrent Neural Network)

------------------------------------------------------------

Model Components

CNN
↓
Feature Extraction

BiLSTM
↓
Sequence Learning

CTC Layer
↓
Sequence Decoding

------------------------------------------------------------

Model File

shan_crnn_model_v1.2.keras

------------------------------------------------------------

Custom Layer

CTCLossLayer

============================================================
6. TEXT DECODING
============================================================

ระบบใช้

CTC Greedy Decoder

เพื่อแปลงผลลัพธ์จากโมเดล

Probability Sequence

ให้กลายเป็น

Unicode Text

โดยอ้างอิงจาก

char_map.json

============================================================
7. LINE IMAGE PREPARATION
============================================================

ก่อนส่งเข้าโมเดล

ภาพแต่ละบรรทัดจะถูก

1. Crop

2. Resize

   Target Height = 54 pixels

3. Preserve Aspect Ratio

4. Normalize

   Pixel Range = [0,1]

5. Add White Padding

เพื่อป้องกันปัญหา

MaxPooling Error

============================================================
8. OCR PREDICTION
============================================================

Function

predict_from_line_boxes_on_resized()

ทำงานดังนี้

1. รับ Bounding Box ของบรรทัด

2. Crop ภาพ

3. Resize เป็น 54 pixels

4. Normalize

5. ส่งเข้า CRNN

6. Decode ด้วย CTC

7. คืนค่าข้อความภาษาไทใหญ่

============================================================
9. BATCH PROCESSING
============================================================

ระบบรองรับ OCR หลายภาพพร้อมกัน

ขั้นตอน

1. แตกไฟล์ ZIP

2. โหลดภาพทั้งหมด

3. Resize ความสูงเป็น 54 pixels

4. คำนวณความกว้างสูงสุด

5. เติม Padding สีขาว

6. รวมเป็น Batch

7. ทำนายพร้อมกัน

8. แสดงผลภาพและข้อความ OCR

============================================================
10. REQUIREMENTS
============================================================

Python 3.x

TensorFlow

OpenCV

NumPy

Matplotlib

Pillow

============================================================
PROJECT INFORMATION
============================================================

Project:
Shan OCR System

Research Topic:
Development of Optical Character Recognition
for Shan Language Using CRNN and CTC Loss

Developer:
Seng Murng Nyar Na

Institution:
Kasetsart University

Faculty:
[Faculty of Science]

Department:
[Computer Science]

Year:
2026

Contact:
yorthurng@gmail.com

============================================================
END OF FILE
============================================================