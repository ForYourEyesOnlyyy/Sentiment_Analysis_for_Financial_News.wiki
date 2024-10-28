# Components

The **Sentiment Analysis for Financial News** project is organized to support efficient data processing, model training, and web app deployment. This page provides an overview of the project’s main components, including the project structure, data processing pipelines, model training and evaluation, and web application deployment.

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

## Data Processing and Pipelines

Data processing is orchestrated using ZenML to ensure efficient, reproducible data transformations. The main pipeline, `training_data_pipeline`, performs several essential steps to prepare raw data for model training:

1. **Load Data**:
   - Loads raw data into a DataFrame format for preprocessing.

2. **Preprocess Data**:
   - Cleans and standardizes tweet data, removing irrelevant symbols and handling missing values.

3. **Split Data**:
   - Splits the data into training and testing sets, with a configurable split ratio.

4. **Prepare Dataloaders**:
   - Converts the split data into PyTorch-compatible data loaders, using BERT-based tokenization to format tweets for model input.

ZenML handles the organization and versioning of this pipeline, allowing users to consistently reproduce results and leverage the latest preprocessed data for training.

### Extracting Dataloaders from the Latest Pipeline Run

The `extract_latest_loaders` function provides quick access to the most recent `train_loader` and `val_loader` created by the pipeline, ensuring that only the latest data loaders are used for training.

---

## Model Training and Evaluation

Model training is conducted in the `model_experiments.ipynb` notebook, which allows users to experiment with various architectures and hyperparameters. Key features include:

1. **Data Loader Extraction**:
   - Fetches the latest data loaders for training and validation, ensuring consistency with the latest data preprocessing steps.

2. **Model Architecture**:
   - A primary BERT-based model for sentiment classification is defined, with flexibility for users to experiment with additional architectures.

3. **Training and Validation**:
   - Includes `train_one_epoch` and `val_one_epoch` functions to handle training and validation logic, logging loss and accuracy metrics to MLflow.

4. **MLflow Integration**:
   - Tracks all training experiments, including parameters, metrics, and model versions, in MLflow. The best-performing model is registered as the “Champion” model for easy retrieval during deployment.

5. **Evaluation Metrics**:
   - Key metrics such as training loss, validation loss, and validation accuracy are logged, with optional support for precision, recall, and F1-score.

---

## Web App & Deployment

The web application includes a REST API (powered by FastAPI) and a front-end interface (built with Streamlit), offering a comprehensive solution for real-time sentiment analysis.

### REST API with FastAPI

The FastAPI endpoint accepts a text input (e.g., a tweet) and returns sentiment predictions along with the inference time. This API enables backend processing for the Streamlit UI and external applications that may require sentiment analysis functionality.

### User Interface with Streamlit

Streamlit provides a user-friendly interface where users can input tweets for analysis and view real-time sentiment predictions. The UI is connected to the FastAPI backend, which performs inference and returns results.

### Docker & Deployment

The entire application is containerized with Docker, facilitating easy deployment and scalability:

- **Dockerfiles**:
  - Separate Dockerfiles are provided for FastAPI and Streamlit services.

- **Docker Compose**:
  - A `docker-compose.yml` file builds and runs both services, creating a shared network for communication between the API and UI.
  - A shared project folder is mounted in Docker Compose to allow both services to access necessary files without duplicating resources.

#### Running the Application

To start the web app, users can either run the application via Docker Compose or use provided Bash scripts for a simpler local setup.

This comprehensive setup enables efficient deployment, seamless inter-service communication, and quick access to real-time sentiment predictions.

--- 

This **Components** page provides a high-level overview of each major aspect of the project, from data handling to deployment, and gives users a clear understanding of how to navigate and use the various components.