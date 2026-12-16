# JOB RECRUITMENT SCAM DETECTION IN TEXT-BASED MESSAGES USING HYBRID FEATURE EXTRACTION AND LOGISTIC REGRESSION 

Table of Contents
1. About the Project
2. Problem Statement
3. Project Objectives
4. Key Features
5. Project Scope and Limitations
6. Technologies Used
7. System Architecture
8. Machine Learning Methodology
9. Dataset
10. Model Evaluation

## About the Project
The main purpose of JobShield is to help job seekers and fresh graduates identify potentially fraudulent recruitment messages. Nowadays, job scams are becoming increasingly common, with scammers using attractive salary offers and urgent recruitment messages to lure job seekers. As a result, it can be difficult for individuals to distinguish between legitimate and fraudulent job opportunities.

To address this problem, JobShield is developed as a mobile application that allows users to enter or paste recruitment messages for analysis. The application generates a report containing a risk level, risk score and explanations of potential warning signs to help users better understand the risks associated with a recruitment message. Overall, JobShield aims to provide an additional layer of awareness and assistance for job seekers when evaluating online recruitment messages.


## Problem Statement

- **Increasing Online Recruitment Scams:** The growing use of online recruitment platforms and messaging applications has exposed job seekers to fraudulent job offers.

- **Difficulty Identifying Fake Job Offers:** Scammers use attractive salary packages, urgent recruitment messages and misleading job information to deceive job seekers.

- **Potential Consequences:** Victims may experience financial losses, emotional distress and exposure of personal information.

- **Limitations of Existing Solutions:** Current initiatives mainly focus on scam reporting, awareness and verification, with limited support for analysing recruitment messages before users engage with suspicious offers.

- **Need for Early Detection:** There is a need for a system that can analyse recruitment messages, identify suspicious indicators and provide risk assessments and safety recommendations.

## Project Objectives

1. To establish textual features set for job scam classification by applying Term Frequency-Inverse Document Frequency (TF-IDF) and rule-based feature extraction techniques. 
2. To train a Logistic Regression model to determine the probability of job scam messages.  
3. To evaluate the performance of scam detection model using hybrid feature extraction and Logistic Regression through precision, recall, accuracy and F1-score. 
4. To develop a mobile-based application that integrates the trained Logistic Regression model to provide users with the job scam detection.

## Key Features

- **Recruitment Message Analysis:** Allows users to enter or paste recruitment messages for analysis.

- **Scam Risk Assessment:** Generates a risk score and classifies messages into Low, Moderate or High risk levels.

- **Scam Indicator Detection:** Identifies suspicious words, phrases and patterns with explanations to help users understand potential warning signs.

- **Job Information Extraction:** Extracts relevant information such as company name, location and salary.

- **Safety Recommendations:** Provides guidance and recommendations to help users stay alert when evaluating suspicious recruitment messages.

## Project Scope

### Included Scope
- Focuses on detecting potentially fraudulent job recruitment messages written in English.
- Allows users to manually enter or paste recruitment messages for analysis.
- Provides report with risk scores, risk levels, suspicious indicators and safety recommendations.
- Integrates the detection model into a mobile application using Flutter and Flask.
- Manages user authentication and password to protect users' account credentials.

### Limitations
- Does not automatically monitor messaging platforms such as WhatsApp and Telegram.
- Does not support image, audio or voice message analysis.
- Does not perform actual website or URL reputation verification.
- Detection results are advisory and do not guarantee whether a recruitment message is legitimate or fraudulent.

## Technology Used
Software - Jupyter Notebook, VS Code

Programming Language - Python, Dart

Framework - Flutter, Flask

Cloud Services & APIs - Firebase Authentication, Cloud Firestore, Google Gemini API

Machine Learning Libraries - Scikit-learn, Imbalanced-learn (SMOTE)

Libraries & Services - DDGS, Feedparser, GitHub Actions

## System Architecture
The following diagram illustrates the system architecture used in JobShield.
![JobShield Methodology](images/SystemArchitecture_XY.drawio.png)

## Methodology
The following diagram illustrates the Incremental Model Methodology used in JobShield.
![JobShield Methodology](images/Methodology_XY.drawio.png)

