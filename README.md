# OpenTelemetry kpt Package

A kpt package demonstrating the **configuration-as-data** approach using the OpenTelemetry demo application.

## What this package does

- Packages the OpenTelemetry demo as a kpt package
- Splits the monolithic YAML into individual files per resource
- Uses `set-labels` pipeline to manage labels across all 84 resources

## Prerequisites

- [kpt](https://kpt.dev/installation/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- A Kubernetes cluster (minikube, GKE, etc.)

## Usage

### 1. Fetch the package
```bash
kpt pkg get https://github.com/abdulrahman11a/opentelemetry-kpt-demo.git
```

### 2. Run the pipeline
```bash
kpt fn render .
```

### 3. Deploy
```bash
kpt live init . --namespace otel-demo
kpt live apply .
```

## Package structure
```
opentelemetry-kpt-package/
├── Kptfile                 # Pipeline definition
├── functions/
│   └── set-labels.yaml     # Labels configuration
└── resources/              # Individual resource files
    ├── Deployment-frontend.yaml
    ├── Service-frontend.yaml
    └── ...
```
