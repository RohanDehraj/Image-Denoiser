# Image Denoising using Deep Learning (CNN)

A deep learning–based image denoising system that simulates real-world noise by artificially adding noise to clean images and then reconstructs the original clean image using a pre-trained Convolutional Neural Network (CNN). The project is deployed as an interactive web application for real-time inference.

---

## 🚀 Features
- Accepts a **clean input image** from the user
- Artificially adds noise to simulate real-world image degradation
- Uses a CNN to reconstruct the clean image from the noisy input
- Displays **original, noisy, and denoised images** side-by-side
- Real-time inference through an interactive Streamlit interface

---

## 🧠 Tech Stack
- **Programming Language:** Python  
- **Deep Learning:** TensorFlow, Keras  
- **Image Processing:** OpenCV, PIL (Pillow)  
- **Numerical Computing:** NumPy  
- **Web Interface:** Streamlit  

---

## 🏗 Project Workflow
1. User uploads a clean image via the web interface  
2. Synthetic noise is added to the image to simulate degradation  
3. Image is preprocessed (resizing, normalization, format conversion)  
4. Pre-trained CNN reconstructs the clean image  
5. Original, noisy, and denoised images are displayed in real time  

---

## 📂 Project Structure
