# 🚀 Kubeflow Pipelines & Apache Airflow — ML Tutorial

A hands-on tutorial covering end-to-end ML pipeline orchestration using **Kubeflow Pipelines** (for model training) and **Apache Airflow** (for workflow scheduling), demonstrated on the MNIST digit classification task.

---

## 📁 Project Structure

```
├── kubeflow_pipeline.ipynb   # Full Kubeflow KFP pipeline (MNIST classifier)
├── airflow.ipynb            # Apache Airflow DAG for ML retraining
├── mnist_pipeline.yaml          # Compiled KFP pipeline (auto-generated)
└── README.md
```

---

## 🧠 What This Project Covers

### Kubeflow Pipelines
- Defining reusable ML components using `@dsl.component`
- Passing artifacts (datasets, models, metrics) between components
- Building a multi-step pipeline: **Load → Preprocess → Build → Train**
- Logging metrics and confusion matrices via Kubeflow Artifacts
- Saving models in TFServing format (`/1/` subfolder convention)
- Compiling pipelines to YAML and submitting to KFP

### Apache Airflow
- Defining a `DAG` with `default_args`
- Using `PythonOperator` for ML training and retraining tasks
- Setting up task dependencies with `>>` operator
- Scheduling workflows with `timedelta`

---

## 🏗️ Kubeflow Pipeline Architecture

```
load_dataset
     │
     ▼
preprocessing
     │
     ▼
model_building
     │
     ▼
model_training  ──► Metrics + Confusion Matrix + Saved Model
```

### Components

| Component | Description |
|---|---|
| `load_dataset` | Loads MNIST from Keras, saves train/test splits as artifacts |
| `preprocessing` | Reshapes to `(N,28,28,1)`, normalizes pixels to 0–1 |
| `model_building` | Defines CNN architecture (Conv2D → MaxPool → Dense) |
| `model_training` | Compiles, fits, evaluates model; exports metrics & TFServing model |

---

## ⚙️ Prerequisites

### Python Dependencies
```bash
pip install kfp==2.1.3
pip install tensorflow
pip install scikit-learn
pip install apache-airflow
```

## 🚀 Getting Started

### 1. Start Minikube

```bash
minikube start --cpus=4 --memory=6144 --driver=docker
minikube addons enable default-storageclass
minikube addons enable storage-provisioner
```

### 2. Deploy Kubeflow Pipelines (Standalone)

```bash
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=2.1.3"
kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/platform-agnostic?ref=2.1.3"

# Wait for all pods to be ready (~3-5 mins)
kubectl get pods -n kubeflow -w
```

### 3. Port-Forward the KFP UI

```bash
kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

### 4. Compile and Submit the Pipeline

```python
import kfp

# Compile
kfp.compiler.Compiler().compile(mnist_pipeline, 'mnist_pipeline.yaml')

# Connect and run
client = kfp.Client(host='http://localhost:8080')
run = client.create_run_from_pipeline_func(
    mnist_pipeline,
    arguments={"hyperparameters": {"lr": "0.01", "num_epochs": "5"}},
    run_name='mnist-run-01'
)
```

---

## 🔄 Airflow DAG

The `retraining_dag.py` defines a simple ML retraining workflow:

```
start >> train_model >> retrain_model >> end
```

### Deploy to Airflow

```bash
# Copy DAG to Airflow dags folder
cp retraining_dag.py ~/airflow/dags/

# Start Airflow (standalone)
airflow standalone
```

Open [http://localhost:8080](http://localhost:8080) to see the DAG in the Airflow UI.

---
-

## 👤 Author

**Sovith Kumar Singh**
- GitHub: [@Sovith07](https://github.com/Sovith07)
- LinkedIn: [sovithkumarsingh](https://www.linkedin.com/in/sovithkumarsingh)
- Email: sovithkumarsingh786786@gmail.com
