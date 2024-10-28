This page provides guidance on using the **Sentiment Analysis for Financial News** web application, which includes an interactive Streamlit UI and a FastAPI-based REST API for sentiment predictions.

---

### User Interface

> **Note:**  
> If you are running the project for the first time, execute the setup script to install dependencies and set up the environment:
> ```bash
> bash setup.sh
> ```
> When you are finished with the project, remember to stop background services like the ZenML server by running:
> ```bash
> bash shutdown.sh
> ```
> If any questions arise, please visit the [Setup & Run Instructions](Setup-&-Run-Instructions) page for additional guidance.

To start the project and launch the UI, simply run the following command:

```bash
bash run.sh
```

For more detailed setup instructions, please visit the [Setup & Run Instructions](Setup-&-Run-Instructions) page.

Once the application is running, follow these steps to use the Streamlit UI:

#### Step 1: Enter Text

Type or paste a tweet into the text box provided in the Streamlit UI.

<img width="1291" alt="Streamlit UI Text Entry" src="https://github.com/user-attachments/assets/d4c8b61a-4306-464a-a911-4d085f314d72">

#### Step 2: Analyze Sentiment

Click the "Analyze Sentiment" button to view the sentiment result and inference time. The predicted sentiment and processing time will display below the button.

<img width="1291" alt="Streamlit UI Sentiment Analysis Result" src="https://github.com/user-attachments/assets/00a6b5de-79f9-4505-a4a8-f1baa3dc31c7">

#### Step 3: Verify Results

If everything is set up correctly, you should see an output similar to the example below, showing the tweet's sentiment, the predicted label (e.g., negative, neutral, or positive), and the processing time.

<img width="1291" alt="Streamlit UI Final Result" src="https://github.com/user-attachments/assets/ea593dbc-aa36-4b7a-be57-e42f194d6157">


The FastAPI backend processes requests and returns predictions to the Streamlit UI for a smooth, interactive experience.

---

### FastAPI REST API

In addition to the Streamlit UI, you can interact with the model through the FastAPI REST API. Ensure the FastAPI server is running by executing:

```bash
bash scripts/run_fastapi.sh
```

Once the API is running, you can send HTTP POST requests to analyze the sentiment of tweets.

#### Example Usage

```python
import requests

# Define the API endpoint and tweet text
url = "http://localhost:8000/predict"
data = {"tweet": "Sample financial news tweet"}

# Send a POST request to get sentiment prediction
response = requests.post(url, json=data)

# Display the response
if response.status_code == 200:
    result = response.json()
    print(f"Tweet: {result['tweet']}")
    print(f"Sentiment: {result['sentiment']}")
    print(f"Processing Time (seconds): {result['processing_time_seconds']}")
else:
    print("Error:", response.status_code, response.json())
```

**Expected Input JSON**:
```json
{"tweet": "some text"}
```

**Expected Output JSON**:
```json
{
  "tweet": "some text",
  "sentiment": "positive",
  "processing_time_seconds": 0.06371
}
```








