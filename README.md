<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Student%20Performance%20Analysis&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="Student Performance Analysis"/>

<img src="https://readme-typing-svg.demolab.com?font=Poppins&size=22&color=0B63CE&center=true&vCenter=true&width=700&lines=1%2C000%20Students%20in%20one%20dashboard;30%2C000%20score%20records%20analysed;Marks%2C%20Attendance%20and%20Behavior" width="100%" alt="Analysing marks, attendance and behavior of 1,000 students"/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2A900?style=for-the-badge&logo=powerbi&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-E5397F?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-7B4FE0?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-1D8F4E?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-00A3A3?style=for-the-badge)
![Data Cleaning](https://img.shields.io/badge/Data%20Cleaning-F26B38?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Dashboard-0B63CE?style=for-the-badge)
![Status-Completed](https://img.shields.io/badge/Status-Completed-2EB82E?style=for-the-badge)

</div>

---

## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Contents&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="Contents"/>
[1. Overview](#1) · [2. Dataset](#2) · [3. Transform Data](#3) · [4. Data Modeling](#4) · [5. DAX](#5) · [6. Dashboard Pages](#6) · [7. Output and Insights](#7) · [8. How to Run](#8)

---
<a id="1"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=1.%20Overview&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="1. Overview"/>
**Problem:** Marks, attendance and behavior are kept in separate files, so it is hard to find students who need help.

**Solution:** One interactive Power BI report that connects all of them.

**Objectives**
- Compare average scores by subject, class and term.
- Track the attendance percentage.
- Group scores into High, Medium and Low.
- Study behavior types and view student-wise details.

**Tools:** Power BI Desktop · Power Query · DAX · Excel
 

---
<a id="2"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=2.%20Dataset&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="2. Dataset"/>
| Table | Rows | Main columns |
|---|---:|---|
| Students | 1,000 | StudentID, Name, Gender, Class, Section |
| Scores | 30,000 | Subject, ExamType, Score, MaxScore, Term |
| Attendance | 1,00,000 | Date, Status, Reason |
| Behavior | 6,500 | Date, BehaviorType, Notes |


### 📖 Data Dictionary
| Column | Meaning |
|---|---|
| StudentID | Unique student ID that connects all tables |
| Name, Gender | Student details |
| Class, Section | Class 1 to 12, Section A, B, C |
| Subject | English, Geography, History, Math, Science |
| ExamType | Unit Test, Mid Term, Final Exam |
| Score, MaxScore | Marks obtained and maximum marks |
| Term | Term 1, 2, 3 |
| Performance Category | High, Medium, Low |
| Status, Reason | Present or Absent, and the reason text |
| BehaviorType, Notes | Kind of behavior and remark |

---
<a id="3"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=3.%20Data%20Transformation%20%28Power%20Query%29&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="3. Data Transformation (Power Query)"/>
Before making visuals, the data of all four tables was cleaned in **Transform Data** (Power Query Editor).

### 🔄 ETL Flow
```mermaid
flowchart LR
    A[Excel files] --> B[Promote headers] --> C[Set data types] --> D[Trim and Clean] --> E[Restore types] --> F[Load to model]
```

### ⚙️ Common Steps
| Step | What it does | Why it is needed |
|---|---|---|
| Source and Navigation | Connects to the Excel file and picks the sheet | Brings in the raw data |
| Promoted Headers | Uses the first row as column names | Gives proper column names |
| Changed Type | Sets text, number and date types | Needed for correct calculations |
| Trimmed Text | Removes leading and trailing spaces | Avoids duplicate-looking values |
| Cleaned Text | Removes non-printable characters | Keeps text clean |
| Changed Type again | Converts number and date columns back | Trim and Clean work on text |

### 📋 Table-wise Transformation
| Table | Columns and types | Special handling |
|---|---|---|
| Students | StudentID, Name, Gender, Section (Text); Class (Whole Number) | Class converted back to number after cleaning |
| Scores | StudentID, Subject, ExamType, Term (Text); Score, MaxScore (Whole Number) | Marks converted back to numbers for averages |
| Attendance | StudentID, Status, Reason (Text); Date (Date) | Date set with en-GB locale; blank and null Reason replaced |
| Behavior | StudentID, BehaviorType, Notes (Text); Date (Date) | Date set with en-GB locale |

### 💻 Sample M Code
```powerquery
#"Replaced Value" = Table.ReplaceValue(#"Changed Type with Locale",
    "", "NOT APPLICABLE", Replacer.ReplaceValue, {"Reason"}),
#"Replaced Value1" = Table.ReplaceValue(#"Replaced Value",
    null, "Not Applicable", Replacer.ReplaceValue, {"Reason"})
```

<p align="center">
  <img src="images/power_query.png" alt="Power Query Editor screenshot" width="90%"/>
</p>

---
<a id="4"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=4.%20Data%20Modeling&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="4. Data Modeling"/>
Data modeling means connecting the tables so that one filter can work across all of them. This model follows a **star-style design**.

### ⭐ Table Roles
| Table | Type | Grain (one row means) |
|---|---|---|
| Students | Dimension | One student |
| Scores | Fact | One exam score record |
| Attendance | Fact | One attendance record of a student |
| Behavior | Fact | One behavior record |

### 🧩 Relationships
| From (Many) | To (One) | Key | Cardinality | Filter Direction | Active |
|---|---|---|---|---|---|
| Scores | Students | StudentID | Many to One | Single | Yes |
| Attendance | Students | StudentID | Many to One | Single | Yes |
| Behavior | Students | StudentID | Many to One | Single | Yes |

```mermaid
erDiagram
    STUDENTS ||--o{ SCORES : StudentID
    STUDENTS ||--o{ ATTENDANCE : StudentID
    STUDENTS ||--o{ BEHAVIOR : StudentID
    STUDENTS {
        text StudentID
        text Name
        text Gender
        int Class
        text Section
    }
    SCORES {
        text StudentID
        text Subject
        text ExamType
        int Score
        int MaxScore
        text Term
    }
    ATTENDANCE {
        text StudentID
        date Date
        text Status
        text Reason
    }
    BEHAVIOR {
        text StudentID
        date Date
        text BehaviorType
        text Notes
    }
```

### 🔍 How the Filters Work
- Selecting a **Class** or **Section** filters scores, attendance and behavior together.
- Filters flow from the one side (Students) to the many side.
- **Subject** and **Term** belong to Scores, so they do not filter Attendance or Behavior.
- Power BI auto date tables are linked to the Date columns of Attendance and Behavior.

<p align="center">
  <img src="images/data_model.png" alt="Model view screenshot" width="90%"/>
</p>

---
<a id="5"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=5.%20DAX%20Measures&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="5. DAX Measures"/>

```DAX
Total Students = DISTINCTCOUNT('Students csv'[StudentID])

Average Score per Subject = AVERAGE('Scores csv'[Score])

% Score = DIVIDE(SUM('Scores csv'[Score]), SUM('Scores csv'[MaxScore]), 0)

Attendance % =
DIVIDE(
    CALCULATE(COUNTROWS('Attendance csv'), 'Attendance csv'[Status] = "Present"),
    COUNTROWS('Attendance csv'),
    0
)

Behavior Count per Type = COUNTROWS('Behavior csv')
```

**Calculated column**

```DAX
Performance Category =
VAR ScorePercent = DIVIDE('Scores csv'[Score], 'Scores csv'[MaxScore], 0)
RETURN
    SWITCH(TRUE(),
        ScorePercent >= 0.8, "High",
        ScorePercent >= 0.4, "Medium",
        "Low")
```

### 📝 Measure Explanation
| Measure / Column | Explanation |
|---|---|
| Total Students | Counts each student only once |
| Average Score per Subject | Average marks in the current filter |
| % Score | Total marks obtained divided by total maximum marks |
| Attendance % | Present records divided by all records |
| Behavior Count per Type | Number of behavior records |
| Performance Category | High if 80% or more, Medium if 40% or more, otherwise Low |

---
<a id="6"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=6.%20Dashboard%20Pages&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="6. Dashboard Pages"/>
<img width="1800" height="2060" alt="Dashboard_Full_Page" src="https://github.com/user-attachments/assets/9ea83c4f-fc7a-42e6-8b55-8e7360f7a11e" />



### <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Home&fontSize=26&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="🏠 Home"/>
> Where do I want to go?

**Visuals:** Navigation buttons

- Attractive Home Page with heading, sidebar icons and four page cards
- Buttons for page navigation


<p align="center"><img src="images/home.png" alt="🏠 Home" width="90%"/></p>
<img width="877" height="473" alt="HOME PAGE " src="https://github.com/user-attachments/assets/752eee53-8ced-4484-80e4-2be7c6699f09" />


### <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Academic%20View&fontSize=26&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="📘 Academic View"/>
> How are students performing?

**Visuals:** 3 KPI cards, bar chart (Subject and Class), term trend, score table, behavior donut, 4 slicers

- Cards: Total Students, Attendance %, Average Score
- Average score by Subject and Class
- Slicers: Class, Section, Subject, Term

<p align="center"><img src="images/academic.png" alt="📘 Academic View" width="90%"/></p>
<img width="925" height="494" alt="ACADEMIC VIEW " src="https://github.com/user-attachments/assets/ac44d79d-1d9e-4d69-8474-4711878f4f52" />



### <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Student%20Profile&fontSize=26&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="👤 Student Profile"/>
> How is one student doing?

**Visuals:** Drill-through page with student table, score table, KPI cards and behavior donut

- Open by right-clicking a student and choosing Drill through
- Shows ID, Name, Class, Section, Gender and exam-wise scores

<p align="center"><img src="images/profile.png" alt="👤 Student Profile" width="90%"/></p>
<img width="885" height="487" alt="STUDENT PROFILE" src="https://github.com/user-attachments/assets/4bd90e36-a792-4346-85fb-ea388bbae65b" />


### <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Student%20Tooltip&fontSize=26&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="💬 Student Tooltip"/>
 
> Can I get a quick summary?

**Visuals:** Tooltip page with Total Students, Average Score and Attendance %

- 600 × 450 tooltip page shown as a quick summary
-  <img width="398" height="300" alt="TOOLTIPS " src="https://github.com/user-attachments/assets/438604dd-5536-4074-bbdb-9b00861a8afb" />


### <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=Behavioral%20View&fontSize=26&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="🧠 Behavioral View"/>
<img width="854" height="490" alt="BHEAVIRAL VIEW " src="https://github.com/user-attachments/assets/ceb0dede-5d42-4ca8-ac28-cfee35116875" />

 
> How is student behavior?

**Visuals:** 3 KPI cards, Behavior Types donut chart and Performance Trend by Term

- Five types: Disruptive, Late, Helpful, Participative, Absent without notice
- Subject and Term slicers filter only score data

<p align="center"><img src="images/behavior.png" alt="🧠 Behavioral View" width="90%"/></p>
 

### 🎯 Key KPIs
| KPI | Value | Meaning |
|---|---:|---|
| Total Students | 1,000 | Unique students |
| Attendance % | 90.05% | Share of Present records |
| Average Score | 49.87 | Average marks out of 100 |

### ✨ Interactive Features
| Feature | Use |
|---|---|
| Slicers | Filter by Class, Section, Subject and Term |
| Drill-through | Move to the Student Profile page |
| Tooltip page | See a quick KPI summary on hover |
| Page navigation | Move between pages using buttons |
| Conditional formatting | Highlight scores in the table |

---
<a id="7"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=7.%20Sample%20Output%20and%20Insights&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="7. Sample Output and Insights"/>
```text
Total Students: 1,000 | Attendance: 90.05% | Average Score: 49.87
Best Subject: Math (50.78) | Best Term: Term 3 (50.26)
Performance: High 6,147 | Medium 11,887 | Low 11,966
```
| Insight | Action |
|---|---|
| About 40% of score records are Low | Plan extra classes |
| Class 12 has the lowest average (48.93) | Review it first |
| Geography is the lowest subject (49.24) | Add practice sessions |
| Attendance is about 90% | Follow up on absentees |


### 📈 Detailed Analysis
| Math | Science | English | History | Geography |
|---:|---:|---:|---:|---:|
| 50.78 | 49.96 | 49.82 | 49.55 | 49.24 |

| Term 1 | Term 2 | Term 3 | Male | Female |
|---:|---:|---:|---:|---:|
| 49.73 | 49.62 | 50.26 | 525 | 475 |


### 🏁 Conclusion
This dashboard brings marks, attendance and behavior together in one report. Attendance is good at about 90%, but the average score of about 50 shows that academic support is needed. Teachers can use it to find students who need help and act early.

### 🔮 Future Scope
- Month-wise attendance trend
- Alerts for students with low marks and low attendance
- Scheduled refresh through Power BI Service
- Role-based access for teachers and management
- Comparison of performance across academic years

### 💬 Feedback
Suggestions to improve this dashboard are welcome. You can share which KPI, chart or filter you would like to see by opening an **Issue** in this repository. If you found the project useful, please give it a ⭐.

---
<a id="8"></a>
## <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00205A,100:2382E6&height=120&section=header&text=8.%20How%20to%20Run&fontSize=30&fontColor=ffffff&fontAlignY=35&animation=fadeIn" width="100%" alt="8. How to Run"/>
1. Open `PRACTICAL_PR_POWER_BI.pbix` in Power BI Desktop.
2. Use **Ctrl + click** on the Home page buttons.
3. Right-click a student and choose **Drill through**.
4. To refresh, update the file paths in **Data source settings**.

---

<div align="center">

### 👩‍💻 Author: **Kavita Khushalani**

![Made with Power BI](https://img.shields.io/badge/Made%20with-Power%20BI-F2A900?style=for-the-badge&logo=powerbi&logoColor=white)
![Built by](https://img.shields.io/badge/Built%20by-Kavita-E5397F?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Student%20Analysis-7B4FE0?style=for-the-badge)
![Star](https://img.shields.io/badge/Give%20a-Star%20%E2%AD%90-00A3A3?style=for-the-badge)
![Thanks](https://img.shields.io/badge/Thanks%20for-Visiting-2EB82E?style=for-the-badge)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2382E6,100:00205A&height=160&section=footer&text=Thank%20You%20%F0%9F%99%8F&fontSize=40&fontColor=ffffff&fontAlignY=70&animation=twinkling" width="100%" alt="Thank You"/>

</div>
