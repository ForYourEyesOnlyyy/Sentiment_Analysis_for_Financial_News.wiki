Model training is conducted in the `model_experiments.ipynb` notebook, where various architectures and hyperparameters can be tested. This notebook is structured for flexibility, allowing experimentation with different models while leveraging MLflow for efficient tracking.

## Training Workflow

1. **Data Loader Extraction**:
   - The notebook fetches data loaders from the latest ZenML pipeline run, ensuring training consistency with recent data preprocessing.

2. **Model Architecture**:
   - The primary example architecture uses `SentimentAnalysisModel`, a BERT-based model with an added fully connected layer for classification. The notebook’s flexible structure also supports additional architectures such as RoBERTa or custom layers.

3. **Training and Validation Functions**:
   - **`train_one_epoch`**: Executes a forward pass for each batch, computes the loss, and performs model parameter updates, logging training loss in MLflow.
   - **`val_one_epoch`**: Runs validation on unseen data, logging validation loss and accuracy. If accuracy improves, the model is saved as the best version.

## MLflow Integration

MLflow is essential for tracking experiments, versioning models, and ensuring reproducibility. The notebook logs parameters, metrics, and model versions in MLflow’s Model Registry, simplifying comparison and management.

- **Parameter Logging**: Logs key hyperparameters such as learning rate and epoch count.
- **Metric Logging**: Tracks training and validation losses, accuracy, and optional metrics like precision, recall, and F1-score.
- **Model Versioning**: Registers models in MLflow Model Registry for easy access.
- **Champion Model Selection**: Automatically assigns the “Champion” alias to the model with the best validation accuracy for reliable deployment.

### Example Workflow for Model Training and Evaluation

```python
from src.data import SentimentAnalysisModel, train_one_epoch, val_one_epoch, register_model, update_champion_alias
import mlflow
import torch.optim as optim
import os

# Model and training configuration
epochs = 5
device = 'cuda' if torch.cuda.is_available() else 'cpu'
learning_rate = 2e-5
model_name = 'sentiment_analysis_experiment'

# Initialize model, criterion, and optimizer
model = SentimentAnalysisModel(bert_model_name='bert-base-uncased', num_labels=3).to(device)
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=learning_rate)

# Tracking with MLflow
with mlflow.start_run():
    mlflow.log_param("learning_rate", learning_rate)
    mlflow.log_param("epochs", epochs)
    for epoch in range(epochs):
        train_one_epoch(model, train_loader, optimizer, criterion, device, epoch)
        best_so_far = val_one_epoch(model, val_loader, criterion, device, epoch, best_so_far, model_name)
    # Register and assign Champion model
    run_id = mlflow.active_run().info.run_id
    register_model(run_id, model_name, "Experimenting with BERT-based architecture")
    update_champion_alias(model_name)
```

---