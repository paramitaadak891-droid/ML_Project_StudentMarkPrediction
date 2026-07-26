📚 Student Performance Prediction

This project is a Machine Learning–based web application built using Streamlit that predicts a student's performance score based on academic and lifestyle factors.

The application uses a trained Logistic Regression model and provides an interactive UI for users to input details and get instant predictions.

🚀 Features

Interactive Streamlit UI

Predicts student performance score

Uses pre-trained ML model

Clean preprocessing with Scaler & Label Encoder

No database dependency (lightweight & deployment-ready)

🧠 Input Features

Hours Studied

Previous Scores

Extracurricular Activities (Yes / No)

Sleep Hours

Sample Question Papers Practiced

🛠 Tech Stack

Python

Streamlit (Frontend & App Framework)

Pandas & NumPy (Data Handling)

Scikit-learn (ML Model & Preprocessing)

Pickle (Model Serialization)

📂 Project Structure
Student-Performance-Prediction/
│
├── app.py                          # Main Streamlit application
├── Student_lr_final_model.pkl      # Trained ML model (with scaler & encoder)
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation

⚙️ Installation & Setup
1️⃣ Clone the repository
git clone https://github.com/Aditya_NSahu/Student-Performance-Prediction.git
cd Student-Performance-Prediction

2️⃣ Install dependencies
pip install -r requirements.txt

▶️ Run the Application
streamlit run app.py


Then open your browser and go to:

http://localhost:8501

📦 requirements.txt
streamlit
pandas
numpy
scikit-learn

📌 Notes

Ensure Student_lr_final_model.pkl is present in the root directory

No database setup is required

Suitable for Streamlit Cloud deployment

🌟 Future Enhancements

Add model performance visualization

Allow CSV upload for batch predictions

Improve UI with charts and insights

Add model comparison support

## 👨‍💻 Author

**Paramita Adak**
B.Tech in Computer Science & Engineering (CSE) | Machine Learning & AI Enthusiast

---

## ⭐ Acknowledgement

Thanks to the open-source datasets, libraries, and the Python community that made this project possible.

---

## 🚀 Connect With Me

📧 **Email:** *(paramitaadak891@gmail.com)*
🔗 **LinkedIn:** *https://www.linkedin.com/in/Paramita Adak*
🐙 **GitHub:** https://github.com/paramitaadak891-droid

---

Thank you for checking out this project!

If this project helped you, please consider giving the repository a ⭐ **Star** and sharing it with others who are learning Machine Learning and Python.

**Disclaimer:** This project is intended for educational and learning purposes only.
