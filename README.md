# Insurance-Fraud-Detection-Using-Machine-Learning
Machine Learning–based system to detect fraudulent insurance claims by analyzing patterns in claim data. The project includes data preprocessing, feature engineering, model training, and evaluation using algorithms like Logistic Regression and Random Forest to classify claims as fraudulent or legitimate, helping insurers reduce financial losses.


## Project Workflow

### Epic 1: Problem Understanding
- Specify the business problem
- Define business requirements
- Conduct literature survey
- Identify social and business impact

### Epic 2: Data Collection & Preparation
- Collect the insurance claim dataset
- Clean and preprocess the data

### Epic 3: Exploratory Data Analysis
- Descriptive statistical analysis
- Visual analysis using graphs and charts

### Epic 4: Model Building
- Train models using multiple machine learning algorithms
- Compare the performance of different models

### Epic 5: Performance Testing & Hyperparameter Tuning
- Evaluate models using metrics like accuracy, precision, recall
- Improve model performance using hyperparameter tuning

### Epic 6: Model Deployment
- Save the best performing model
- Integrate the model with a web framework

### Epic 7: Project Demonstration & Documentation
- Record project explanation video
- Document the complete development process

- ### Epic 1: Define Problem / Problem Understanding

**Activity 1.1 : Specify the Business Problem**

Insurance companies process a large number of claims every year. Some of these claims may be fraudulent, which leads to significant financial losses. Detecting fraudulent claims manually is time-consuming and inefficient. The main objective of this project is to build a Machine Learning model that can analyze insurance claim data and predict whether a claim is fraudulent or legitimate.

**Activity 1.2 : Business Requirements**

The system should be able to:
- Analyze insurance claim data
- Detect fraudulent and genuine claims
- Use machine learning algorithms for prediction
- Improve the efficiency of fraud detection
- Reduce manual investigation efforts

**Activity 1.3 : Literature Survey**

Various research studies show that Machine Learning techniques are widely used for fraud detection in financial and insurance sectors. Algorithms such as Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting have been successfully used to identify fraudulent patterns in claim data.

**Activity 1.4 : Social or Business Impact**

This project can help insurance companies reduce financial losses caused by fraud. It can also improve the efficiency of claim processing and provide faster service to genuine customers. Implementing such systems can increase transparency and trust in the insurance industry.

### Epic 2: Data Collection & Preparation

**Activity 2.1 : Collect the Dataset**

For this project, an insurance claims dataset is used which contains various details related to policy holders, claim amount, incident type, and other relevant information. The dataset is collected from publicly available sources and is used to train the machine learning model to detect fraudulent claims.

**Activity 2.2 : Data Preparation**

Before training the model, the dataset needs to be prepared and cleaned. The following steps are performed:

- Handling missing values
- Removing duplicate records
- Encoding categorical variables
- Feature selection
- Splitting the dataset into training and testing sets

Data preparation ensures that the dataset is clean and suitable for building accurate machine learning models.


### Epic 3: Exploratory Data Analysis

**Story 3.1 : Visual Analysis**

Visual analysis is performed to understand patterns and relationships in the dataset using graphical representations. Different plots such as bar charts, histograms, and count plots are used to visualize the distribution of features and identify possible fraud patterns in the insurance claims data.

**Story 3.2 : Multivariate Analysis**

Multivariate analysis is used to analyze the relationship between multiple variables in the dataset. Techniques such as correlation matrices and pair plots help identify how different features interact with each other and how they influence the target variable (fraudulent or legitimate claim).

**Story 3.3 : Encoding the Categorical Features**

Many features in the dataset are categorical, such as policy type, incident type, and customer information. These categorical variables are converted into numerical form using encoding techniques like Label Encoding or One-Hot Encoding so that machine learning algorithms can process them.

**Story 3.4 : Feature Scaling**

Feature scaling is applied to normalize the range of numerical variables. Techniques such as Standardization or Min-Max Scaling are used to ensure that all features contribute equally to the machine learning model and improve model performance.


