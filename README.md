# Face-Recognition-System
Face recognition system using Python, OpenCV and DeepFace

# Face Recognition System Using Python and DeepFace

## Project Overview

This project implements a face verification system using Python, OpenCV, and DeepFace. It compares two face images to determine whether they belong to the same person.

The system uses the ArcFace deep learning model to extract facial features and measure the similarity between two faces.

## Objective

The main objective of this project is to explore computer vision and deep learning techniques for face verification and understand how AI models can identify similarities between human faces.

## Technologies Used

- Python
- OpenCV
- DeepFace
- ArcFace
- Jupyter Notebook

## Key Features

- Compares two facial images.
- Uses the ArcFace model for facial feature extraction.
- Uses OpenCV as the face detection backend.
- Determines whether two images belong to the same person.
- Displays the verification result and face distance.

## How It Works

1. Load the registered face image.
2. Provide another image for comparison.
3. Detect faces in both images.
4. Extract facial features using ArcFace.
5. Compare the facial representations.
6. Generate the verification result.

## Project Structure

```text
Face-Recognition-System/
│
├── registered_faces/
│   └── my_face.jpg
│
├── test_images/
│   └── test_image.jpg
│
├── face_recognition.ipynb
│
├── requirements.txt
│
└── README.md
```

*The folder structure is a suggested organization; adjust it to match your actual project.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Face-Recognition-System.git
```

### 2. Install Required Libraries

```bash
pip install deepface opencv-python
```

### 3. Run the Project

- Open Jupyter Notebook.
- Navigate to the project folder.
- Open `face_recognition.ipynb`.
- Execute the notebook cells sequentially.

## Sample Implementation

```python
from deepface import DeepFace

result = DeepFace.verify(
    img1_path="registered_faces/my_face.jpg",
    img2_path="test_images/test_image.jpg",
    model_name="ArcFace",
    detector_backend="opencv",
    enforce_detection=True
)

print("Recognition result:", result["verified"])
print("Face distance:", result["distance"])
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Computer Vision fundamentals.
- Face detection and verification.
- Deep learning-based facial feature extraction.
- Working with pre-trained AI models.
- Python and OpenCV integration.

## Future Improvements

- Develop a real-time face verification system using a webcam.
- Build a face registration system for multiple users.
- Create a simple graphical user interface.
- Explore additional face recognition models.
- Improve the system's performance and reliability.

## Author

Computer Science Engineering Graduate  
Aspiring AI/ML Engineer
