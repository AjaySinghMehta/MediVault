🩺 MediVault

Secure Digital Storage & Intelligent Extraction of Medical Prescriptions

📌 Problem Statement

Medical prescriptions and reports are often:

handwritten and hard to read

stored on paper and easily lost

scattered across hospitals and clinics

unavailable during emergencies

Patients are expected to preserve these records for years, but in reality, prescriptions are frequently misplaced or damaged.

MediVault solves this problem by converting physical medical prescriptions into secure, searchable digital records using computer vision and OCR.

🎯 What MediVault Does (MVP)

MediVault allows users to:

📷 Upload images of handwritten or printed prescriptions

🧠 Extract readable text using OCR

🗂 Store prescriptions digitally with metadata

🔍 Retrieve and view past medical records anytime

This project is currently built for personal and family use, with scalability for clinics and hospitals in the future.

🧠 How It Works (High Level)

User uploads a prescription image

Image is preprocessed using OpenCV

OCR converts image → text

Extracted data is stored securely

Records can be searched and viewed later

🛠 Tech Stack

Language: Python

Computer Vision: OpenCV

OCR Engine: Tesseract (baseline)

UI (MVP): Streamlit

Storage: Local file system + JSON metadata

📁 Project Structure
MediVault/
│
├── data/              # Ignored in Git (medical data)
├── models/            # OCR & handwriting models
├── src/               # Core logic
│   ├── ocr/
│   └── storage/
├── app/               # Streamlit application
├── notebooks/         # Experiments
└── README.md

🚀 Current Status

 Project structure initialized

 GitHub repository setup

 Image preprocessing pipeline

 OCR extraction

 Digital storage

 Streamlit UI

🔒 Privacy & Ethics

Medical images and extracted data are never committed to GitHub

All sensitive files are excluded using .gitignore

The project is currently intended for personal use only

🔮 Future Roadmap

Handwritten prescription model fine-tuning

Medicine, dosage & frequency extraction

Patient and doctor role-based access

Cloud storage & authentication

Clinic and hospital integration

👨‍💻 Author

Ajay Singh Mehta
Data & ML Enthusiast
Building practical, real-world AI products