# Documentation & Regulatory Files

This page explains the `documentation/` folder — what documents it contains, why they exist, and how to maintain them.


---

## Document Index

### Design & Planning

| Document | File | Purpose |
|----------|------|---------|
| Software Plan | `software_plan.md` | Overall plan for the software development lifecycle |
| Design Plan | `design_plan.md` | Design approach, architecture decisions, constraints |
| Software Description | `software_description.md` | Plain-language description of what the software does |
| Software Requirements Specification | `software_requirements_spec.md` | Functional and non-functional requirements |
| Software Design Specification | `software_design_specification.md` | How requirements are implemented in the architecture |

### Risk Management

| Document | File | Purpose |
|----------|------|---------|
| Risk Management Report | `risk_management_report.md` | Summary of risk management activities and outcomes |
| Hazard Log | `hazard_log.md` | Full log of identified hazards, controls, and residual risk |
| Clinical Risk Management Plan | `clinical_risk_management_plan.md` | DCB0129-aligned plan for managing clinical risks |

### Testing & Verification

| Document | File | Purpose |
|----------|------|---------|
| Verification & Validation Plan | `verification-and-validation-plan.md` | What will be tested, how, and by whom |
| Test Record | `test_record.md` | Evidence of completed testing |

### Release & Maintenance

| Document | File | Purpose |
|----------|------|---------|
| Software Development & Maintenance Record | `software_development_and_maintenance_record.md` | Log of development activities |
| Software Release Activity Record | `software_release_activity_record.md` | Record of each software release |
| Revision Level History | `revision_level_history.md` | Version history of all documentation |
| Unresolved Anomalies | `unresolved_anomalies.md` | Known issues deferred to future releases |

### Security

| Document | File | Purpose |
|----------|------|---------|
| Cyber Security | `cyber_security.md` | Assessment of cybersecurity risks and controls |

---

## YAML Data Files

These are the files you edit most frequently. They feed structured data into the documents above.

| File | Contains |
|------|---------|
| `requirements.yml` | Software functional and non-functional requirements, each with a unique ID |
| `risk.yml` | Risk register: hazard description, likelihood, severity, controls, residual risk |
| `manual_tests.yml` | Manual test cases with pass/fail results |
| `unit_test_record.yml` | Records of automated unit test runs |
| `integration_test_record.yml` | Records of integration test runs |
| `soup.yml` | Software of Unknown Provenance — all third-party dependencies |
| `versions.yml` | Software version history |
| `people.yml` | Team members, roles, and responsibilities |
| `device.yml` | Device classification, intended use, intended user, clinical setting |
| `definitions.yml` | Glossary of terms used across documents |
| `workflow.yml` | Description of the clinical workflow the software sits within |
| `history.yml` | Revision history of the documentation set itself |
| `training_data.yml` | Description of training dataset provenance, size, and characteristics |

---

## Maintaining the Hazard Log

The hazard log (`hazard_log.xlsm`) is also provided as Excel file for teams who prefer a spreadsheet-based workflow. The YAML version (`risk.yml`) is the source of truth for document generation — keep them in sync.

---

## SOUP (Software of Unknown Provenance)

IEC 62304 requires you to document all third-party software components (libraries, frameworks) used in your project. After updating `requirements.txt`, regenerate your SOUP list:

```bash
pip freeze > soup_list.txt
```

Then update `documentation/data/soup.yml` with any new entries, including the library name, version, and intended use.

---

*Next: [Contributing Guidelines](Contributing-Guidelines)*
