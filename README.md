# image_frequency_analysis
Image Frequency Analysis with Fourier Transform

Project Overview
This project demonstrates how images can be decomposed into frequency components using the Fourier Transform. It applies low-pass filtering for smoothing, high-pass filtering for edge detection, and shows the effects of aliasing with improper down-sampling and Gaussian pre-filtering.

Objectives
Visualize the frequency spectrum of images using FFT.
Apply filters to enhance or smooth images.
Demonstrate aliasing and how to reduce it with Gaussian pre-filtering.

Tools & Libraries
Python 3.9+
NumPy – numerical operations
Matplotlib – visualization
OpenCV – image processing
SciPy – signal and image filtering

How to Run


Create a virtual environment:
python -m venv venv
venv\Scripts\activate

Install dependencies:
pip install -r requirements.txt

Run the demo scripts:
python fft_demo.py
python aliasing_demo.py

Results
Low-pass filter → Smooths images by removing high-frequency noise.
High-pass filter → Enhances edges and sharp transitions.
Aliasing demo → Shows distortions during down-sampling and how Gaussian filtering prevents them.
