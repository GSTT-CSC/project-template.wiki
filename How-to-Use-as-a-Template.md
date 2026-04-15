# How to Use as a Template

This page explains how to take this template and turn it into a new project for your specific clinical AI task.

---

## Overview

The template is designed to be copied, not forked. Each new project should start as a fresh copy of this repository so it can evolve independently while retaining the same structural conventions.

---

## Step 1: Create a New Repository from the Template

On GitHub, use the **"Use this template"** button on the repository homepage to create a new repository in the organisation. Give it a clear name reflecting the clinical task, e.g.:

```
gstt-pe-classifier
gstt-prostate-segmentation
gstt-i131-discharge-predictor
```

Alternatively, clone and re-initialise locally:

```bash
git clone https://github.com/YOUR_ORG/project-template.git my-new-project
cd my-new-project
rm -rf .git
git init
git remote add origin https://github.com/YOUR_ORG/my-new-project.git
git add .
git commit -m "Initial commit from project template"
git push -u origin main
```

---

## Step 2: Rename the Task Folder

`Classifier_2D` is the example task. Rename it to reflect your actual task:

Update any internal references to `Classifier_2D` in imports, and the `Dockerfile`.

---

## Step 3: Update Configuration Files

Edit `Project/MyTaskName/config/train.cfg` with your project-specific settings:

---

## Step 4: Implement Your DataLoader

Edit `Project/MyTaskName/src/data_module.py`. 

Replace the placeholder logic with your dataset's specifics. Keep the interface (the `setup()` and `get_dataloader()` methods) intact so `train.py` doesn't need to change.

---

## Step 5: Implement Your Network

Edit `Project/MyTaskName/src/Network.py`. Define your model architecture here. The training script calls `Network(config)` and expects a standard PyTorch `nn.Module`.

---

## Step 6: Add Your Transforms

Place preprocessing and augmentation logic in `Project/MyTaskName/src/transforms/`. Keeping transforms separate makes them easy to unit-test and reuse between the training task and the inference `app/`.

---

## Step 7: Populate the Documentation

Fill in the YAML data files under `documentation/data/` with your project's specifics. It is recommended to fill documentation from the start, alternatively to save time it can be completed once the proposal gets converted to a project. 

The Markdown files in `documentation/documents/` will auto-populate from these YAML files when the documentation is built.

---

## Step 8: Update the README

Edit the root `README.md` to describe your specific project. At minimum update:
- Project title and description
- Clinical context and intended use
- Data requirements and access instructions
- Any project-specific setup steps

---

## Checklist

Before your first commit on a new project, confirm:

- [ ] Repository created from template
- [ ] Task folder renamed from `Classifier_2D`
- [ ] `config/train.cfg` updated with real paths and parameters
- [ ] `Dataloader.py` implemented for your dataset
- [ ] `Network.py` contains your model or a placeholder
- [ ] `documentation/data/device.yml` filled in with intended use
- [ ] `documentation/data/people.yml` updated with team members
- [ ] Root `README.md` updated
- [ ] Initial commit pushed to new repository

---

*Next: [MLOps & Training Workflow](MLOps-and-Training-Workflow)*
