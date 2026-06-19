# 06. Architecture, UI, and Expected Output

A project should show how it works and what the user or stakeholder will finally see.

---

## 1. Simple Explanation

Architecture explains the major parts of the project and how they connect.

Expected output explains what the project will produce.

The output does not always have to be a mobile app or website. It may be:

- Dashboard
- Alert
- Report
- Chatbot response
- API response
- Prediction screen
- Simulation result
- Sensor notification
- Model comparison table
- Prototype screenshot
- Data visualization

---

## 2. Why It Matters

Architecture and output planning help students:

- Communicate the system clearly
- Avoid random coding
- Connect methodology to implementation
- Prepare diagrams for reports and presentations
- Show practical usefulness
- Plan UI only where it is needed

---

## 3. Architecture Diagram Checklist

A good diagram should show:

- Users or input sources
- Major components
- Processing steps
- Database/storage/documents/sensors, if relevant
- Model or core logic, if relevant
- Outputs
- Clearly labelled arrows
- External APIs or services, if relevant

---

## 4. Suitable Diagram Types

Choose based on project type:

| Project Type | Suitable Diagram |
|---|---|
| ML project | ML pipeline |
| Web application | System architecture diagram |
| IoT project | Sensor-to-alert workflow |
| LLM/RAG chatbot | Document retrieval workflow |
| General software | User flow or data-flow diagram |
| Data engineering | ETL pipeline |
| CV project | Image/video processing pipeline |

---

## 5. Weak vs Improved Architecture

### Weak

```text
Frontend → Backend → Database
```

This is too generic.

### Improved

```text
Student attendance records → Data cleaning → Risk prediction model → Risk category output → Mentor dashboard → Intervention note
```

This shows project-specific flow.

---

## 6. Expected UI or Output Planning

Ask:

1. Who will use the output?
2. What input will they provide?
3. What output will they receive?
4. What decision or benefit does the output support?
5. Is a full UI necessary, or is a dashboard/report/API enough?

---

## 7. UI / Output Table

| User / Stakeholder | Input Given | Expected Output | Decision or Benefit |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

---

## 8. Cross-Domain Output Examples

| Project | Expected Output |
|---|---|
| Food waste forecasting | Dashboard showing predicted quantity and confidence |
| Student risk prediction | Risk category dashboard for mentors |
| Policy chatbot | Answer with source document reference |
| IoT water leakage | Mobile/email/dashboard alert |
| CV attendance | Attendance log with verification status |
| Web service | Form submission status, report, notification |
| Data analytics | Visual report with trends and recommendations |

---

## 9. Step-by-Step Instructions

1. Review your methodology.
2. Identify major components.
3. Draw an arrow-based workflow first.
4. Convert it into a clean diagram.
5. Label arrows clearly.
6. Decide final output format.
7. Sketch 3–5 UI screens only if needed.
8. Prepare sample output.
9. Write a short paragraph explaining the diagram.
10. Check whether the diagram matches the actual project.

---

## 10. Student Deliverables

Prepare:

- Architecture/workflow diagram
- Short architecture explanation paragraph
- Expected UI/output table
- Sample output, wireframe, dashboard sketch, chatbot sample, API sample, or alert mockup
- Optional: Mermaid diagram or Figma design

---

## 11. Common Mistakes to Avoid

- Drawing only generic frontend-backend-database.
- Leaving arrows unlabeled.
- Adding too many decorative boxes.
- Copying complex diagrams from the internet.
- Creating UI screens that do not match the workflow.
- Spending all time on login pages.
- Forcing a mobile app when a report or dashboard is enough.
- Treating Figma design as the complete project.

---

## 12. Mini Checklist

- [ ] The diagram matches the methodology.
- [ ] Major components are shown.
- [ ] Inputs and outputs are clear.
- [ ] Arrows are labelled.
- [ ] The output format suits the project.
- [ ] UI is not unnecessarily forced.
- [ ] The diagram can be explained in simple words.
