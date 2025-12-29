# 🔌 API Reference

<div align="center">

### Complete API Documentation

![API Version](https://img.shields.io/badge/API_Version-v1.0-blue)
![Python](https://img.shields.io/badge/Python-3.8+-green)
![REST](https://img.shields.io/badge/REST-Available-orange)

</div>

---

## 📑 Table of Contents

<table>
<tr>
<td width="50%">

### 🐍 Python API
- [DepressionPredictor Class](#-depressionpredictor-class)
- [Data Loading](#-data-loading)
- [Preprocessing](#-preprocessing)
- [Visualization](#-visualization)

</td>
<td width="50%">

### 🌐 REST API
- [Prediction Endpoints](#-prediction-endpoints)
- [Model Endpoints](#-model-endpoints)
- [Health & Status](#-health--status)
- [Error Handling](#-error-handling)

</td>
</tr>
</table>

---

## 🐍 Python API

### 📦 DepressionPredictor Class

Main class for all model operations.

```python
class DepressionPredictor: 
    """
    Advanced Depression Predictor Model
    
    A deep learning model for predicting depression indicators
    based on demographic, behavioral, and symptom features.
    """
```

---

#### Constructor

```python
__init__(model_path=None, config=None, preprocessor=None)
```

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>model_path</code></td>
<td>str | None</td>
<td>None</td>
<td>Path to pre-trained model file (. h5)</td>
</tr>
<tr>
<td><code>config</code></td>
<td>str | dict | None</td>
<td>None</td>
<td>Configuration file path or dictionary</td>
</tr>
<tr>
<td><code>preprocessor</code></td>
<td>Preprocessor | None</td>
<td>None</td>
<td>Custom preprocessor instance</td>
</tr>
</table>

**Examples:**

```python
# Basic initialization
model = DepressionPredictor()

# Load pre-trained model
model = DepressionPredictor(model_path='models/best_model.h5')

# With config file
model = DepressionPredictor(config='config/production.yml')

# With custom preprocessor
from depression_predictor.preprocessing import CustomPreprocessor
preprocessor = CustomPreprocessor()
model = DepressionPredictor(preprocessor=preprocessor)
```

**Returns:** `DepressionPredictor` instance

**Raises:**
- `FileNotFoundError` - If model_path doesn't exist
- `ValueError` - If config is invalid

---

#### predict()

```python
predict(data, return_proba=False, batch_size=32)
```

Make predictions on input data.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>data</code></td>
<td>DataFrame | ndarray</td>
<td>Required</td>
<td>Input features</td>
</tr>
<tr>
<td><code>return_proba</code></td>
<td>bool</td>
<td>False</td>
<td>Return probabilities instead of classes</td>
</tr>
<tr>
<td><code>batch_size</code></td>
<td>int</td>
<td>32</td>
<td>Batch size for prediction</td>
</tr>
</table>

**Returns:** 
- If `return_proba=False`: `np.ndarray` of predictions (0 or 1)
- If `return_proba=True`: `np.ndarray` of probabilities (0.0 to 1.0)

**Example:**

```python
import pandas as pd

# Load data
data = pd.read_csv('data.csv')

# Get class predictions
predictions = model.predict(data)
# Output: array([0, 1, 0, 1, ... ])

# Get probabilities
probabilities = model.predict(data, return_proba=True)
# Output: array([0.23, 0.76, 0.12, 0.89, ...])
```

**Raises:**
- `ValueError` - If data shape is invalid
- `TypeError` - If data type is unsupported

---

#### predict_single()

```python
predict_single(sample, explain=False)
```

Predict for a single sample with detailed results.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>sample</code></td>
<td>dict</td>
<td>Required</td>
<td>Feature dictionary</td>
</tr>
<tr>
<td><code>explain</code></td>
<td>bool</td>
<td>False</td>
<td>Include prediction explanation</td>
</tr>
</table>

**Returns:** `dict` with keys:
- `prediction`: int (0 or 1)
- `probability`: float (0.0 to 1.0)
- `confidence`: str ('low', 'medium', 'high')
- `risk_level`: str ('minimal', 'low', 'moderate', 'elevated', 'high')
- `timestamp`: str (ISO format)
- `explanation`: dict (if `explain=True`)

**Example:**

```python
sample = {
    'age': 28,
    'gender': 'female',
    'sleep_hours': 5.5,
    'mood_score': 3,
    # ... other features
}

result = model.predict_single(sample, explain=True)

print(f"""
Prediction:  {result['prediction']}
Probability: {result['probability']:. 1%}
Confidence: {result['confidence']}
Risk Level: {result['risk_level']}
""")

# With explanation
if 'explanation' in result:
    print(f"Top Feature:  {result['explanation']['top_features'][0]}")
```

---

#### train()

```python
train(X, y, validation_data=None, epochs=100, batch_size=32, 
      callbacks=None, verbose=1)
```

Train the model on provided data.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>X</code></td>
<td>DataFrame | ndarray</td>
<td>Required</td>
<td>Training features</td>
</tr>
<tr>
<td><code>y</code></td>
<td>Series | ndarray</td>
<td>Required</td>
<td>Training labels</td>
</tr>
<tr>
<td><code>validation_data</code></td>
<td>tuple | None</td>
<td>None</td>
<td>(X_val, y_val) for validation</td>
</tr>
<tr>
<td><code>epochs</code></td>
<td>int</td>
<td>100</td>
<td>Number of training epochs</td>
</tr>
<tr>
<td><code>batch_size</code></td>
<td>int</td>
<td>32</td>
<td>Training batch size</td>
</tr>
<tr>
<td><code>callbacks</code></td>
<td>list | None</td>
<td>None</td>
<td>Keras callbacks</td>
</tr>
<tr>
<td><code>verbose</code></td>
<td>int</td>
<td>1</td>
<td>Verbosity mode (0, 1, 2)</td>
</tr>
</table>

**Returns:** `History` object containing training metrics

**Example:**

```python
from sklearn.model_selection import train_test_split

# Split data
X_train, X_val, y_train, y_val = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train model
history = model.train(
    X_train, y_train,
    validation_data=(X_val, y_val),
    epochs=100,
    batch_size=32
)

# Plot training history
import matplotlib.pyplot as plt
plt.plot(history.history['accuracy'], label='Training')
plt.plot(history.history['val_accuracy'], label='Validation')
plt.legend()
plt.show()
```

---

#### evaluate()

```python
evaluate(X_test, y_test, return_predictions=False)
```

Evaluate model performance on test data. 

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>X_test</code></td>
<td>DataFrame | ndarray</td>
<td>Required</td>
<td>Test features</td>
</tr>
<tr>
<td><code>y_test</code></td>
<td>Series | ndarray</td>
<td>Required</td>
<td>True labels</td>
</tr>
<tr>
<td><code>return_predictions</code></td>
<td>bool</td>
<td>False</td>
<td>Also return predictions</td>
</tr>
</table>

**Returns:** `dict` with metrics:
- `accuracy`: float
- `precision`: float
- `recall`: float
- `f1_score`: float
- `auc`: float
- `confusion_matrix`: ndarray
- `predictions`: ndarray (if `return_predictions=True`)

**Example:**

```python
results = model.evaluate(X_test, y_test, return_predictions=True)

print(f"""
Model Performance:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Accuracy:    {results['accuracy']:.2%}
Precision:  {results['precision']:.2%}
Recall:     {results['recall']:.2%}
F1 Score:   {results['f1_score']:.2%}
AUC:        {results['auc']:.3f}
""")
```

---

#### save()

```python
save(filepath, save_weights_only=False, include_optimizer=True)
```

Save the model to disk.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>filepath</code></td>
<td>str</td>
<td>Required</td>
<td>Path to save model (. h5 or .keras)</td>
</tr>
<tr>
<td><code>save_weights_only</code></td>
<td>bool</td>
<td>False</td>
<td>Save only weights (not architecture)</td>
</tr>
<tr>
<td><code>include_optimizer</code></td>
<td>bool</td>
<td>True</td>
<td>Include optimizer state</td>
</tr>
</table>

**Example:**

```python
# Save complete model
model.save('models/my_model.h5')

# Save weights only
model.save('models/weights.h5', save_weights_only=True)

# Save without optimizer (smaller file)
model.save('models/inference_model.h5', include_optimizer=False)
```

---

#### load()

```python
load(filepath, compile=True)
```

Load a model from disk.

<table>
<tr>
<th>Parameter</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
<tr>
<td><code>filepath</code></td>
<td>str</td>
<td>Required</td>
<td>Path to saved model</td>
</tr>
<tr>
<td><code>compile</code></td>
<td>bool</td>
<td>True</td>
<td>Compile the model after loading</td>
</tr>
</table>

**Example:**

```python
model = DepressionPredictor()
model.load('models/best_model.h5')
```

---

### 📊 Data Loading

```python
from depression_predictor.data import (
    load_dataset,
    load_sample_data,
    DataGenerator
)
```

#### load_dataset()

```python
load_dataset(dataset_type='train', path=None)
```

Load training or testing dataset.

**Parameters:**
- `dataset_type`: str - 'train' or 'test'
- `path`: str | None - Custom dataset path

**Returns:** `tuple` - (X, y)

**Example:**

```python
# Load training data
X_train, y_train = load_dataset('train')

# Load test data
X_test, y_test = load_dataset('test')

# Load custom dataset
X_custom, y_custom = load_dataset(path='data/custom.csv')
```

---

#### load_sample_data()

```python
load_sample_data(n_samples=100, random_state=42)
```

Load sample data for testing.

**Example:**

```python
# Get 100 sample rows
X_sample, y_sample = load_sample_data(n_samples=100)
```

---

### 🔧 Preprocessing

```python
from depression_predictor.preprocessing import (
    Preprocessor,
    FeatureScaler,
    FeatureEncoder
)
```

#### Preprocessor Class

```python
class Preprocessor:
    def fit(X, y=None)
    def transform(X)
    def fit_transform(X, y=None)
    def inverse_transform(X)
```

**Example:**

```python
from depression_predictor.preprocessing import Preprocessor

# Create preprocessor
preprocessor = Preprocessor()

# Fit on training data
preprocessor.fit(X_train)

# Transform test data
X_test_processed = preprocessor.transform(X_test)
```

---

### 📊 Visualization

```python
from depression_predictor.visualization import (
    plot_predictions,
    plot_feature_importance,
    plot_confusion_matrix,
    plot_roc_curve,
    plot_training_history
)
```

All visualization functions follow this pattern:

```python
def plot_function(data, save_path=None, show=True, **kwargs)
```

**Example:**

```python
# Plot and save
plot_confusion_matrix(
    y_true=y_test,
    y_pred=predictions,
    save_path='plots/confusion. png',
    show=True,
    figsize=(8, 6)
)
```

---

## 🌐 REST API

### Base URL

```
http://localhost:5000/api/v1
```

### 🎯 Prediction Endpoints

#### POST /predict

Make a single prediction.

<table>
<tr>
<td width="50%">

**Request:**

```bash
POST /api/v1/predict
Content-Type: application/json
```

```json
{
  "age": 28,
  "gender": "female",
  "sleep_hours": 5.5,
  "activity_level": "low",
  "mood_score":  3,
  "energy_level": 2,
  "concentration": 4
  // ... other 43 features
}
```

</td>
<td width="50%">

**Response:** `200 OK`

```json
{
  "status": "success",
  "prediction": 1,
  "probability": 0.763,
  "confidence": "high",
  "risk_level":  "elevated",
  "timestamp": "2025-12-29T10:30:00Z",
  "model_version": "1.0.0",
  "processing_time_ms": 42
}
```

</td>
</tr>
</table>

**cURL Example:**

```bash
curl -X POST http://localhost:5000/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 28,
    "gender": "female",
    "sleep_hours": 5.5,
    "mood_score": 3
  }'
```

**Python Example:**

```python
import requests

url = "http://localhost:5000/api/v1/predict"
data = {
    "age": 28,
    "gender": "female",
    "sleep_hours": 5.5,
    "mood_score": 3
}

response = requests. post(url, json=data)
result = response.json()
print(f"Prediction: {result['prediction']}")
```

---

#### POST /batch-predict

Make batch predictions.

**Request:**

```json
{
  "samples": [
    {"age": 28, "sleep_hours": 5.5, ... },
    {"age": 45, "sleep_hours": 7. 0, ...},
    {"age": 32, "sleep_hours": 6.0, ...}
  ],
  "return_probabilities": true
}
```

**Response:** `200 OK`

```json
{
  "status": "success",
  "total_samples": 3,
  "predictions": [
    {
      "id": 0,
      "prediction": 1,
      "probability": 0.763,
      "confidence":  "high"
    },
    {
      "id": 1,
      "prediction": 0,
      "probability": 0.234,
      "confidence":  "high"
    },
    {
      "id": 2,
      "prediction": 0,
      "probability": 0.412,
      "confidence": "medium"
    }
  ],
  "processing_time_ms": 145
}
```

---

### 🔍 Model Endpoints

#### GET /model/info

Get model information.

**Response:** `200 OK`

```json
{
  "model_name": "Advanced Depression Predictor",
  "version": "1.0.0",
  "architecture": "deep_neural_network",
  "performance":  {
    "accuracy": 0.892,
    "precision": 0.875,
    "recall": 0.853,
    "f1_score": 0.864,
    "auc": 0.920
  },
  "training_info": {
    "last_trained": "2025-12-01T00:00:00Z",
    "training_samples": 8000,
    "epochs_trained": 87
  },
  "features":  {
    "total":  50,
    "categories": ["demographic", "behavioral", "symptom", "clinical"]
  },
  "model_size_mb": 15.2,
  "total_parameters": 12789
}
```

---

#### GET /model/features

Get list of required features.

**Response:** `200 OK`

```json
{
  "total_features": 50,
  "features": [
    {
      "name": "age",
      "type": "numerical",
      "range": [18, 80],
      "required": true
    },
    {
      "name": "gender",
      "type": "categorical",
      "values": ["male", "female", "other"],
      "required": true
    }
    // ... other 48 features
  ]
}
```

---

### 💚 Health & Status

#### GET /health

Health check endpoint.

**Response:** `200 OK`

```json
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime_seconds": 3600,
  "timestamp": "2025-12-29T10:30:00Z"
}
```

---

#### GET /status

Detailed status information.

**Response:** `200 OK`

```json
{
  "status": "operational",
  "services": {
    "model":  "loaded",
    "database": "connected",
    "cache": "active"
  },
  "metrics": {
    "total_predictions": 15234,
    "predictions_today": 892,
    "average_response_time_ms": 48
  },
  "system": {
    "cpu_usage": 35.2,
    "memory_usage":  1024,
    "disk_space_gb": 45.3
  }
}
```

---

### ⚠️ Error Handling

#### Error Response Format

```json
{
  "status": "error",
  "error": {
    "code": "ERROR_CODE",
    "message":  "Human readable error message",
    "details": "Additional technical details"
  },
  "timestamp": "2025-12-29T10:30:00Z"
}
```

#### Error Codes

<table>
<tr>
<th>Code</th>
<th>HTTP Status</th>
<th>Description</th>
</tr>
<tr>
<td><code>INVALID_INPUT</code></td>
<td>400</td>
<td>Missing or invalid input features</td>
</tr>
<tr>
<td><code>MISSING_FEATURES</code></td>
<td>400</td>
<td>Required features not provided</td>
</tr>
<tr>
<td><code>INVALID_FORMAT</code></td>
<td>400</td>
<td>Invalid JSON or data format</td>
</tr>
<tr>
<td><code>MODEL_ERROR</code></td>
<td>500</td>
<td>Error during model prediction</td>
</tr>
<tr>
<td><code>SERVER_ERROR</code></td>
<td>500</td>
<td>Internal server error</td>
</tr>
<tr>
<td><code>NOT_FOUND</code></td>
<td>404</td>
<td>Endpoint not found</td>
</tr>
<tr>
<td><code>RATE_LIMIT_EXCEEDED</code></td>
<td>429</td>
<td>Too many requests</td>
</tr>
</table>

**Example Error Response:**

```json
{
  "status": "error",
  "error": {
    "code": "MISSING_FEATURES",
    "message": "Required features are missing",
    "details": "Missing features: ['sleep_hours', 'mood_score']"
  },
  "timestamp": "2025-12-29T10:30:00Z"
}
```

---

### 🔐 Authentication

For production deployments, use API key authentication:

**Request Header:**
```
Authorization: Bearer YOUR_API_KEY
```

**Example:**

```bash
curl -X POST http://localhost:5000/api/v1/predict \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"age": 28, ... }'
```

---

### 📊 Rate Limiting

| Plan | Requests/Minute | Requests/Day |
|------|-----------------|--------------|
| Free | 60 | 1,000 |
| Basic | 300 | 10,000 |
| Pro | 1,000 | 100,000 |

**Rate Limit Headers:**

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1640781600
```

---

## 📚 Additional Resources

<table>
<tr>
<td width="50%" align="center">

### 📖 Related Docs

- [Usage Guide](Usage-Guide)
- [Model Architecture](Model-Architecture)
- [Performance Metrics](Performance-Metrics)

</td>
<td width="50%" align="center">

### 🔗 Quick Links

- [GitHub Issues](https://github.com/willow788/Advanced-depression-predictor-model/issues)
- [Discussions](https://github.com/willow788/Advanced-depression-predictor-model/discussions)

</td>
</tr>
</table>

---

<div align="center">

**[⬅️ Back to Usage Guide](Usage-Guide)** | **[➡️ Next: Performance Metrics](Performance-Metrics)**

</div>