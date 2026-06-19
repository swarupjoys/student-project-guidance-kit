# 05. Dataset and Tools Selection

Data and tools should be selected based on the problem and methodology, not for decoration.

---

## 1. Simple Explanation

Not every project needs a Kaggle dataset.

Depending on the project, data may come from:

- Public dataset
- Local records
- API
- Sensor readings
- Approved documents
- User input
- Images or videos
- Database transactions
- Manual observations
- Simulation data

For some software projects, the “data source” may be database entities, user inputs, or API responses rather than a formal ML dataset.

---

## 2. Why It Matters

Poor data planning can stop the entire project.

Students should check:

- Is the required data available?
- Is permission needed?
- Are there privacy issues?
- Are labels available?
- Is the data relevant?
- Is the data enough for the method?
- Is there a backup source?
- Can the team process it within the available time?

---

## 3. Dataset / Data Source Planning

Use this table:

| Item | Details |
|---|---|
| Data needed |  |
| Source |  |
| Type of data |  |
| Important fields / inputs |  |
| Expected output or target |  |
| Permission required |  |
| Possible limitations |  |
| Privacy or bias concerns |  |
| Backup source |  |

---

## 4. Cross-Domain Examples

| Project Direction | Possible Data Source |
|---|---|
| Hostel demand forecasting | Attendance, holiday, menu, and food consumption records |
| Student risk prediction | Attendance, internal marks, assignment records, previous results |
| Sign-language recognition | Labelled gesture images or videos |
| IoT water leakage alert | Sensor readings collected from test setup |
| College policy chatbot | Approved circulars, handbooks, regulations, notices |
| Emergency response system | Request category, priority, location, response status |
| CV attendance system | Authorized student images, ID records, attendance logs |

---

## 5. Tool Selection Principle

Choose the smallest suitable stack.

Every tool should have a clear job.

Weak:

> We will use Python, Java, React, Angular, Node, Firebase, MongoDB, TensorFlow, OpenCV, AWS, Docker, and Blockchain.

Improved:

> Python will be used for data preprocessing and model training. scikit-learn will be used for baseline ML models. Streamlit will be used for a simple dashboard. GitHub will be used for version control.

---

## 6. Starter Tool Suggestions

| Project Need | Possible Tool |
|---|---|
| Basic data analysis | Python, pandas |
| Classical ML baseline | scikit-learn |
| Deep learning | PyTorch or TensorFlow |
| Computer vision | OpenCV, PyTorch, TensorFlow |
| Dashboard | Streamlit |
| Backend service | FastAPI, Flask, Node.js |
| Frontend | HTML/CSS/JS, React, or another suitable framework |
| Database | SQLite, PostgreSQL, MongoDB, Firebase |
| UI wireframe | Figma |
| IoT prototyping | Arduino, ESP32, Raspberry Pi |
| Version control | GitHub |
| Task tracking | Trello, GitHub Projects |

---

## 7. Tools and Technology Stack Table

| Tool / Technology | Purpose in Our Project | Why We Selected It | Alternative, If Needed |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

---

## 8. Step-by-Step Instructions

1. List what your project needs to do.
2. Identify data/data-source requirements.
3. Check data availability and permission.
4. Select tools for each task.
5. Remove tools that have no clear purpose.
6. Add one backup tool where needed.
7. Confirm that at least one team member can learn/use each tool.
8. Document the final stack.

---

## 9. Student Deliverables

Prepare:

- Dataset/data-source note
- Data field list
- Permission/privacy note
- Backup data plan
- Tools and technology stack table
- Short explanation of why each tool is used

---

## 10. Common Mistakes to Avoid

- Writing “dataset will be found later.”
- Using an unrelated dataset because it is easy to download.
- Ignoring data privacy.
- Uploading private data to GitHub.
- Choosing tools nobody in the team can use.
- Adding too many technologies.
- Finalizing tools before finalizing workflow.
- Using paid APIs without checking cost.

---

## 11. Mini Checklist

- [ ] We know what data is needed.
- [ ] We identified a realistic data source.
- [ ] We checked permissions and privacy.
- [ ] We know important fields/inputs.
- [ ] We have a backup plan.
- [ ] Every tool has a clear purpose.
- [ ] Our stack is not unnecessarily heavy.
- [ ] The team can realistically use the selected tools.
