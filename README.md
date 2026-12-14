# AI-ML-Winter-Internship-2026
Artificial Intelligence and Machine Learning – Winter Internship 2026 at Plant Green Inertia.

## Internship Documentation
**Course:** Artificial Intelligence and Machine Learning
**Prompt task :** [View PDF](https://drive.google.com/file/d/1O9X5Fe18pvXRKVs7zHF6ZkFyHVJ_ZkVS/view?usp=drive_link)

## task 2: Sentiment Analysis with Emoji Detection

### Objective
To develop a Machine Learning model that analyses user text and identifies whether the sentiment is Positive, Negative, or Neutral.

### Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF
- Logistic Regression
- IPyWidgets

### Dataset
The dataset contains sentences classified into three categories:
- Positive
- Negative
- Neutral

### Working Process
1. Collect the text dataset.
2. Convert text into numerical features using TF-IDF.
3. Train the model using Logistic Regression.
4. Predict the sentiment of new sentences.
5. Display a suitable emoji based on the prediction.

### Sample Output

| Input | Sentiment | Emoji |
|---|---|---|
| I love this product | Positive | 😊 |
| I hate this movie | Negative | 😡 |
| The product is okay | Neutral | 😐 |

### Project Outcome
The system predicts the sentiment of user-entered text and displays a corresponding emoji automatically.

# Excel Student Marks Analysis

## Project Description
This project uses Microsoft Excel to manage and analyse student marks.

## Excel Functions Used
1. SUM – Calculates total marks.
2. AVERAGE – Calculates average marks.
3. MAX – Finds the highest mark.
4. MIN – Finds the lowest mark.
5. COUNT – Counts numerical values.
6. COUNTA – Counts non-empty cells.
7. COUNTIF – Counts students who passed.
8. IF – Determines Pass or Fail.

## Tools Used
- Microsoft Excel

## Project Outcome
Created a student marks database and performed basic calculations using Excel formulas.

# Real-Time Object Detection using OpenCV and YOLO

## 1. Project Description
This project detects objects in real time using a webcam. It uses the YOLO model to identify objects and OpenCV to capture and display video.

## 2. Technologies Used
- Python
- OpenCV
- Ultralytics YOLO

## 3. Features
- Detects objects using a webcam.
- Displays object names.
- Draws bounding boxes around detected objects.
- Works in real time.

## 4. Installation
Install the required libraries using:

```bash
pip install opencv-python
pip install ultralytics
```

## 5. How to Run
1. Download or clone this repository.
2. Open the project in VS Code.
3. Install the required libraries.
4. Run the following command:

```bash
python object_detection.py
```

5. The webcam will open and start detecting objects.
6. Press **Q** to close the application.

## 6. How It Works
- OpenCV captures video from the webcam.
- YOLO processes each video frame.
- The model identifies objects.
- Bounding boxes and object names are displayed on the screen.

## 7. Project Files
- `object_detection.py` – Main Python program.

## 8. Note
This project uses a pretrained YOLO model. Detection accuracy depends on the model and the objects being detected.

# Checking Model Results

## Objective
To evaluate a trained machine learning model by testing new examples and recording its predictions.

## Tools Used
- Python
- YOLO
- OpenCV
- VS Code
- Webcam

## Working Process
1. Load the pre-trained YOLO model.
2. Connect the webcam.
3. Capture real-time images.
4. Detect objects using YOLO.
5. Record predicted labels and confidence scores.
6. Compare predictions with actual objects.

## Test Results
Five objects were tested, and all five were correctly identified.

- Total tests: 5
- Correct predictions: 5
- Incorrect predictions: 0
- Sample accuracy: 100%

## Conclusion
The model successfully detected all five tested objects. This practical helped me understand predictions, confidence scores, model evaluation, and prediction errors.

# Student Task – Domain-Based Project Analysis

## 1. Project Title
**Real-Time Object Detection Using YOLO**

## 2. Real-World Problem

Identifying and detecting objects manually in images and videos takes time. In applications such as traffic monitoring, security surveillance, and smart systems, automatic object detection is needed.

## 3. Objective

The main objective of this project is to develop an AI-based system that can automatically identify and locate different objects in real-time using a webcam or camera.

## 4. Project Architecture

**Architecture Flow:**

Input (Webcam / Camera)
↓
Image Capturing
↓
Image Processing (OpenCV)
↓
YOLO Pre-trained Model
↓
Object Detection and Classification
↓
Bounding Boxes and Confidence Scores
↓
Final Output (Detected Objects)

## 5. Programming Languages Used

- Python

## 6. Tools and Technologies Required

- Python – Main programming language.
- YOLO – Object detection model.
- OpenCV – Image and video processing.
- Ultralytics – YOLO implementation.
- VS Code – Development environment.
- Webcam – Capturing real-time images.

## 7. Working Process

1. First, connect a webcam to the computer.
2. Capture live video using OpenCV.
3. Pass each video frame to the YOLO model.
4. YOLO analyzes the image and identifies objects.
5. The model predicts the object names and confidence scores.
6. Bounding boxes are displayed around detected objects.
7. The results are shown on the computer screen in real-time.

## 8. Expected Output

The system should:
- Detect objects in real-time.
- Identify objects such as persons, bottles, mobile phones, and chairs.
- Display object names.
- Show confidence scores.
- Draw bounding boxes around detected objects.

## 9. Real-World Applications

- Traffic monitoring.
- Security surveillance.
- Self-driving vehicles.
- Smart parking systems.
- Industrial automation.

## 10. Conclusion

This project demonstrates how Artificial Intelligence and Machine Learning can be used to detect objects automatically. It helps us understand computer vision, image processing, object detection, and real-time prediction using YOLO.
