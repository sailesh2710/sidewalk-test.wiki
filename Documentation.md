## Overview
Visually impaired individuals often encounter significant challenges in navigating unmarked walkways and identifying potential hazards. We propose a computer vision solution designed to assist them in safely traversing walkways. This system will not only guide users along optimal paths but also detect and alert them to walkway imperfections, such as cracks or uneven surfaces, thereby enhancing their mobility and reducing the risk of injury.


## Table of Contents
- [Execution Instructions](#execution-instructions)
- [Code Description](#code-description)
- [Testing](#testing)
- [Comments](#comments)
- [Youtube Video](#youtube-video)

---

## Execution Instructions
Steps to Set Up and Run the Application

1. **Clone the Repository:** The android application is available in this repo

   ```bash
   git clone https://github.com/sailesh2710/sidewalk-test.git

<div align="center"><img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/729f6c2b-26e3-4297-87d9-2a3569f62af3"></div>

#### Screenshot 1.1 (Screenshot of files uploaded to github)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/4db42ef8-725b-4466-82bf-e5841a1d643b">


2. **Code Files:**
#### Screenshot 1.2 (Directory view of "temp" directory which contains the unziped files and directory structures)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/3cc71204-610f-4198-a52d-4a06fc4310d5">


3. **Android Studio Setup and Running:**
#### Screenshot 1.3 (Android Studio running where we have opened up project file in "temp" directory)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/db5c8c7b-3e2d-4afd-b77f-d72e8d0e785a">

#### Screenshot 1.4 (Running the application)
Simply hit the run button, allow android studio to build and deploy the application to your android device
<img width="800" src="https://github.com/user-attachments/assets/393a84a2-5a71-4182-84c6-c078444d4147">

---

## Code Description

### **1. AndroidManifest.xml**
This file defines the application’s essential information, including its package name, components, and permissions.

**Structure:**

•	The application is named com.example.sidewalktest.

•	The main entry point of the app is the MainActivity class, which is specified as the LAUNCHER activity.

•	The app uses the default AppCompat theme with dark action bar styling.

**Functionality:**

The manifest ensures the app is configured to launch properly with the main activity and sets up the required application metadata.

<img width="500" alt="" src="https://github.com/user-attachments/assets/585c4b13-4dd3-4d0f-886e-fe0b1fb7fb3e">

---

### 2. MainActivity.kt:
The main activity implements the app’s core functionality, handling image selection, running ML models, and updating the UI.

**Structure:**

•	The onCreate method initializes views (ImageView, Button) and loads TensorFlow Lite models (Sidewalkmodel, Regressionmodel).

•	The openImagePicker method starts an intent to select an image from the gallery.

•	The onActivityResult method handles the selected image and processes it.

•	The processSelectedImage method resizes the image and displays it in the ImageView.

•	The runModelsInParallel method runs two ML models concurrently:

•	Sidewalkmodel detects objects and highlights them in the image.

•	Regressionmodel calculates a severity score based on the processed image.

•	The runSidewalkModel method performs object detection using the Sidewalkmodel and draws detections on the image.

•	The runRegressionModel method predicts a severity score using the Regressionmodel.

•	Helper methods:
  
    •	nonMaximumSuppression filters overlapping detections to improve accuracy.
  
    • 	calculateIoU computes the Intersection over Union for bounding boxes.
  
    •	drawSidewalkDetections visually marks detections on the image.
  
    •	displaySeverityPrompt updates a TextView to show severity based on the regression score.

**Functionality:**

•	The app allows users to select an image, analyzes it with two ML models, and updates the UI to show detected objects and a severity prompt.

•	Implements concurrency using Kotlin Coroutines for smooth user experience.

•	Ensures models are closed properly in onDestroy.

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/4861e7c9-3b08-4c9e-a521-8d06757cfd08">

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/5045cd95-f690-4d06-bf78-5a351b6f89ef">


---


### 3. activity_main.xml:
Defines the layout for MainActivity.

**Structure:**

•	ImageView: Displays the selected and processed image, set to scale appropriately within the screen bounds.

•	Button: Triggers image selection.

•	TextView: Displays the severity score calculated by the Regressionmodel.

**Functionality:**

•	Provides a clean UI to select and display images.

•	Offers feedback via a severity prompt based on regression analysis.

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/ba7d02b7-5915-43ff-b5f0-cfa53e04b9a3">

---

### 4. ML Folder:
Contains the TensorFlow Lite model files:

**Sidewalkmodel.tflite:**

•	Performs object detection, returning bounding box coordinates and confidence scores.

•	Used to detect and annotate sidewalk-related features in the image.

**Regressionmodel.tflite:**

•	Predicts a single severity score based on the processed image.
	
•	Outputs a floating-point value that determines the level of severity.

**Functionality:**

•	The models enable AI-driven capabilities in the app.

•	The Sidewalkmodel draws bounding boxes for detected objects.

•	The Regressionmodel provides severity scoring to guide user action.

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/c445231f-4d29-488b-8e60-7c73faffd8e5">

---

### Overall Description:
The app integrates Android and TensorFlow Lite models to analyze images for sidewalk-related detections and severity scoring. Its structure is well-organized, separating concerns between UI (activity_main.xml), logic (MainActivity.kt), and machine learning models (.tflite files). The app ensures a responsive user interface by utilizing asynchronous processing and provides meaningful visual and textual feedback to users.


---

## Testing

1. **Starting application:**

<div align="center">
  <img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/ed92943d-73f4-444e-9efb-fba7c218f02b">
</div>


2. **Upload an image by clicking on the button:**

<div align="center">

<img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/0e040f85-81a4-458a-8473-4c1b2ece9df8"> </div>

3. **Choose an image:**

<div align="center"><img width="200" alt="Screenshot 2024-12-02 at 11 14 52 AM" src="https://github.com/user-attachments/assets/84b180f1-36ae-4098-82cc-e3d206860c9b">

<img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/15803e39-469e-410f-afb5-6778690c301e"></div>

4. **Output:**

<div align="center"><img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/fdf52b0c-df8c-4300-812e-1fd3cfd2bb39"></div>

---

## Comments
The detection model effectively identifies cracks in the selected images, demonstrating strong performance. Initially, it generated multiple bounding boxes for the same crack, leading to overlaps, but we implemented Non-Maximum Suppression (NMS) to consolidate and localize the bounding boxes, significantly improving the results. However, the regression model, intended to predict crack severity, does not provide accurate results in the app. We suspect the issue lies in the conversion to TensorFlow Lite (.tflite) format, potentially due to input shape mismatches or parameter issues. It is important to note that both models work perfectly on Google Colab for their respective tasks, with the regression model predicting severity with high accuracy in its original format. Due to time constraints, we focused on building the app despite this limitation, and while the regression functionality is limited, the detection model remains reliable and accurate, making the app a valuable tool for crack detection.

---

## Youtube Video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/cJLDH00csEc/0.jpg)](https://www.youtube.com/watch?v=cJLDH00csEc)


https://youtu.be/cJLDH00csEc










   