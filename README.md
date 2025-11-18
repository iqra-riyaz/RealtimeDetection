# 🧠 Real-Time Object Detection using OpenCV & MobileNet SSD

This project provides a simple and efficient **object detection system** using:

- **OpenCV’s DNN module**
- **MobileNet SSD (Caffe model)**
- **Webcam / Image / Video** input modes
- **Tkinter file chooser**
- **Bounding boxes + confidence scores**

The model detects **20 object classes**, including *person, dog, car, bicycle, tv*, and more.

---

## 🚀 Features

- ✔️ Real-time detection using **webcam**
- ✔️ Detect objects in **images**
- ✔️ Detect objects in **videos**
- ✔️ Fast & lightweight MobileNet SSD model
- ✔️ Automatic bounding boxes + confidence %
- ✔️ FPS monitoring for webcam/video
- ✔️ Clean Tkinter-based file selection

---

## 📁 Project Structure

```
📦 object-detection  
┣ 📂 models  
┃ ┣ deploy.prototxt  
┃ ┗ mobilenet_iter_73000.caffemodel  
┣ main.py  
┗ README.md  
```

---

## 📦 Installation

Install required packages:

```bash
pip install opencv-python imutils numpy
```

If Tkinter is missing (Linux only):

```bash
sudo apt install python3-tk
```

---

## 🧠 Pre-trained Model

This project uses the **MobileNet SSD** model trained on VOC.

Download/keep these files in the **models/** folder:

- `deploy.prototxt`  
- `mobilenet_iter_73000.caffemodel`

---

## ▶️ How to Run

Run the script:

```bash
python main.py
```

Choose an option:

```
1. Webcam
2. Image
3. Video
```

Enter the number and press Enter.

---

## 🔍 Supported Object Classes

MobileNet SSD detects **20 classes**:

- aeroplane  
- bicycle  
- bird  
- boat  
- bottle  
- bus  
- car  
- cat  
- chair  
- cow  
- diningtable  
- dog  
- horse  
- motorbike  
- person  
- pottedplant  
- sheep  
- sofa  
- train  
- tvmonitor  

---

## 🖼️ Program Output

- Bounding boxes drawn on detected objects  
- Class label + confidence percentage  
- Smooth FPS display for webcam/video  
- Clean OpenCV display windows  

---

## ⌨️ Controls

| Key | Action |
|-----|--------|
| q   | Quit webcam/video window |

---

## 🧩 How It Works (Short Summary)

1. Loads the MobileNet SSD model  
2. Converts each frame to a blob  
3. Performs a forward pass through the network  
4. Reads detection results  
5. Draws bounding boxes + labels  

---

## 🛠️ Troubleshooting

❌ **"Model files not found!"**  
Ensure the following exist inside the *models/* folder:

```
models/deploy.prototxt
models/mobilenet_iter_73000.caffemodel
```

❌ **Webcam not opening?**  
Try:

```python
cv2.VideoCapture(1)
```

---

## 📜 License

This project is open-source.  
You may modify, use, and share it freely.

---
