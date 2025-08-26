# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **LLM Engineer's Handbook** repository - a complete end-to-end LLM system that demonstrates production-ready ML engineering practices. The project implements a "LLM Twin" system that creates personalized content using RAG (Retrieval-Augmented Generation), fine-tuned LLMs, and comprehensive MLOps pipelines.

## Architecture

The codebase follows **Domain-Driven Design (DDD)** principles with clear separation of concerns:

```
llm_engineering/           # Main package
├── domain/               # Core business entities (documents, chunks, datasets)
├── application/          # Business logic (crawlers, RAG, preprocessing)
├── infrastructure/       # External services (AWS, MongoDB, Qdrant, FastAPI)
└── model/               # LLM training, evaluation, and inference
```

**Import flow**: `infrastructure` → `model` → `application` → `domain`

### Key Components

- **Domain Layer**: Document entities (ArticleDocument, PostDocument, etc.) inherit from base NoSQL/Vector classes in `domain/base/`
- **Application Layer**: 
  - Crawlers for LinkedIn, Medium, GitHub data collection
  - RAG implementation with query expansion and reranking
  - Data preprocessing pipelines (cleaning, chunking, embedding)
- **Infrastructure Layer**: Database connections, AWS SageMaker integration, FastAPI servers
- **Pipelines**: ZenML orchestrated ML workflows in `pipelines/` directory
- **Steps**: Reusable ZenML components in `steps/` directory

## Development Commands

### Environment Setup
```bash
# Install dependencies (excludes AWS by default)
uv sync

# For AWS/cloud work
uv sync --extra aws

# Activate environment
uv shell
```

### Infrastructure Management
```bash
# Start local development stack (MongoDB, Qdrant, ZenML)
uv poe local-infrastructure-up

# Stop local infrastructure
uv poe local-infrastructure-down

# Start inference API server
uv poe run-inference-ml-service
```

### Code Quality
```bash
# Lint checking and fixing
uv poe lint-check
uv poe lint-fix

# Format checking and fixing  
uv poe format-check
uv poe format-fix

# Security check for leaked credentials
uv poe gitleaks-check
```

### Testing
```bash
# Run all tests
uv poe test
```

## ML Pipelines

All ML workflows are orchestrated through **ZenML pipelines**. Use `tools/run.py` as the entry point:

### Data Collection & Processing
```bash
# ETL data collection from LinkedIn/Medium/GitHub
uv poe run-digital-data-etl

# Feature engineering (cleaning, chunking, embedding)
uv poe run-feature-engineering-pipeline

# Generate instruction datasets for training
uv poe run-generate-instruct-datasets-pipeline

# Generate preference datasets for DPO training
uv poe run-generate-preference-datasets-pipeline

# Run complete data pipeline
uv poe run-end-to-end-data-pipeline
```

### Training & Evaluation
```bash
# Train LLM (requires AWS SageMaker setup)
uv poe run-training-pipeline

# Evaluate trained models
uv poe run-evaluation-pipeline
```

### Inference & RAG
```bash
# Test RAG retrieval only
uv poe call-rag-retrieval-module

# Test full inference pipeline
uv poe call-inference-ml-service
```

## AWS SageMaker Setup

For training and inference, AWS SageMaker is required:

```bash
# Create SageMaker roles (run once)
uv poe create-sagemaker-role
uv poe create-sagemaker-execution-role

# Deploy inference endpoint
uv poe deploy-inference-endpoint

# Test deployed model
uv poe test-sagemaker-endpoint

# Clean up
uv poe delete-inference-endpoint
```

## Configuration

- **Environment**: Configure `.env` file using `.env.example` template
- **Pipeline configs**: YAML files in `configs/` directory control pipeline execution
- **Settings**: `llm_engineering/settings.py` centralizes all configuration with `.env` file integration
- **Code formatting**: `ruff.toml` defines formatting rules (line length 120, Python 3.11 target)

## Key Services Integration

- **ZenML**: ML pipeline orchestration (dashboard at `localhost:8237`)
- **MongoDB**: Data warehouse (`localhost:27017`, database: `twin`)
- **Qdrant**: Vector database (`localhost:6333`)
- **OpenAI**: LLM API for dataset generation
- **HuggingFace**: Model registry and tokenization
- **Comet ML/Opik**: Experiment tracking and prompt monitoring
- **AWS SageMaker**: Model training and inference hosting

## Data Flow

1. **ETL**: Crawl data from social platforms → store in MongoDB
2. **Feature Engineering**: Clean, chunk, embed documents → store in Qdrant
3. **Dataset Generation**: Create instruction/preference datasets using OpenAI
4. **Training**: Fine-tune LLaMA models on AWS SageMaker (SFT + DPO)
5. **Inference**: Deploy model to SageMaker + RAG retrieval system

## Development Tips

- Start with local infrastructure: `uv poe local-infrastructure-up`
- Use ZenML dashboard to monitor pipeline execution and artifacts
- Check `tools/` directory for utility scripts (`rag.py`, `data_warehouse.py`, etc.)
- All ML artifacts are managed through ZenML's artifact store
- Monitor inference calls through Opik dashboard for prompt tracking