Welcome to the **Sentiment Analysis for Financial News** documentation! This project leverages advanced machine learning techniques for sentiment analysis on financial news tweets, helping investors and analysts make informed decisions.

---

## Navigation

Use the links below to navigate through the documentation:

- [Components](Components): Overview of the project structure with links to specific sections.
- [Setup & Run Instructions](Setup-&-Run-Instructions): Step-by-step instructions to set up, run, and shut down the project.
- [Usage](Usage): Guidance on using the Streamlit UI and FastAPI REST API for sentiment analysis.
- [Data Processing & Pipelines](Data-Processing-&-Pipelines): Details on data preprocessing, ZenML pipelines, and data loaders.
- [Model Training & Experiment Tracking](Model-Training-&-Experiment-Tracking): Information on training workflows, model architecture, and experiment tracking with MLflow.
- [Web App & Docker Deployment](Web-App-&-Docker-Deployment): Instructions for deploying the web application using Docker.
- [Contributing Rules](Contributing-Rules): Guidelines for contributing to the project.

---

**Sentiment Analysis for Financial News** is a machine learning-based solution designed to classify the sentiment of financial news tweets as positive, negative, or neutral. This project assists investors and analysts in making data-driven decisions by providing insights into the market’s emotional tone. Using PyTorch and BERT for natural language processing, it leverages the latest advancements in NLP to capture nuanced sentiment patterns in financial data.

## Overview

### Key Features

- **Sentiment Classification**: Accurately classifies tweets into positive, negative, or neutral sentiment categories, providing valuable insights for finance professionals.
- **Advanced NLP with BERT**: Integrates BERT for tokenization and embedding, enabling detailed analysis of financial language within tweets.
- **Experiment Tracking with MLflow**: Automatically logs experiment parameters, metrics, model architectures, and weights. MLflow’s Model Registry manages model versioning, enabling easy access to the best-performing model for inference.
- **Automated Data Pipelines with ZenML**: ZenML orchestrates data preprocessing workflows, from loading raw data to generating data loaders, allowing for reproducible, efficient data handling.
- **Deployment-Ready Web Application**: A REST API built with FastAPI provides sentiment predictions for inputted tweets, while a Streamlit UI offers a user-friendly interface for non-technical users.
- **Dockerized for Scalability**: Docker Compose orchestrates the backend and UI in separate containers, supporting seamless deployment and lightweight networking for scalable, responsive applications.

### Project Components

- **Machine Learning Pipeline**: A ZenML-driven pipeline for data preparation, tokenization, and model training, featuring configurable batch sizes, tokenizers, and split ratios.
- **Training & Experimentation**: Jupyter notebooks for experimentation with different model architectures, training configurations, and evaluation metrics. MLflow tracks and logs every experiment to allow comparison and model selection.
- **Web App Deployment**: The FastAPI backend handles inference requests, returning predictions and inference time, while the Streamlit UI provides an accessible, interactive experience for users. 

For a detailed breakdown, please visit the [Components](Components) page.

### Deployment Options

Run the web app in one of two ways:
1. **Dockerized Deployment**: Use Docker Compose to build and run the FastAPI and Streamlit containers, orchestrating them in a single network.
2. **Direct Execution via Bash Scripts**: Quickly set up and launch the app using provided Bash scripts, bypassing Docker for simpler local execution.

This solution combines state-of-the-art NLP, experiment tracking, and deployment capabilities, creating a powerful tool for sentiment analysis in financial contexts. With flexible deployment and a robust model pipeline, this project is designed for scalability, reproducibility, and practical financial insights. For full instructions on deploying the web application, see the [Web App & Docker Deployment](Web-App-&-Docker-Deployment) page.

---