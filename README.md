# 🎭 Deepfake Detection Using EDA

This project focuses on exploring and understanding the key visual and temporal inconsistencies in deepfake videos using **Exploratory Data Analysis (EDA)**. By analyzing both real and fake videos, we aim to identify patterns and features that can help in detecting manipulated content effectively.

---

## 📁 Dataset

The dataset contains a mix of **real** and **fake** videos. For analysis purposes, frames were extracted from each video, allowing a more detailed inspection of image and motion-level inconsistencies.

---

## 🔍 Exploratory Data Analysis (EDA)

We applied multiple EDA techniques to uncover visual patterns unique to deepfakes. Below is a summary of methods used and insights gained:

| EDA Technique              | What It Checks                         | Key Findings                            |
|---------------------------|-----------------------------------------|-----------------------------------------|
| Frame Extraction          | Frame quality, dataset consistency      | Dataset structure is consistent         |
| Pixel Intensity Histogram | Brightness & contrast variations        | Fake videos tend to be smoother         |
| Optical Flow Analysis     | Motion consistency                      | Fake videos show inconsistent motion    |
| Facial Landmark Analysis  | Facial feature distortions              | Misaligned facial features in fakes     |
| Canny Edge Detection      | Edge sharpness                          | Fake videos have softer/blurred edges   |
| SSIM (Structural Similarity Index) | Frame-to-frame stability        | Fake videos often have lower SSIM       |

---

## 🛠 Techniques Used

- **OpenCV** for frame extraction and image processing
- **Matplotlib** and **Seaborn** for visualization
- **dlib** and **face-recognition** for facial landmark detection
- **Optical Flow (Farneback method)** for motion analysis
- **Canny Edge Detection** to examine frame sharpness
- **SSIM** from `scikit-image` for image similarity assessment

---

## 📌 Key Takeaways

- Deepfakes often exhibit **smoother contrast**, **motion inconsistency**, and **blurry facial edges**.
- Certain facial features (eyes, mouth) may be **misaligned or distorted**.
- Temporal instability is evident through **low SSIM values** across consecutive frames.

---

## 🚀 Next Steps

- Automate feature extraction for model training
- Build deepfake detector using extracted EDA features

---

## 📚 References

- [SSIM - Structural Similarity Index](https://scikit-image.org/docs/dev/api/skimage.metrics.html#skimage.metrics.structural_similarity)
- [OpenCV Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html)
- [Face Landmark Detection](https://github.com/davisking/dlib)

---

## 👨‍💻 Author

**[Imene Bouretal]**  
Deep Learning & Computer Vision Enthusiast  
Feel free to connect or reach out for collaboration!

---

## 📂 Project Structure


├── data/ │ ├── real/ │ └── fake/ ├── frames/ │ └── extracted/ ├── notebooks/ │ ├── 01_frame_extraction.ipynb │ ├── 02_pixel_histogram.ipynb │ ├── 03_optical_flow.ipynb │ ├── 04_facial_landmarks.ipynb │ ├── 05_canny_edges.ipynb │ └── 06_ssim_analysis.ipynb ├── utils/ │ └── video_processing.py ├── README.md └── requirements.txt




---

## 📦 Requirements

Install all dependencies using:

```bash
pip install -r requirements.txt


⭐️ Support
If you find this project useful, please consider giving it a ⭐ and sharing it!
