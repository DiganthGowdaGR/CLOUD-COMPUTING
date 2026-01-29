# Dockerized Spam Detection ML Application

## Overview
This project demonstrates how to containerize a Python-based Machine Learning web application using **Docker**.  
The application predicts whether a given message is **Spam or Not Spam** using a trained ML model and runs inside a Docker container.

This repository is created as part of a **Docker Lab experiment** to understand Docker basics such as images, containers, Dockerfile, and Docker Hub.

---

## Student Details
- **SRN:** PES2UG24CS823  
- **Docker Hub Username:** sharathgrgr  

---

## Technologies Used
- Python 3.10
- Flask
- Scikit-learn
- Docker
- Docker Hub

---

##  Project Structure
ml-docker-PES2UG24CS823/
├── app.py
├── Dockerfile
├── requirements.txt
├── spam_classifier_model.pkl
├── tfidf_vectorizer.pkl
└── templates/
└── index.html


---

## Dockerfile
The Dockerfile is used to create a Docker image for the ML web application using a lightweight Python base image.

---

## Steps to Run the Project

### 1. Pull the image from Docker Hub
```bash
docker pull sharathgrgr/spam-web-app-pes2ug24cs823:v1
