# LICENSE-PLATE-DETECTION-USING-OPENCV-AND-HAAR-CASCADE-CLASSIFIER

## Name: Subhash V
## Reg No: 212224240163

# AIM:
To develop a license plate detection system using Python and OpenCV by processing a car image, detecting the number plate using edge detection and contour analysis, and highlighting the detected plate.

# OBJECTIVES 
1. To load and process the car image using OpenCV.

2. To convert the input image into a grayscale image.

3. To apply Gaussian Blur to reduce image noise.

4. To detect edges using the Canny edge detection technique.

5. To identify the number plate using contour detection and aspect ratio.

6. To highlight the detected number plate using a green rectangle.

7. To apply Gaussian Blur to hide the number plate information.

# PROCEDURE

1. Import the required libraries such as OpenCV and Matplotlib.

2. Load the input car image using cv2.imread().

3. Convert the original image into grayscale using cv2.cvtColor().

4. Apply Gaussian Blur to remove unwanted noise.

5. Use Canny edge detection to identify the edges in the image.

6. Select the lower-middle region of the image as the Region of Interest (ROI).

7. Find contours using cv2.findContours() and filter them based on aspect ratio and area.

8. Select the best matching contour and draw a green rectangle around the detected number plate.

9. Apply Gaussian Blur to the detected number plate region to hide its details.

10. Display the original image, detected number plate image, and blurred number plate image using Matplotlib.

# PROGRAM
```PYTHON

import cv2
import matplotlib.pyplot as plt

# Step 1: Load original image
img = cv2.imread(r"E:\College\THIRD YEAR\5TH SEM\DIPT\car1.png")

if img is None:
    raise FileNotFoundError("Image not found.")

# Step 2: Convert image to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Step 3: Load Haar Cascade Classifier
plate_cascade = cv2.CascadeClassifier(
    r"C:\Users\LENOVO\Downloads\haarcascade_licence_plate_rus_16stages.xml"
)

if plate_cascade.empty():
    raise FileNotFoundError("Haar Cascade XML file not found.")

# Step 4: Detect number plates
plates = plate_cascade.detectMultiScale(
    gray,
    scaleFactor=1.1,
    minNeighbors=5,
    minSize=(30, 15)
)

# Step 5: Create output images
marked = img.copy()
output = img.copy()

# Step 6: Mark and blur detected number plates
if len(plates) > 0:

    print("Number plate detected successfully!")

    for (x, y, w, h) in plates:

        # Draw rectangle on detection image
        cv2.rectangle(
            marked,
            (x, y),
            (x + w, y + h),
            (0, 255, 0),
            3
        )

        # Extract detected number plate
        plate = output[y:y+h, x:x+w]

        # Apply Median Blur
        blurred_plate = cv2.medianBlur(plate, 15)

        # Replace original plate with blurred plate
        output[y:y+h, x:x+w] = blurred_plate

        # Draw rectangle on blurred image
        cv2.rectangle(
            output,
            (x, y),
            (x + w, y + h),
            (0, 255, 0),
            3
        )

else:
    print("Number plate not detected.")

# Step 7: Convert BGR to RGB
original_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
marked_rgb = cv2.cvtColor(marked, cv2.COLOR_BGR2RGB)
output_rgb = cv2.cvtColor(output, cv2.COLOR_BGR2RGB)

# Step 8: Display three images
plt.figure(figsize=(18, 6))

# Original image
plt.subplot(1, 3, 1)
plt.imshow(original_rgb)
plt.title("Original Image")
plt.axis("off")

# Haar Cascade detection
plt.subplot(1, 3, 2)
plt.imshow(marked_rgb)
plt.title("Haar Cascade Detection")
plt.axis("off")

# Detection and blurring
plt.subplot(1, 3, 3)
plt.imshow(output_rgb)
plt.title("Number Plate Detection and Blurring")
plt.axis("off")

plt.tight_layout()
plt.show()


```

# OUTPUT

<img width="1790" height="492" alt="download" src="https://github.com/user-attachments/assets/9404b80d-ed5a-4dba-873c-ae2fcec26990" />


# RESULT

Thus, the license plate detection system was successfully implemented using Python and OpenCV. The number plate was detected and highlighted with a green rectangle, and the plate region was blurred to protect its information.

