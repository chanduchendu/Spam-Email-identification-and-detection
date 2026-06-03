Spam Email Identification and Detection Using Machine Learning
Python Streamlit-Backend Interface
With the rapid growth of internet usage, email has become one of the most widely used communication tools. However, this popularity has also made email a major target for cyber threats such as spam emails and phishing attacks. These malicious activities aim to deceive users, steal sensitive information, spread malware, or cause financial loss. To address these issues, intelligent detection systems are developed using machine learning and data analysis techniques.

System Overview

The proposed system is an intelligent web-based application designed to detect spam emails and phishing URLs using machine learning techniques. The system provides a dual detection architecture, allowing users to analyze either email content or website URLs through a single unified platform.

The application is developed using Python, Machine Learning algorithms, and Streamlit for the user interface. Pre-trained models are used to classify inputs accurately and efficiently.
Project Working

The proposed project works as a dual detection system that identifies spam emails and phishing URLs using machine learning models. The system follows a step-by-step process starting from user authentication to result analysis.

Step 1: User Login

The user first accesses the system through a login page. Valid credentials are required to enter the application. This ensures authorized access and prevents misuse of the system.

Step 2: Feature Selection

After successful login, the user is presented with two options:

Spam Email Detection

Phishing Website Detection

The user selects the required detection type based on their need.

Step 3: Input Submission
a. Spam Email Detection

The user enters the email message content into the text input field. The system accepts raw text without requiring manual formatting.

b. Phishing URL Detection

The user enters a website URL.

The URL may be copied from emails, messages, or browsers.

Step 4: Data Preprocessing & Feature Extraction
Spam Email

The email text undergoes preprocessing such as:

Tokenization

Removal of unnecessary words

Features are extracted using CountVectorizer, converting text into numerical form.

Phishing URL

The URL is analyzed to extract features such as:

Length of the URL

Presence or absence of HTTPS

Number of dots in the domain name

Step 5: Machine Learning Prediction

The extracted features are passed to the pre-trained machine learning models:

Multinomial Naïve Bayes for spam detection

Random Forest Classifier for phishing URL detection

The models analyze the input and generate predictions.

Step 6: Result Generation

Based on the model output:

Emails are classified as Spam or Ham

URLs are classified as Phishing or Legitimate

The result is displayed clearly on the user interface.

Step 7: Analytics & Performance Display

The system shows prediction details such as:

Classification result

Accuracy metrics

Confusion matrix 

This helps users understand the effectiveness of the detection.

Step 8: User Navigation

Users can:

Go back and test another email or URL

Switch between spam and phishing detection

Project Execution:
Steps involed to run the project:

In Command prompt type:
cd C:\Users\Chandana\Desktop\Email_Spam_and_Phishing_Detection(Copy the path of your file location)
pip install streamlit pandas numpy scikit-learn matplotlib seaborn
python train_spam_model.py(Training of spam Models)
python train_phishing_model.py(Training of Phishing URL Models)
Python -m streamlit run app.py


  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://10.236.115.232:8501

1. Hardware Requirements
Minimum
Processor: Dual Core
RAM: 4 GB
Storage: 2 GB free space
OS: Windows / Linux / macOS
Recommended
Processor: i5 or higher
RAM: 8 GB
Storage: 4 GB free
GPU (optional for deep learning)
2. Software Requirements
Software / Tools
Python 3.x
Jupyter Notebook / VS Code
Streamlit (for UI)
HTML/CSS (if using web page front-end)
scikit-learn
pandas, numpy
NLTK or spaCy
joblib / pickle (for model saving)

Spam_Phishing_Detection_Project/
│
├── app.py
│   └── Main Streamlit application
│      - Handles login, page routing, and UI flow
│      - Connects all modules together
│
├── login.py
│   └── User authentication module
│      - Login interface
│      - Credential validation
│
├── pages/
│   ├── spam_input.py
│   │   └── Spam email input and prediction logic
│   │      - Accepts email text
│   │      - Loads spam model
│   │      - Displays spam/ham result
│   │
│   ├── phishing_input.py
│   │   └── Phishing URL input and prediction logic
│   │      - Accepts URL input
│   │      - Extracts URL features
│   │      - Displays phishing/legitimate result
│   │
│   └── analytics.py
│       └── Result analysis and visualization
│          - Shows prediction outcomes
│          - Displays accuracy and confusion matrix
│
├── models/
│   ├── spam_model.pkl
│   │   └── Trained Multinomial Naïve Bayes model
│   │
│   └── phishing_model.pkl
│       └── Trained Random Forest model
│
├── data/
│   ├── spam_dataset.csv
│   │   └── Dataset for training spam detection model
│   │
│   └── phishing_dataset.csv
│       └── Dataset for training phishing URL detection model
│
├── train_spam_model.py
│   └── Script to train spam email detection model
│      - Data preprocessing
│      - Model training and evaluation
│      - Model serialization
│ 
├── train_phishing_model.py
│   └── Script to train phishing URL detection model
│      - Feature extraction
│      - Random Forest training
│      - Model saving
│
├── reports/
│   ├── report_generator.py
│   │   └── Generates prediction and performance reports
│
├── requirements.txt
│   └── List of required Python libraries
│
└── README.md
    └── Project description and execution steps
