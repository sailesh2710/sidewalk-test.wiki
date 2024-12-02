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
   gitclone
#### Screenshot 1.1 (Screenshot of files uploaded to github)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="">

2. **Code Files:**
#### Screenshot 1.2 (Directory view of "temp" directory which contains the unziped files and directory structures)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="">

3. ** Android Studio Setup and Running:**
#### Screenshot 1.3 (Android Studio running where we have opened up project file in "temp" directory)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="">

#### Screenshot 1.4 (Running the application)
Simply hit the run button, allow android studio to build and deploy the application to your android device
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="">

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

<img width="500" alt="" src="https://github.com/user-attachments/assets/cfe5a367-de73-43ba-a4a1-9e1a2425d17a">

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

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/4da12f94-6c00-493b-bf44-a228835c019c">

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/0191875c-e341-4135-a03c-41d8b9d0dab6">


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

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/dae05c81-c833-4e9b-904c-9117fab9db05">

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

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/711878e1-1dd9-4bce-aa72-b638c114f549">

---

### Overall Description:
The app integrates Android and TensorFlow Lite models to analyze images for sidewalk-related detections and severity scoring. Its structure is well-organized, separating concerns between UI (activity_main.xml), logic (MainActivity.kt), and machine learning models (.tflite files). The app ensures a responsive user interface by utilizing asynchronous processing and provides meaningful visual and textual feedback to users.


---

## Testing

1. **Starting application:**

<div align="center">
  <img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/c2b05602-03fc-4e30-bdf8-c98b989ea18f">
</div>


2. **Upload an image by clicking on the button:**

<div align="center">

<img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/c1d0773a-e55d-40fb-9f0f-4e7e47109808"> </div>

3. **Choose an image:**

<div align="center"><img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/36beb654-c427-40df-8164-7069938cdd5c">

<img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/5408b134-35bb-41b5-85b9-0b0afe20d50d"></div>

4. **Output:**

<div align="center"><img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/1fee56e0-3943-4b4e-90e0-8aa583a41798"></div>

---

## Comments
Comments

---

## Youtube Video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/_1cygE1WyyI/0.jpg)](https://www.youtube.com/watch?v=_1cygE1WyyI)










   