# Image-Handling-and-Pixel-Transformations-Using-OpenCV                              
### NAME: RAGUL K R <br>
### REG NO: 212224240123 <br> 
### Date: 16/10/2026

## EX. No. 1 : Image Handling and Pixel Transformations Using OpenCV

## AIM:
Write a Python program using OpenCV that performs the following tasks:

1) Read and Display an Image.  
2) Adjust the brightness of an image.  
3) Modify the image contrast.  
4) Generate a third image using bitwise operations.

## Software Required:
- Anaconda - Python 3.7
- Jupyter Notebook (for interactive development and execution)

## Algorithm:
### Step 1:
Load an image from your local directory and display it.

### Step 2:
Create a matrix of ones (with data type float64) to adjust brightness.

### Step 3:
Create brighter and darker images by adding and subtracting the matrix from the original image.  
Display the original, brighter, and darker images.

### Step 4:
Modify the image contrast by creating two higher contrast images using scaling factors of 1.1 and 1.2 (without overflow fix).  
Display the original, lower contrast, and higher contrast images.

### Step 5:
Split the image (boy.jpg) into B, G, R components and display the channels

## Program Developed By:
- **Name:** RAGUL K R
- **Register Number:** 212224240123

  ### Ex. No. 01

#### 1. Read the image ('Eagle_in_Flight.jpg') using OpenCV imread() as a grayscale image.
```python
```PYTHON
import cv2
import matplotlib.pyplot as plt
```
## Read the image using OpenCV 
```PYTHON
img = cv2.imread("<img width="2316" height="3088" alt="ragul" src="https://github.com/user-attachments/assets/27998372-65ad-496b-b482-7123b832d110" />
", cv2.IMREAD_COLOR)
```
## Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)#
```PYTHON
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
## Display the image using Matplotlib #
```PYTHON
plt.imshow(img_rgb, cmap='viridis')  # You can change 'viridis' to another cmap or use None for RGB images
plt.title("Original Image")
plt.axis('off')  # Removes axis ticks and labels
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("surya.jpg") 
```
## Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```PYTHON
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape
(708, 708, 3)
```
## Draw a line from top-left to bottom-right
```PYTHON
line_img = cv2.line(img_rgb, (0, 0), (768, 600), (255, 0, 0), 2) # cv2.line(image, start_point, end_point, color, thickness)
plt.imshow(line_img, cmap='viridis')  
plt.title("Image with Line")
plt.axis('off')  
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("<img width="2316" height="3088" alt="ragul" src="https://github.com/user-attachments/assets/559502d7-9573-476b-9d00-e803a6679976" />
") 
```
## Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```PYTHON
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape
(708, 708, 3)
circle_img = cv2.circle(img_rgb,(400,300),150,(255,0,0),10) # cv2.circle(image, center, radius, color, thickness)
plt.imshow(circle_img, cmap='viridis')  
plt.title("Image with Circle")
plt.axis('off')  
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("<img width="2316" height="3088" alt="ragul" src="https://github.com/user-attachments/assets/d2a3dbc7-0f2b-459f-9ab3-e42b6ab2d99c" />
") 
```
## Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```PYTHON
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img.shape
(708, 708, 3)
```
## Draw a rectangle around the Whole image
```PYTHON
rectangle_img = cv2.rectangle(img_rgb, (0, 0), (768, 600), (0, 0, 255), 10)  # cv2.rectangle(image, start_point, end_point, color, thickness)
plt.imshow(rectangle_img, cmap='viridis')  
plt.title("Image with Rectangle")
plt.axis('off')  
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("<img width="2316" height="3088" alt="ragul" src="https://github.com/user-attachments/assets/36bca481-4857-4ac0-a01f-21a0324fe5ac" />
") 
```
## Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```PYTHON
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
## Add text to the image
```PYTHON
text_img = cv2.putText(img_rgb, "Opencv Drawing", (10, 35), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 255, 255), 10)  ## cv2.putText(image, text, position, font, font_scale, color, thickness)
plt.imshow(text_img, cmap='viridis')  
plt.title("Image with Text")
plt.axis('off')  
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("<img width="2316" height="3088" alt="ragul" src="https://github.com/user-attachments/assets/3b36831b-2583-4daf-9077-189c474b1ebd" />
") 
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
```
## Original RGB Image
```PYTHON
plt.imshow(image_rgb)
plt.title("Original RGB Image")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```
## Convert RGB to HSV
```PYTHON
image_hsv = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2HSV)
plt.imshow(image_hsv)
plt.title("HSV Image")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```
## Convert RGB to GRAY
```PYTHON
image_gray = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2GRAY)
```
## Grayscale Image
```PYTHON
plt.imshow(image_gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```
## Convert RGB to YCrCb
```PYTHON
image_ycrcb = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2YCrCb)
```
## YCrCb Image
```PYTHON
plt.imshow(image_ycrcb)
plt.title("YCrCb Image")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```
## Convert HSV back to RGB
```PYTHON
image_hsv_to_rgb = cv2.cvtColor(image_hsv, cv2.COLOR_HSV2RGB)
plt.imshow(image_hsv_to_rgb)
plt.title("HSV to RGB Image")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```
## Modify a block of pixels (300x300) to white, starting from (200, 200)
```PYTHON
image[200:500, 200:500] = [255, 255, 255]  # Rows: 200-499, Columns: 200-499
```
## Convert BGR to RGB for displaying with Matplotlib
```PYTHON
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
```
## Display the modified image
```PYTHON
plt.imshow(image_rgb)
plt.title("Image with 300x300 White Block")
plt.axis("off")
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("<img width="2316" height="3088" alt="ragul" src="https://github.com/user-attachments/assets/19d5755e-3d63-4524-ae12-f9c5547a7e75" />
") 
image.shape
(708, 708, 3)
```
## Resize the image to half its size
```PYTHON
resized_image = cv2.resize(image, (768 // 2, 600 // 2)) 
```
## Convert BGR to RGB for displaying with Matplotlib
```PYTHON
resized_image_rgb = cv2.cvtColor(resized_image, cv2.COLOR_BGR2RGB)
resized_image_rgb.shape
(300, 384, 3)
```
## Display the resized image
```PYTHON
plt.imshow(resized_image_rgb)
plt.title("Resized Image (Half Size)")
plt.axis("off")
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("surya.jpg") 
image.shape
(708, 708, 3)
```
## Crop a 300x300 region starting from (50, 50)
```PYTHON
roi = image[50:350, 50:350]  # Rows: 50-349, Columns: 50-349
```
## Convert BGR to RGB for displaying with Matplotlib
```PYTHON
roi_rgb = cv2.cvtColor(roi, cv2.COLOR_BGR2RGB)
```
## Display the cropped region (ROI)
```PYTHON
plt.imshow(roi_rgb)
plt.title("Cropped Region of Interest (ROI)")
plt.axis("off")
plt.show()
```
## Load the image
```PYTHON
image = cv2.imread("surya.jpg") 
```
## Flip the image horizontally (left-right)
```PYTHON
flipped_horizontally = cv2.flip(image, 1)
```
## Convert BGR to RGB for displaying with Matplotlib
```PYTHON
flipped_horizontally_rgb = cv2.cvtColor(flipped_horizontally, cv2.COLOR_BGR2RGB)
```
## Horizontal flip
```PYTHON
plt.imshow(flipped_horizontally_rgb)
plt.title("Flipped Horizontally")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```
## Flip the image vertically (up-down)
```PYTHON
flipped_vertically = cv2.flip(image, 0)
```
## Convert BGR to RGB for displaying with Matplotlib
```PYTHON
flipped_vertically_rgb = cv2.cvtColor(flipped_vertically, cv2.COLOR_BGR2RGB)
```
## Vertical flip
```PYTHON
plt.imshow(flipped_vertically_rgb)
plt.title("Flipped Vertically")
plt.axis("off")
(np.float64(-0.5), np.float64(707.5), np.float64(707.5), np.float64(-0.5))
```

## Output:
<br>
<img width="367" height="511" alt="image" src="https://github.com/user-attachments/assets/48a2ac3d-1137-4486-8d7c-943743c90e78" />

<br>
<img width="377" height="510" alt="image" src="https://github.com/user-attachments/assets/68fe230a-3780-49ce-825a-46e0c68d5e11" />

<br>
<img width="372" height="510" alt="image" src="https://github.com/user-attachments/assets/23c13a2f-aebd-4073-be5c-1bdf78a63ccb" />

<br>
<img width="371" height="512" alt="image" src="https://github.com/user-attachments/assets/b7eb7c78-8513-47a0-83b8-0c1d844546bd" />

<br>
<img width="368" height="508" alt="image" src="https://github.com/user-attachments/assets/89151766-df8c-4ffe-8656-e1aa9247866b" />

<br>
<img width="367" height="512" alt="image" src="https://github.com/user-attachments/assets/d9becae0-5e0b-482f-b424-c26085adfafe" />

<br>
<img width="370" height="511" alt="image" src="https://github.com/user-attachments/assets/55ff295f-809a-424f-8d6c-4adf8e909241" />

<br>
<img width="370" height="508" alt="image" src="https://github.com/user-attachments/assets/b11dff62-25c7-44db-a636-1c2c19e14e4f" />

<br>
<img width="368" height="505" alt="image" src="https://github.com/user-attachments/assets/7965c6d5-e6ba-46a2-826a-895d14b3cc59" />

<br>
<img width="367" height="503" alt="image" src="https://github.com/user-attachments/assets/a91c19d9-8d26-4e88-acc3-905626992d9b" />

<br>
<img width="373" height="512" alt="image" src="https://github.com/user-attachments/assets/0ba476e9-7453-42b2-8465-2d07b3c0cf5e" />

<br>
<img width="610" height="508" alt="image" src="https://github.com/user-attachments/assets/4c8e02a1-2999-4df3-91aa-4eed7d3dc459" />

<br>
<img width="481" height="512" alt="image" src="https://github.com/user-attachments/assets/28d085dd-8b5f-466e-a959-ee0dd039c088" />

<br>
<img width="366" height="515" alt="image" src="https://github.com/user-attachments/assets/e9bf6b05-069d-4e4e-a1dd-e6817f3ad33d" />

<br>
<img width="372" height="507" alt="image" src="https://github.com/user-attachments/assets/a5f1ff40-83ee-4c02-955d-0f7ef27c3d94" />


<br>

## Result:
Thus, the images were read, displayed, brightness and contrast adjustments were made, and bitwise operations were performed successfully using the Python program.
