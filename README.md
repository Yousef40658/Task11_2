# Task-11\_2

## Classical Detection ⚡🔍

The Autobots are running out of time. A Decepticon strike is imminent, and training a neural network would take days they don’t have. With only four hours to prepare, they turn to **classical detection methods** as they are **fast, reliable, and effective** without massive datasets.

---

## 📌 Overview

This project implements a **classical computer vision pipeline** to detect and classify geometric shapes from a dataset of 17 images.
Instead of deep learning, we rely on **feature detection, clustering, and contour analysis** to identify objects.

System performance is evaluated using **accuracy**:

$$
\text{Accuracy} = \frac{TP}{TP + FP + FN}
$$

Where:

* **TP** = True Positives (correctly detected shapes)
* **FP** = False Positives (non-shapes detected as shapes)
* **FN** = False Negatives (missed shapes)

---

## 🛠️ Key Concepts

* **Feature Detection (ORB)** → Extracts distinctive keypoints.
* **Euclidean Distance** → Measures similarity between feature descriptors.
* **Lowe’s Ratio Test** → Filters good matches by comparing nearest & second-nearest distances.
* **DBSCAN Clustering** → Groups matched keypoints, extracts largest cluster.
* **Contour Approximation** → Classifies shapes based on polygon side count.

---

## 🚀 Pipeline

### 🔹 Stage 1: Object Matching & Cropping

1. Load object image and compute ORB features.
2. Match with dataset images using **BFMatcher + Lowe’s Ratio Test**.
3. Cluster matches with **DBSCAN**.
4. Extract largest cluster → crop region of interest.
5. Save cropped objects in `cropped/`.

### 🔹 Stage 2: Shape Detection

1. Load cropped objects.
2. Preprocess → resize, grayscale, blur, threshold.
3. Find contours → filter out noise.
4. Approximate polygons & classify:

   * 3 sides → **Triangle**
   * 4 sides → **Quadrilateral**
   * 5 sides → **Pentagon**
   * 6 sides → **Hexagon**
   * 12 sides → **Cross**
   * Otherwise → **Circle**
5. Save detected results in `detected/`.

---

## 🎮 Running the Code

### ▶️ Step 1: Object Matching & Cropping

```bash
python object_matching.py
```

### ▶️ Step 2: Shape Detection

```bash
python detection.py
```

---

## 📊 Results

* **Output 1:** Cropped objects extracted from dataset.
* **Output 2:** Detected shapes with labels.
* Accuracy achieved using **Euclidean distance + Lowe’s ratio test + contour analysis**.


