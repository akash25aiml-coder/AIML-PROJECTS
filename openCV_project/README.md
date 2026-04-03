# Face Detection System using OpenCV

##  Objective

The objective of this project is to build a face detection system using computer vision techniques. The system detects human faces in both images and real-time webcam input.

##  Tools & Technologies

* Python
* OpenCV
* NumPy
* Matplotlib

##  Approach

1. Used OpenCV’s Haar Cascade Classifier for face detection
2. Loaded and processed images by converting them to grayscale
3. Applied face detection using detectMultiScale method
4. Drew bounding boxes around detected faces
5. Implemented real-time face detection using webcam
6. Displayed results both in a window and inside Jupyter Notebook

##  Key Features

* Detects faces in static images
* Performs real-time face detection using webcam
* Displays number of faces detected
* Saves output images with detected faces
* Works with multiple faces in a single image

##  Key Observations

* Face detection accuracy depends on lighting and image quality
* Parameter tuning (scaleFactor, minNeighbors) improves detection performance
* System performs best with clear, front-facing images

##  Conclusion

The project successfully demonstrates face detection using OpenCV. It shows how computer vision techniques can be applied to real-world applications like surveillance, security, and user authentication systems.

##  Output

* Detected faces in images saved as output files
* Real-time webcam face detection
* Visual representation of detected faces

##  Future Improvements

* Implement face recognition instead of just detection
* Use deep learning models for higher accuracy
* Integrate with real-time applications like attendance systems
