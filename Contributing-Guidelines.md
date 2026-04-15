# Contributing Guidelines

This page explains how to contribute improvements back to the project template itself, so the whole team benefits from lessons learned in individual projects.

---

## What Counts as a Template Improvement?

Good candidates for contributing back include:

- A reusable utility or base class added to `shared/` that other projects would benefit from
- A new or improved document template in `documentation/`
- A fix to the documentation build pipeline
- A clarification or correction to this wiki

Changes that are **specific to your project** (your model architecture, your dataset, your clinical task) should stay in your project's own repository.

---

## Contribution Workflow

The template follows a standard GitHub flow:

### 1. Create a Branch

```bash
git checkout TemplateV2
git pull origin TemplateV2
git checkout -b your-initials/short-description
# e.g. ks/add-datamodule-base-class
```

### 2. Make Your Changes

Keep changes focused. One logical improvement per pull request makes review faster and the git history cleaner.

### 3. Test Your Changes

If you've changed any Python code:

```bash
cd Project
python -m pytest tests/ -v
```

If you've changed the documentation build:

```bash
cd documentation
docker-compose up
```

Check the output PDFs render correctly before submitting.

### 4. Open a Pull Request

Push your branch and open a PR against `main`. 

### 5. Review

All PRs require at least **one reviewer** from the Clinical Scientific Computing team. 

---

## Updating This Wiki

The wiki lives in the `project-template.wiki` repository (a separate Git repo linked to the main repo on GitHub). To edit it:

```bash
git clone https://github.com/GSTT_CSC/project-template.wiki.git
cd project-template.wiki
# Edit or add .md files
git add .
git commit -m "Update: describe your change"
git push
```


## Reporting Issues

If you spot a bug in the template or something in the documentation that's wrong or unclear, open a GitHub Issue on the template repository with:

- A clear title
- What you expected vs. what you found
- Steps to reproduce (for code bugs)

---

## Questions?

Reach out to the Clinical Scientific Computing team at gstt.cscteam@nhs.net or teams for internal members . New starters are especially encouraged to ask questions, if something is unclear to you, it's probably unclear to others too and worth fixing in the wiki.

---

*You've reached the end of the wiki. Return to [Home](Home).*
