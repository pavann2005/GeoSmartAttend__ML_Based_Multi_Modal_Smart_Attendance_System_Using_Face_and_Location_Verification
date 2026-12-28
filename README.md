# GeoSmartAttend__ML_Based_Multi_Modal_Smart_Attendance_System_Using_Face_and_Location_Verification
# GeoSmartAttend – ML-Based Smart Attendance System

**An intelligent attendance management system integrating Facial Recognition and GPS-Based Location Verification to prevent proxy attendance.**

## 📌 Overview

GeoSmartAttend is a machine learning-based smart attendance management system that combines facial recognition with GPS-based geolocation verification to ensure secure and authentic attendance marking.

The system uses **OpenCV Haar Cascade** for face detection and **Local Binary Patterns Histogram (LBPH)** for facial recognition. It also uses the **Geopy** library to verify whether a user is physically present within an authorized 2 km radius of the institution.

Attendance is recorded only when both facial identity and geographical location are successfully verified.

## 🚀 Key Features

- **Face Detection:** Detects faces using OpenCV Haar Cascade.
- **Face Recognition:** Identifies registered users using the LBPH algorithm.
- **GPS Location Verification:** Validates the user's geographical coordinates.
- **2 KM Geofencing:** Restricts attendance marking to the authorized institutional radius.
- **Student Registration:** Allows registration and collection of facial image samples.
- **Model Training:** Trains the LBPH facial recognition model using registered datasets.
- **Real-Time Verification:** Combines facial recognition and location validation.
- **Attendance Management:** Automatically records verified attendance in CSV files.
- **Graphical User Interface:** Interactive desktop application developed using Python Tkinter.

## ⚙️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | LBPH |
| Face Detection | OpenCV Haar Cascade |
| Face Recognition | OpenCV |
| Location Verification | Geopy |
| GUI | Tkinter |
| Data Processing | NumPy, Pandas |
| Attendance Storage | CSV |
| Development Tools | VS Code, Git |

## 🏗️ System Architecture

The system follows a multi-stage verification workflow:

1. **User Registration:** Capture and store student facial images.
2. **Model Training:** Process registered images and train the LBPH recognition model.
3. **Face Detection:** Capture live camera input and detect the user's face.
4. **Face Recognition:** Compare the detected face with the trained dataset.
5. **Location Verification:** Retrieve geographical coordinates and calculate the distance from the institution.
6. **Authentication:** Verify that the face is recognized and the user is within the permitted 2 km radius.
7. **Attendance Recording:** Save attendance details in CSV format if both verification conditions are satisfied.

## 🔄 Attendance Verification Logic

```text
        Start Application
               |
       Capture Live Face
               |
        Face Detection
               |
       LBPH Recognition
               |
        Face Verified?
          /        \
        No          Yes
        |            |
      Reject    GPS Verification
                     |
              Within 2 KM?
                /      \
              No        Yes
              |          |
            Reject   Mark Attendance
                         |
                    Save CSV Record
                         |
                        End
```

## 💻 Software Requirements

- Python 3.8 or later
- Windows 10 or later / Linux / macOS
- Webcam (720p or higher recommended)
- VS Code or PyCharm

## 📦 Python Dependencies

Install the required libraries:

```bash
pip install opencv-contrib-python
pip install numpy pandas geopy
```

Tkinter is generally included with standard Python installations on Windows.

## ▶️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/GeoSmartAttend.git
```

### 2. Navigate to the project directory

```bash
cd GeoSmartAttend
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python main.py
```

**Note:** Update the entry-point filename according to the actual Python file in your repository.

## 📊 Expected Output

The application provides:

- Face detection and recognition results.
- Location verification status.
- Access granted or rejected messages.
- Student attendance records.
- Attendance data stored in CSV format.

## 🔮 Future Enhancements

- Integration of deep learning models such as FaceNet and ArcFace.
- Facial anti-spoofing and liveness detection.
- Improved GPS spoofing detection.
- Cloud-based attendance storage.
- Web-based administration dashboard.
- Automated attendance reports and analytics.
- Mobile application integration.

## 🎯 Applications

- Educational institutions and colleges.
- Corporate employee attendance management.
- Secure access management.
- Institutional workforce monitoring.


d an appropriate open-source license when publishing the repository.
