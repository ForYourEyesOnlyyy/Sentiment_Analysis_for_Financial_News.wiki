The **Sentiment Analysis for Financial News** project is organized to support efficient data processing, model training, and web app deployment. The project structure provides a modular setup, promoting easy navigation and facilitating reproducible workflows.

---

## Project Structure

The project directory is organized to separate configuration files, data, models, deployment resources, scripts, and source code. This modular structure promotes easy navigation and facilitates reproducible workflows.

```plaintext
Sentiment-Analysis-for-Financial-News/
├── LICENSE
├── README.md
├── config                    # Configuration files (model name, device type, etc.)
├── data                      # Data directory
│   ├── dvc                   # DVC data management files
│   └── processed             # Processed data files
├── deployment                # Deployment resources
│   ├── Dockerfile.fastapi    # Dockerfile for FastAPI service
│   ├── Dockerfile.streamlit  # Dockerfile for Streamlit app
│   ├── api.py                # FastAPI code for API
│   ├── app.py                # Streamlit app code for front-end
│   ├── docker-compose.yml    # Docker Compose file to coordinate services
│   └── requirements          # Requirements for deployment
│       ├── fastapi-requirements.txt
│       └── streamlit-requirements.txt
├── models                    # Model architectures and saved weights
├── notebooks                 # Jupyter notebooks for exploration, preprocessing, and model training
│   ├── data_exploration.ipynb          # Initial exploration and analysis of data
│   ├── feature_engineering.ipynb       # Feature engineering for model input
│   └── model_experiments.ipynb         # Model experimentation and evaluation
├── pipelines                 # ZenML pipeline scripts for preprocessing and training
│   ├── extract_training_data.py        # Script to extract training data
│   └── training_data_pipeline.py       # Pipeline for processing training data
├── requirements.txt          # General dependencies
├── run.sh                    # Script to run the web app
├── setup.sh                  # Setup script for installing dependencies
├── shutdown.sh               # Script to stop background services
├── scripts                   # Bash scripts for running and setting up the project
│   ├── create_zenml_stack.sh          # Script to create ZenML stack
│   ├── mlflow_ui.sh                   # Script to launch MLflow UI
│   ├── run_app.sh                     # Script to run the web application
│   ├── run_fastapi.sh                 # Script to run FastAPI
│   └── run_zenml_server.sh            # Script to start ZenML server
├── services                  # Additional service configuration and code
└── src                       # Core source code for the app
    ├── data.py               # Data processing and preparation code
    └── inference.py          # Code for making predictions with trained models
```

---

## Detailed Component Pages

For a deeper understanding of each core component, explore the following sections:

- [Data Processing & Pipelines](Data-Processing-&-Pipelines): Details on the ZenML-driven data processing pipeline, including loading, preprocessing, splitting, and data loader preparation.
- [Model Training & Experiment Tracking](Model-Training-&-Experiment-Tracking): Information on model training workflows, MLflow tracking, and model versioning.
- [Web App & Docker Deployment](Web-App-&-Docker-Deployment): Overview of the web application, including the FastAPI-based REST API, Streamlit UI, and Docker deployment setup.

Each page provides an in-depth look at the corresponding workflows, code snippets, and configurations essential for using and extending the project.