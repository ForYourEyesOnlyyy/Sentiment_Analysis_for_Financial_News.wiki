The **Sentiment Analysis for Financial News** web application consists of a REST API (FastAPI) and a user interface (Streamlit), designed for real-time sentiment analysis. The application is containerized with Docker, enabling streamlined deployment and efficient resource management.

## REST API with FastAPI

The FastAPI-based REST API accepts a text input, such as a tweet, and returns sentiment predictions. It calculates inference time to provide real-time performance insights.

- **API Endpoint**: Accepts a JSON payload with a "text" field and returns sentiment (positive, neutral, or negative) along with inference time.
- **Inference Functionality**: The API performs model inference to classify sentiment, leveraging the best-performing model from MLflow.

Example request to the FastAPI endpoint:
```python
import requests

response = requests.post("http://localhost:8000/predict", json={"tweet": "Sample financial news tweet"})
print(response.json())  # {'tweet': 'Sample financial news tweet', 'sentiment': 'positive', 'processing_time_seconds': 0.06371}
```

## User Interface with Streamlit

Streamlit provides a front-end interface where users can input tweets for analysis and view sentiment predictions in real-time. This UI is ideal for non-technical users, making sentiment analysis accessible without coding or API interaction.

Example Streamlit code for sending data to FastAPI:
```python
import streamlit as st
import requests

st.title("Financial News Sentiment Analysis")
input_text = st.text_area("Enter a financial news tweet to analyze its sentiment.")
if st.button("Analyze Sentiment"):
    response = requests.post("http://api:8000/predict", json={"text": input_text})
    if response.status_code == 200:
        result = response.json()
        st.write(f"Sentiment: {result['sentiment']}")
        st.write(f"Inference Time: {result['inference_time']} seconds")
    else:
        st.write("Error: Could not connect to the sentiment analysis API.")
```

## Docker & Deployment Setup

The project uses Docker Compose to manage both the FastAPI and Streamlit containers, ensuring lightweight and efficient deployment.

1. **Dockerfiles**:
   - **API Dockerfile**: Configures the FastAPI backend image for sentiment analysis requests.
   - **App Dockerfile**: Configures the Streamlit front-end image for user interactions.

2. **Docker Compose**:
   - The `docker-compose.yml` file builds and runs both containers, creating a shared network for inter-service communication.
   - **Project Folder Mount**: A shared project folder is mounted in Docker Compose, allowing both containers to access required files without duplicating resources.
   - **Networking**: Docker Compose configures a network for communication between FastAPI and Streamlit, enabling smooth interaction for real-time predictions.

To launch the web app using Docker Compose:
```bash
docker-compose -f deployment/docker-compose.yml up --build
```

This setup builds and launches both containers, creating a streamlined, scalable, and responsive web application for sentiment analysis of financial news tweets.