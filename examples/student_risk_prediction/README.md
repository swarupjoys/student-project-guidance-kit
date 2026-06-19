# Student Risk Prediction Using Attendance and Internal Marks

This example shows how a student team can convert a common project idea into a clearer, more useful, and better documented project direction.

---

## Weak Title

> Student Performance Prediction System

## Improved Title

> Early Student Academic Risk Prediction Using Attendance and Internal Assessment Indicators

---

## Problem Statement

Academic mentors may identify at-risk students only after final exam results or repeated poor performance. Attendance, internal marks, assignments, and previous performance may provide early warning signals. The proposed project will classify students into risk levels and support mentors in taking early academic intervention.

---

## Users / Stakeholders

- Students
- Faculty mentors
- Class in-charges
- Academic coordinators
- Parents/guardians, where institutionally appropriate

---

## Evidence That Can Be Collected

- Attendance records
- Internal assessment marks
- Assignment submission records
- Previous semester performance
- Mentor feedback
- Anonymized sample academic data

---

## Objectives

1. To identify academic indicators that may signal student risk.
2. To preprocess attendance and internal assessment data.
3. To train baseline and ML models for risk classification.
4. To evaluate model performance using suitable metrics.
5. To design a mentor-facing dashboard for early intervention support.

---

## Dataset / Data Source

Possible data sources include anonymized attendance, internal marks, assignment completion, and previous result records. Privacy is important. Student names, roll numbers, and sensitive personal information should be anonymized before public documentation.

---

## Methodology / Workflow

```text
Academic Records → Anonymization → Data Cleaning → Feature Engineering → Risk Classification Model → Evaluation → Mentor Dashboard
```

---

## Suggested Tools

- Python (data analysis and ML)
- pandas (data cleaning)
- scikit-learn (classification models)
- Streamlit (mentor dashboard)
- SQLite/CSV (sample storage)
- GitHub (documentation and code)

---

## Architecture Idea

Academic records are anonymized and processed into useful features. A classification model predicts risk levels such as low, medium, or high. The dashboard shows risk category, contributing indicators, and suggested mentor follow-up actions.

---

## Expected Output

A mentor dashboard showing student risk categories, key indicators, and intervention notes. The output should support academic care, not punishment.

---

## Feasibility Risks

- Student data is sensitive and requires permission.
- Labels for risk may be subjective.
- Small datasets may reduce reliability.
- Bias may occur if data reflects unequal opportunities.
- Predictions should not replace human mentor judgment.

---

## Possible Novelty / Value Addition

Many systems focus only on marks or final result prediction. This project adds an early-warning workflow using attendance and internal assessment indicators with a mentor-facing intervention view. The value is early support rather than only final performance prediction.

---

## GitHub README Sample

```markdown
# Early Student Academic Risk Prediction Using Attendance and Internal Assessment Indicators

## Purpose
This project aims to address the problem described in the problem statement by building a practical, feasible, and well-documented solution.

## Problem
Academic mentors may identify at-risk students only after final exam results or repeated poor performance. Attendance, internal marks, assignments, and previous performance may provide early warning signals. The proposed project will classify students into risk levels and support mentors in taking early academic intervention.

## Objectives
1. To identify academic indicators that may signal student risk.
2. To preprocess attendance and internal assessment data.
3. To train baseline and ML models for risk classification.
4. To evaluate model performance using suitable metrics.
5. To design a mentor-facing dashboard for early intervention support.

## Methodology
Academic Records → Anonymization → Data Cleaning → Feature Engineering → Risk Classification Model → Evaluation → Mentor Dashboard

## Tools
Python (data analysis and ML), pandas (data cleaning), scikit-learn (classification models), Streamlit (mentor dashboard), SQLite/CSV (sample storage)

## Expected Output
A mentor dashboard showing student risk categories, key indicators, and intervention notes. The output should support academic care, not punishment.

## Current Status
- [ ] Problem statement completed
- [ ] Literature review started
- [ ] Dataset/data source identified
- [ ] Methodology prepared
- [ ] Prototype started
- [ ] Evaluation completed

## Limitations
The project depends on data quality, permission, available time, and testing conditions.

## Future Scope
The project can be improved with better data, advanced evaluation, user feedback, and deployment.
```
