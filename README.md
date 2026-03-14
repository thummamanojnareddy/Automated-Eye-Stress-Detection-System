# 👁️ Eye Stress Detection System

An AI-powered **Eye Stress Detection System** that monitors eye strain using computer vision and deep learning.  
The system captures images through a webcam, analyzes eye conditions, and classifies them as **Normal** or **Strained** using a trained neural network model.

This project helps users monitor eye fatigue caused by prolonged screen usage and encourages healthy digital habits.

---

# 📌 Project Overview

With the increasing use of computers and mobile devices, many users experience **digital eye strain** due to continuous screen exposure. This project aims to detect early signs of eye fatigue using **computer vision techniques and machine learning models**.

The system analyzes eye features such as:

- Eye openness
- Blink patterns
- Eye movement
- Facial landmarks

Based on these features, the model predicts whether the eyes are **normal or strained**.

---

# ⚙️ Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- Computer Vision
- Deep Learning

---

# 📁 Project Structure

```
Eye-Stress-Detector
│
├── __pycache__/                 # Compiled Python files
│
├── eye-stress-mern-full1/      # Frontend or MERN integration (optional)
│
├── model/                       # Model architecture files
│
├── uploads/                     # Uploaded images for prediction
│
├── utils/                       # Helper functions and utilities
│
├── eye_stress_model.pth         # Trained deep learning model
│
├── main.py                      # Main application script
│
└── README.md                    # Project documentation
```

---

# 🧠 How the System Works

1️⃣ Capture image or video from webcam  

2️⃣ Detect face and eyes using **OpenCV**

3️⃣ Extract eye-related features

4️⃣ Load the **trained deep learning model**

5️⃣ Classify eye condition as:

- Normal Eyes
- Strained Eyes

6️⃣ Display prediction results to the user

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/eye-stress-detector.git
```

Navigate to the project folder

```bash
cd eye-stress-detector
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

Run the main application

```bash
python main.py
```

The system will start analyzing eye conditions using the webcam.

---

# 📊 Model

The project uses a **trained PyTorch deep learning model**:

```
eye_stress_model.pth
```

The model is trained to classify eye conditions into:

- Normal
- Strained

---

# 🔮 Future Improvements

- Real-time fatigue alert system
- Integration with productivity apps
- Mobile application support
- Improved deep learning models for higher accuracy
- Dashboard for monitoring eye health

---

# 👩‍💻 Author

**Thumma Manojna Reddy**

AI / ML Enthusiast  
B.Tech CSE (AI & ML)

🔗 GitHub  
https://github.com/thummamanojnareddy  

🔗 LinkedIn  
https://www.linkedin.com/in/manojna-reddy-thumma-536b9730b/

---

⭐ If you found this project helpful, consider **starring the repository**!
