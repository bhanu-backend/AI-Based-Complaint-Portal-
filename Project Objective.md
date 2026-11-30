# AI-Based Complaint Management Portal

## Project Objective

The objective of this project is to develop an AI-powered Complaint Management Portal using **Python**, **Django**, **MySQL**, and **Machine Learning** that allows citizens to register, submit complaints, upload supporting images/documents, and track complaint resolution through a unique ticket number.

The system will use mobile OTP and email verification to ensure secure user registration and custom authentication. Citizens can select a complaint category and describe their problems. A Machine Learning model will analyze the selected category and complaint description to predict the relevant departments. A single complaint may be assigned to multiple departments (up to three) automatically, reducing manual classification and improving complaint routing.

Administrators will be able to monitor complaints, manage departments, assign deadlines, track progress, and handle complaints requiring manual review. Department representatives will be able to manage their assigned complaints and update their work status.

The portal will also provide complaint history, evidence management, ticket tracking, and citizen feedback facilities to improve transparency, accountability, and service quality.

---

## Major Functional Requirements

### 1. User Registration and Authentication
* Custom user registration and login.
* Mobile number verification through OTP.
* Email verification through a verification link.
* Django session-based authentication and logout.
* User profile management.

### 2. Complaint Management
* Submit complaints by selecting a category and entering a description.
* Upload multiple images and supporting documents.
* Generate a unique complaint ticket number.
* View complaint history and track status.
* Cancel complaints according to defined rules.

### 3. Machine Learning Integration
* Analyze complaint descriptions along with selected categories.
* Predict one or more relevant departments (maximum three).
* Automatically assign complaints when predictions meet validated confidence thresholds.
* Send uncertain or mismatched cases for manual review.

### 4. Department Management
* Manage multiple departments.
* Assign multiple departments to a single complaint.
* Set department-wise deadlines.
* Update individual department work progress.
* Monitor pending, in-progress, and completed assignments.

### 5. Admin Management
* View and manage all complaints.
* Manage users, categories, and departments.
* Monitor department performance and overdue assignments.
* Handle manual-review cases.
* Manage complaint resolution and cancellation.

### 6. Feedback and Review
* Allow eligible citizens to submit one portal review.
* Collect ratings and feedback after complaint resolution.

---

## Technologies to Be Used

| Component | Technology / Tool |
| :--- | :--- |
| **Frontend** | HTML, CSS, Bootstrap |
| **Backend** | Python, Django |
| **Database** | MySQL |
| **Machine Learning** | Pandas, Scikit-learn (Multi-label Classification, Logistic Regression) |
| **Model Storage** | Joblib |
| **SMS Verification** | 2Factor API |
| **Email Verification** | Gmail SMTP |
| **Authentication** | Django Custom User Model, Sessions, and Cookies |

---

## Expected Outcome

A centralized, secure, and intelligent complaint management system that automates complaint classification and department assignment, reduces administrative workload, improves complaint tracking, and provides transparent communication between citizens, departments, and administrators.
