# 🛡️ School Safety & Object Detection System (YOLOv11 + Hard Negative Mining)

![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Model](https://img.shields.io/badge/YOLO-v11_Small-orange)
![Status](https://img.shields.io/badge/Status-Maintained-green)

A specialized computer vision system designed to enhance school safety by accurately detecting threats while ignoring common school objects (smartphones, calculators, stationery).

> **Key Feature:** This project solves the "False Positive" problem common in schools, where harmless handheld objects are often mistaken for weapons by standard AI models. We utilize **Hard Negative Mining** (SOHAS Dataset) to teach the model explicitly what *not* to detect.

---

## 🎯 Project Objective
To create a resource-efficient, real-time detection model that:
1.  **Detects Threats:** Instantly identifies weapons (knives, pistols) in a school environment.
2.  **Ignores Distractions:** actively filters out "confusing" objects like mobile phones held in landscape mode, wallets, and school supplies.
3.  **Runs on Edge:** Optimized for lower-end hardware often found in security setups (using YOLOv11 Small).

---

## 📉 The "Hard Negative" Strategy

Standard models often fail when a student holds a phone to take a selfie because the pose looks like holding a gun. We fixed this by introducing a "Negative Sampling" pipeline:

| Dataset Source | Purpose | Details |
| :--- | :--- | :--- |
| **Weapon Dataset** | **Positive Samples** | ~23,000 images of real threats (Pistols, Knives) to learn object features. |
| **SOHAS Dataset** | **Negative Samples** | ~5,000 images of people holding phones, wallets, and empty hands. |

**The Logic:**
* **Step 1:** We mapped all real threats to Class `0`.
* **Step 2:** We mapped all SOHAS non-threat objects to `background` (null).
* **Step 3:** During training, if the model tried to box a phone, it was penalized heavily, forcing it to learn the difference between a "phone grip" and a "pistol grip."

---

## 📂 Repository Structure

```text
School-Safety-Detection/
│
├── 📂 Notebooks/
│   ├── 01_Training_Robust_Model.ipynb   # Complete training pipeline & data merging
│   └── 02_Inference_and_Testing.ipynb   # Video inference on new footage
│
├── 📂 demos/                            # Output video examples
│   ├── inference_test1_video.mp4         # 
│   └── inference_test2_video.mp4          # 
│
├── requirements.txt                     # List of dependencies (Ultralytics, etc.)
└── README.md                            # Project documentation