### Epic 4: Model Building

**Story 4.1 : Decision Tree Model**

A Decision Tree model is used to classify insurance claims based on different features in the dataset. It creates a tree-like structure of decisions to predict whether a claim is fraudulent or legitimate.

**Story 4.2 : Random Forest Model**

Random Forest is an ensemble learning method that builds multiple decision trees and combines their predictions to improve accuracy and reduce overfitting.

**Activity 4.3 : KNN Model**

The K-Nearest Neighbors (KNN) algorithm classifies a claim based on the similarity with its nearest neighbors in the dataset. It predicts the class by considering the majority class among the nearest data points.

**Story 4.4 : Logistic Regression Model**

Logistic Regression is used for binary classification problems. In this project, it predicts the probability of an insurance claim being fraudulent or genuine based on the input features.

**Story 4.5 : Naïve Bayes Model**

Naïve Bayes is a probabilistic classification algorithm based on Bayes' theorem. It assumes independence between features and is commonly used for classification tasks.

**Story 4.6 : SVM Model**

Support Vector Machine (SVM) is used to classify claims by finding the optimal hyperplane that separates fraudulent and legitimate claims in the dataset.

**Story 4.7 : Testing the Model**

After training different machine learning models, they are tested using the testing dataset. The performance of each model is evaluated using metrics such as accuracy, precision, recall, and F1-score to determine the best-performing model.


### Epic 5: Performance Testing & Hyperparameter Tuning

**Story 5.1 : Compare the Models**

After training multiple machine learning models such as Decision Tree, Random Forest, KNN, Logistic Regression, Naïve Bayes, and SVM, their performance is compared using evaluation metrics. Metrics such as accuracy, precision, recall, and F1-score are used to determine which model performs best for insurance fraud detection.

**Activity 5.2 : Comparing Model Accuracy Before & After Hyperparameter Tuning**

Hyperparameter tuning is applied to improve the performance of the selected models. Techniques such as Grid Search or Random Search can be used to find the best parameters for the model. The model accuracy before and after applying hyperparameter tuning is compared to check whether the tuning improves the model performance. (Hyperparameter tuning is optional in this project.)


### Epic 6: Model Deployment

**Story 6.1 : Integrate with Web Framework**

The trained machine learning model is integrated with a web framework such as Flask to create a simple user interface. This allows users to input insurance claim details and receive predictions about whether the claim is fraudulent or legitimate.

**Story 6.2 : Build Python Code**

Python code is written to load the trained model and process the input data provided by the user through the web interface. The code performs necessary preprocessing and generates predictions using the saved machine learning model.

**Story 6.3 : Run the Web Application**

The web application is executed using the Flask framework. Once the server starts, users can access the application through a browser, enter claim details, and obtain fraud detection results in real time.


### Epic 7: Project Demonstration & Documentation

**Story 7.1 : Record Explanation Video for End-to-End Solution**

A demonstration video is created to explain the complete working of the project. The video includes dataset overview, data preprocessing, model training, model evaluation, and the working of the deployed web application for fraud prediction.

**Story 7.2 : Project Documentation**

Complete documentation of the project is prepared, including step-by-step explanation of problem understanding, data collection, exploratory data analysis, model building, model evaluation, and deployment process.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Flask (for web deployment)

- ## Dataset Information

The dataset contains information related to insurance claims such as policy details, customer information, incident type, claim amount, and other relevant features. The dataset is used to train machine learning models to classify claims as fraudulent or legitimate.

## Model Performance

Multiple machine learning models were trained and evaluated for fraud detection. The models include:

- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Logistic Regression
- Naïve Bayes
- Support Vector Machine (SVM)

The performance of these models was compared using evaluation metrics such as accuracy, precision, recall, and F1-score to identify the best-performing model.

## How to Run the Project

1. Clone the repository

git clone https://github.com/your-username/Insurance-Fraud-Detection-Using-Machine-Learning.git

2. Install required libraries

pip install -r requirements.txt

3. Run the application

python app.py
