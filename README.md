Diabetes Prediction System – End-to-End MLOps Project
(FastAPI | Docker | Kubernetes)

Author: Vipin

--------------------------------------------

PROJECT OVERVIEW
This project demonstrates an end-to-end MLOps workflow where a machine learning model
is trained, containerized, exposed via an API, and deployed on Kubernetes.

The project focuses on real-world ML deployment practices such as scalability,
containerization, and orchestration rather than just model training.

--------------------------------------------

PROBLEM STATEMENT
The goal of this project is to predict whether a person is diabetic based on
medical parameters such as:
- Pregnancies
- Glucose
- Blood Pressure
- BMI
- Age

This simulates how healthcare ML models are deployed in production environments.

--------------------------------------------

MACHINE LEARNING MODEL
- Algorithm: Random Forest Classifier
- Dataset: Pima Indians Diabetes Dataset
- Model trained locally and saved for inference
- Used for real-time predictions through an API

--------------------------------------------

PROJECT ARCHITECTURE
1. Model Training using Python
2. REST API creation using FastAPI
3. Containerization using Docker
4. Deployment on Kubernetes
5. Scalable ML inference service

--------------------------------------------

TECH STACK
- Python
- FastAPI
- Scikit-learn
- Docker
- Kubernetes
- Uvicorn

--------------------------------------------

HOW TO RUN THE PROJECT

1. Clone the Repository
git clone https://github.com/iam-veeramalla/first-mlops-project.git
cd first-mlops-project

2. Create Virtual Environment
python3 -m venv .mlops
source .mlops/bin/activate
pip install -r requirements.txt

3. Train the Model
python train.py

4. Run the API Locally
uvicorn main:app --reload

--------------------------------------------

SAMPLE INPUT (POST /predict)

{
  "Pregnancies": 2,
  "Glucose": 130,
  "BloodPressure": 70,
  "BMI": 28.5,
  "Age": 45
}

--------------------------------------------

DOCKERIZATION

Build Docker Image:
docker build -t diabetes-prediction-model .

Run Docker Container:
docker run -p 8000:8000 diabetes-prediction-model

--------------------------------------------

KUBERNETES DEPLOYMENT
kubectl apply -f diabetes-prediction-model-deployment.yaml

This deploys the ML API on Kubernetes, enabling scalability and fault tolerance.

--------------------------------------------

KEY LEARNINGS
- End-to-end MLOps workflow
- Deploying ML models as REST APIs
- Containerization using Docker
- Kubernetes-based ML deployment
- Production-oriented ML system design

