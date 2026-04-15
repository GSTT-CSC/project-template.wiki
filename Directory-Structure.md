# Directory Structure

This page explains what every folder and file in the template does. Understanding the layout helps you know where to put new code, data configs, and documentation as your project grows.

---

## Top-Level Layout

```
project-template/
├── Project/               # All ML/AI project code, a project can have multiple sub tasks like segmentation, classification etc.
    |——Task1/
    |——Task2/
    |——App1/
    |——App2/
├── documentation/         # Regulatory and design documentation
├── assets/                # Images used in README and wiki
└── README.md
```

---

## `Project/` — ML Code

This is where all project-specific code lives. It is subdivided into **tasks** (e.g. `Classifier_2D`), a shared library, an inference app, and tests. 

```
Project/
├── Classifier_2D/         # A single ML task (rename/copy for your use case)
│   ├── config/            # .cfg configuration files (training, tuning)
│   ├── mlops/             # MLflow + Optuna entrypoints (run with mlops run(CSC-MLOPS package))
│   │   ├── train.py       # Main training script
│   │   └── tune.py        # Hyperparameter tuning script
│   ├── scripts/           # Utility scripts (data prep, evaluation, visualisation etc. which can run as standalone scripts)
│   ├── src/               # Core task source code
│   │   ├── data_module.py  # Dataset and DataModule definitions
│   │   ├── network.py     # Model architecture
│   │   ├── transforms/    # Data augmentation and preprocessing
│   │   └── utils/         # Task-specific helper functions
│   ├── Dockerfile         # Container definition for this task (can be skipped when prototyping locally)
│   ├── requirements.txt   # Python dependencies for this task
│   └── README.md          # Task-level README
│
├── app/                   # MONAI Deploy inference application
│   ├── config/            # App configuration
│   ├── operators/         # MONAI Deploy operators
│   ├── src/               # App source code
│   │   ├── transforms/    # Inference-time transforms
│   │   └── utils/         # App utilities
│   ├── Dockerfile         # Container for the inference app
│   └── app.py             # App entrypoint
│
├── shared/                # Code shared across multiple tasks
│   └── __init__.py        # Shared utilities, base classes, etc.
│
└── tests/                 # Project-level integration and unit tests
    |—— train_tests/       # Tests for training pipelines
    |—— app_tests/         # Tests for application
    |—— integration_tests/ 
```

### Key Files Explained

| File | Purpose |
|------|---------|
| `src/data_module.py` | Defines how raw data is loaded, split, and batched.  |
| `src/network.py` | Model architecture definition. Swap this out for your own model. |
| `src/transforms/` | Preprocessing and augmentation logic, kept separate from model code for reusability. |
| `mlops/train.py` | Calls the DataModule, Network, and training loop. Logs metrics to MLflow. |
| `mlops/tune.py` | Wraps `train.py` in an Optuna study for automated hyperparameter search. |
| `config/*.cfg` | Human-readable configuration files. All tunable parameters live here — no hardcoding in scripts. |

---

## `documentation/` — Regulatory & Design Docs

This folder contains all compliance and design documentation, structured to support IEC 62304/ ISO13485 medical device software requirements.

```
documentation/
├── data/                  # Structured YAML data feeding the documents
│   ├── requirements.yml   # Software requirements
│   ├── risk.yml           # Risk register entries
│   ├── manual_tests.yml   # Manual test records
│   ├── unit_test_record.yml
│   ├── integration_test_record.yml
│   ├── soup.yml           # Software of Unknown Provenance (third-party libs)
│   ├── versions.yml       # Version history
│   └── ...
├── documents/             # Rendered Markdown source for each document
│   ├── software_requirements_spec.md
│   ├── software_design_specification.md
│   ├── risk_management_report.md
│   ├── hazard_log.md
│   ├── test_record.md
│   ├── clinical_risk_management_plan.md
│   ├── cyber_security.md
│   └── ...
├── Dockerfile             # Pandoc rendering container
├── docker-compose.yml     # Orchestrates the doc build
├── pandoc_pdf.yml         # PDF rendering settings
├── pandoc_docx.yml        # DOCX rendering settings
└── template.tex           # LaTeX template for PDF output
```

> **Why YAML data files?** Keeping structured information (requirements, risks, test results) in `.yml` files means they can be version-controlled, diffed, and injected into multiple documents — avoiding copy-paste errors across compliance artefacts.

See [Documentation & Regulatory Files](Documentation-and-Regulatory-Files) for a full description of each document.

---

## `assets/`

Static images used in the repository README and this wiki. Not part of the deployed artefact.

---

*Next: [How to Use as a Template](How-to-Use-as-a-Template)*
