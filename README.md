# Real-Time Posture Estimation and Correction System

> **Team: Engineers Without Sleep**

An intelligent, real-time posture monitoring application designed to detect user posture anomalies and provide instant corrective feedback. Built to mitigate musculoskeletal strain from prolonged sitting or incorrect working postures, this system leverages computer vision and mobile technologies for accessible health tracking.

---

## 🚀 Project Overview

Poor posture is a leading cause of chronic back and neck pain. This project addresses this by utilizing a device's camera to run continuous posture analysis. By tracking key body landmarks, the application calculates joint angles in real-time and alerts the user when their posture deviates from ergonomic baselines.

**Key Highlights:**
* **Real-Time Processing:** Achieves high-frame-rate pose detection with minimal latency.
* **Algorithmic Accuracy:** Utilizes advanced computer vision to map spatial coordinates of the human body.
* **Cross-Language Architecture:** Seamlessly integrates a robust Python-based machine learning backend with a responsive Kotlin front-end interface.

---

## 🛠️ Technology Stack

* **Frontend / Mobile UI:** Kotlin
* **Backend / ML Processing:** Python
* **Computer Vision & Pose Estimation:** [e.g., MediaPipe / OpenCV / TensorFlow Lite]
* **Scripting & Automation:** Shell, PowerShell

---

## 📂 Repository Structure

All project assets, documentation, and source codes are meticulously categorized for easy navigation and evaluation.

| Directory | Description |
| :--- | :--- |
| `/Code` | Contains all application source code, including Kotlin UI components and Python computer vision scripts. |
| `/Demos` | Includes a public Google Drive link showcasing a full video demonstration of the working project. |
| `/Presentation` | Contains the `.pdf` presentation slides utilized during the final project evaluation. |
| `/Report` | Comprehensive technical report detailing the system architecture, mathematical models, and testing results. |

---

## ⚙️ Core Features

1. **Live Landmark Detection:** Accurately maps crucial body points (shoulders, spine, ears, hips) in a 2D/3D space.
2. **Angle Calculation Algorithms:** Computes the vectors between joints to determine neck inclination and spinal alignment.
3. **Threshold-Based Alerts:** Triggers visual/audio warnings when the user slumps or holds a damaging posture for a prolonged duration.
4. **User-Friendly Dashboard:** A clean, intuitive interface providing live feedback without disrupting the user's workflow.

---

## 💻 Installation & Setup

### Prerequisites
* Android Studio (for Kotlin development)
* Python 3.8+
* Pip / Conda (for Python dependencies)

### Local Deployment
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/AdityaSingh718/Pose-detection-app.git](https://github.com/AdityaSingh718/Pose-detection-app.git)
   cd Pose-detection-app/Code
   ```

2. **Setup the Python Environment:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application:**
   * Provide the specific commands required to launch the backend script or build the Kotlin application via your IDE.
   ```bash
   python main.py  # Replace with actual execution command
   ```

---

## 📈 Future Scope

* **Integration with Wearables:** Syncing data with smartwatches or health platforms for comprehensive well-being tracking.
* **Custom User Profiles:** Adapting ergonomic baseline thresholds based on individual user height and medical requirements.
* **Historical Data Analytics:** Providing users with weekly reports on their posture improvements over time.
