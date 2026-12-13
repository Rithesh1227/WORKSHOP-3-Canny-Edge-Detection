# WORKSHOP-3-Canny-Edge-Detection
## Name : Rithesh S
## Reg.no : 212225220084

### Aim
To detect edges in an image using the Canny Edge Detection technique with OpenCV and display both the original image and the detected edges.

### Requirement
Python
Jupyter Notebook
OpenCV (cv2)
Matplotlib
Input image (me.jpeg)

### Algorithm
Open Jupyter Notebook.
Import the required libraries, OpenCV and Matplotlib.
Read the input image (me.jpeg) in grayscale format.
Apply Gaussian Blur to the image to reduce noise.
Apply the Canny Edge Detection algorithm using threshold values of 50 and 150.
Display the original grayscale image.
Display the detected edges.

### Program
```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('Rithesh.jpeg', cv2.IMREAD_GRAYSCALE)

blurred = cv2.GaussianBlur(img, (5, 5), 0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10, 5))
plt.subplot(121), plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')

plt.subplot(122), plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')

plt.show()
```

### Output

<img width="659" height="426" alt="download" src="https://github.com/user-attachments/assets/36c02e5e-0c6a-485b-a409-c534d8a44a70" />

### Result
THUS, the edges in the input image were successfully detected using the Canny Edge Detection technique with OpenCV.
