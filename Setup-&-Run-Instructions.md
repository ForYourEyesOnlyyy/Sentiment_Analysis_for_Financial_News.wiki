This page provides step-by-step instructions to set up and run the **Sentiment Analysis for Financial News** project. Follow these steps to install dependencies, set up the environment, and launch the application.

---

## Prerequisites

Make sure you have the following installed on your system:

- **Python 3.11+**
- **Docker** (for containerized deployment)
- **pip** (Python package installer)

---

## Installation

1. **Clone the repository**:
   - Clone the project repository to your local machine and navigate into the project directory.
   ```bash
   git clone https://github.com/ForYourEyesOnlyyy/Sentiment_Analysis_for_Financial_News.git
   cd Sentiment-Analysis-for-Financial-News
   ```

2. **Create a Virtual Environment**:
   - Set up an isolated Python environment to manage dependencies.
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   ```

3. **Set Up the Project**:
   - Run the `setup.sh` script to install dependencies, create the ZenML stack, and set it as the current stack.
   ```bash
   bash setup.sh
   ```

4. **Run MLflow UI** (Optional):
   - If you want to view or track experiment results, you can launch the MLflow UI.
   ```bash
   bash scripts/mlflow_ui.sh
   ```

5. **Shutdown**:
   - Once done with the project, run the following command to stop all background processes (such as the ZenML server).
   ```bash
   bash shutdown.sh
   ```

---

## Running the Web App

To launch the web application, which includes the FastAPI backend and Streamlit UI, you have two options: using Docker or running the app directly with Bash scripts.

### Option 1: Run with Docker

1. Ensure Docker is installed and running on your machine.
2. Use Docker Compose to build and run the web app. This will start both the FastAPI backend and Streamlit UI in separate containers.
   ```bash
   docker-compose -f deployment/docker-compose.yml up --build
   ```

### Option 2: Run with Bash Scripts

1. Run the setup script to install dependencies and set up the environment:
   ```bash
   bash setup.sh
   ```
2. Use the following command to start the app without Docker:
   ```bash
   bash run.sh
   ```

---

By following these instructions, you can set up and run the **Sentiment Analysis for Financial News** application, enabling both backend API functionality and an interactive web interface for sentiment analysis of financial news tweets.