# 🎓 Student Performance Analyzer

An interactive **Streamlit** web application for evaluating student academic performance using **Python**, **Pandas**, and **Matplotlib**. Enter student details, subject marks, attendance, assessment scores, study habits, and background context to compute a weighted overall score, assign a letter grade, generate personalized improvement suggestions, and visualize subject-wise marks.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Scoring & Grading Logic](#scoring--grading-logic)
- [Personalized Suggestions Engine](#personalized-suggestions-engine)
- [Sample Dataset (`students.csv`)](#sample-dataset-studentscsv)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Possible Enhancements](#possible-enhancements)

---

## Overview

**Student-performance-Analyzer** combines academic metrics with behavioral and attendance inputs inside an intuitive Streamlit dashboard. When a user clicks **Analyze Performance**, the app computes subject averages, assessment averages, attendance percentage, a weighted overall score, and a grade—paired with tailored feedback and a Matplotlib bar chart.

## Features

- **Student Profile Input:** Captures Student ID, Name, Gender, Age (`5`–`25`), Class (`8`–`12`), and Section.
- **Academic Scores (0–100):** Math, Science, English, Social Studies, and Computer.
- **Attendance Calculator:** Computes attendance percentage automatically from Total Working Days (`1`–`300`) and Days Present (`0`–`300`).
- **Assessment Tracking (0–100):** Assignment, Quiz, Mid Exam, and Final Exam scores.
- **Behavior & Study Habits:** Study Hours per Day (`0`–`10`), Participation Level (`Low` / `Medium` / `High`), Discipline Rating (`1`–`10`), and Extra-Curricular Activity (`Yes` / `No`).
- **Background Context Inputs:** Parent Education (`School` / `Graduate` / `Postgraduate`), Internet Access (`Yes` / `No`), and Family Income (`Low` / `Medium` / `High`).
- **Actionable Feedback:** Produces targeted study/attendance/engagement suggestions—or congratulates high performers.
- **Subject-wise Bar Chart:** Renders a Matplotlib bar chart comparing scores across all five subjects.

## Scoring & Grading Logic

### Weighted Overall Score

```python
avg_marks = (math + science + english + social + computer) / 5
assessment_avg = (assignment + quiz + mid_exam + final_exam) / 4
attendance = (present_days / total_days) * 100 if total_days > 0 else 0

overall_score = (avg_marks * 0.6) + (assessment_avg * 0.3) + (attendance * 0.1)
```

| Component | Weight |
| --- | :---: |
| Subject Marks Average | **60%** |
| Assessments Average | **30%** |
| Attendance Percentage | **10%** |

### Grade Thresholds

| Overall Score | Assigned Grade |
| :---: | :---: |
| `>= 90` | **A+** |
| `>= 75` | **A** |
| `>= 60` | **B** |
| `>= 50` | **C** |
| `< 50` | **Fail** |

## Personalized Suggestions Engine

When triggered, the app checks the following rules:

| Condition | Suggestion Displayed |
| --- | --- |
| `study_hours < 2` | `"Increase study hours 📚"` |
| `attendance < 75` | `"Improve attendance 📅"` |
| `participation == "Low"` | `"Participate more in class 🙋‍♂️"` |
| `discipline < 5` | `"Maintain better discipline ⚠️"` |
| *None triggered* | `"Excellent performance! 🎉"` |

## Sample Dataset (`students.csv`)

The repository also includes `students.csv` containing **15 sample student records** across Classes `10`, `11`, and `12` (`Sections A, B, E`) with columns:

`Name`, `Class`, `Section`, `Math`, `Science`, `English`, `Social`, `Computer`, `Days_Present`, `Total Days`, `Assignment`, `Quiz`, `Mid Exam`, `Final Exam`, `Study Hours`, `Participation Level`.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| Web App Framework | Streamlit |
| Data Library | Pandas (imported) |
| Visualization | Matplotlib (`pyplot`) |
| Sample Data | CSV (`students.csv`) |

## Project Structure

```text
Student-performance-Analyzer/
├── .gitignore      # Git ignore rules
├── README.md       # Project documentation
├── app.py          # Streamlit UI, scoring logic, suggestions, and bar chart
└── students.csv    # Sample dataset of 15 student records
```

## Prerequisites

- Python 3.8+
- `streamlit`, `pandas`, and `matplotlib`

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/thippireddysamyukta/Student-performance-Analyzer.git
   cd Student-performance-Analyzer
   ```

2. **(Optional) Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install streamlit pandas matplotlib
   ```

## Usage

Launch the Streamlit app:

```bash
streamlit run app.py
```

1. Open the local URL shown in the terminal (typically `http://localhost:8501`).
2. Fill in the student's details, academic scores, attendance, assessments, behavior, and background sections.
3. Click **Analyze Performance** to view the calculated score, grade, personalized suggestions, and subject-wise chart.

*(Note: A `requirements.txt` file is not included in the repository—install `streamlit`, `pandas`, and `matplotlib` directly via `pip`.)*

## Possible Enhancements

- Load and analyze `students.csv` directly in a batch dashboard view inside Streamlit.
- Add export functionality to download individual student reports as PDF or CSV.
- Add class/section comparison charts and correlation plots (e.g., study hours vs. overall score).
- Display a warning if `present_days` exceeds `total_days`.
