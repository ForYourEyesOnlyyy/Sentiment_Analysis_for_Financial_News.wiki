### Page 1: Data Preprocessing and Pipelines

# Data Preprocessing and Pipelines

Data preprocessing is managed by ZenML, ensuring consistency and efficiency in data handling across experiments and deployments. The main pipeline, `training_data_pipeline`, transforms raw data into processed data loaders ready for model training. The pipeline is configurable via `TrainingPipelineParams`, allowing for adjustments in batch size, tokenizer, and train-test split ratio.

## Pipeline Steps

1. **Load Data**:
   - The `load` step loads the raw data using the `data.load_data()` function, returning a DataFrame with financial news tweets. This serves as the initial input for subsequent steps.

2. **Preprocess Data**:
   - The `preprocess` step performs various cleaning and standardization transformations on the tweet text. This includes handling missing values, removing irrelevant symbols, and ensuring text uniformity for tokenization.

3. **Split Data**:
   - The `split` step divides the data into training and testing sets, based on the `TrainingPipelineParams` configuration for split ratio.

4. **Prepare Dataloaders**:
   - Converts the split data into PyTorch-compatible data loaders, tokenizing the text based on BERT configurations and batching it for model training. Returns `train_loader` and `val_loader` dictionaries ready for use.

## Example Pipeline Setup and Execution

```python
from config import config
from training_data_pipeline import training_data_pipeline, TrainingPipelineParams
from src.data import load, preprocess, split, prepare_dataloaders

# Define pipeline parameters
pipeline_params = TrainingPipelineParams(
    batch_size=config.batch_size,
    tokenizer_name=config.tokenizer_name,
    split_ratio=config.split_ratio)

# Initialize pipeline steps
load_instance = load()
preprocess_instance = preprocess()
split_instance = split(params=pipeline_params)
prepare_dataloaders_instance = prepare_dataloaders(params=pipeline_params)

# Create and run pipeline instance
training_data_pipeline_instance = training_data_pipeline(
    load=load_instance,
    preprocess=preprocess_instance,
    split=split_instance,
    prepare_dataloaders=prepare_dataloaders_instance)

training_data_pipeline_instance.run()
```

This pipeline simplifies the end-to-end data preparation process, from loading raw data to generating preprocessed data loaders for model training.

## Extracting Dataloaders from the Latest Pipeline Run

The `extract_latest_loaders` function retrieves data loaders from the most recent `training_data_pipeline` run. Using ZenML’s client API, it pulls the latest `train_loader` and `val_loader` artifacts, ensuring consistency with recent preprocessed data.

```python
from zenml.client import Client

def extract_latest_loaders() -> dict:
    client = Client()
    pipeline_name = "training_data_pipeline"
    pipeline = client.get_pipeline(pipeline_name)
    latest_run = pipeline.last_run
    loaders_step = latest_run.steps["prepare_dataloaders"]
    artifact = loaders_step.output.load()
    train_loader = artifact["train"]
    val_loader = artifact["validation"]
    print(f"Pipeline artifact: {latest_run.id} loaded successfully")
    return {"train": train_loader, "validation": val_loader}
```

---