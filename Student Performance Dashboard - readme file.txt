Student Performance Dashboard – Academic & Behavioral Insights

An interactive Power BI report designed to track student academic performance, attendance rates, and behavioral patterns across classes, sections, subjects, and terms.

1. Data Sources & Star Schema Model

The report uses four CSV datasets modeled into a star schema centered around Students:

Students (Dimension Table): Core student details (StudentID, Name, Class, Section, Gender).

Scores (Fact Table): Assessment and exam records (StudentID, Subject, Term, ExamType, Score, MaxScore).

Attendance (Fact Table): Daily or session attendance records (StudentID, Date, Status, Reason).

Behavior (Fact Table): Behavioral logs (StudentID, Date, BehaviorType, Notes).

Relationships & Data Prep

Relationships: One-to-many (1 to *) relationships from Students[StudentID] to Scores[StudentID], Attendance[StudentID], and Behavior[StudentID].

Data Cleaning: Promoted headers, assigned appropriate data types (Text, Date, Whole Number), and set summarization on Class to Don't summarize.

Visibility: Unhide Behavior[Notes] in Model View if you include behavioral notes in tooltips or drillthrough views.

2. DAX Measures (_Measures Table)

All measures are organized inside a dedicated _Measures table for clean model navigation:

% Score = DIVIDE(SUM(Scores[Score]), SUM(Scores[MaxScore]), 0)


Formatted as Percentage (%).

Average Score per Subject = AVERAGE(Scores[Score])


Attendance % = 
DIVIDE(
    CALCULATE(COUNT(Attendance[Status]), Attendance[Status] = "Present"),
    COUNT(Attendance[Status]),
    0
)


Formatted as Percentage (%).

Behavior Count per Type = COUNT(Behavior[BehaviorType])


Performance Category = 
VAR AvgPct = [% Score]
RETURN
IF(
    ISBLANK(AvgPct),
    "N/A",
    IF(
        AvgPct >= 0.80,
        "High",
        IF(AvgPct >= 0.40, "Medium", "Low")
    )
)


3. Report Layout & Visuals

Slicers

Class (Students[Class])

Section (Students[Section])

Subject (Scores[Subject])

Term (Scores[Term])

Top KPI Cards

Total Students: Distinct count of Students[StudentID] (set display units to None so exact counts such as 1000 display instead of 1K).

Average Attendance: Displays [Attendance %] formatted as a percentage.

Avg Score: Displays [% Score] (or [Average Score per Subject]).

Analytical Charts & Table

Average Score by Subject: Clustered column/bar chart showing [Average Score per Subject] across Scores[Subject] (optionally split by Students[Class]).

Performance Trend by Term: Line chart tracking [% Score] or [Average Score per Subject] across Scores[Term].

Behavior Types Distribution: Donut chart showing [Behavior Count per Type] grouped by Behavior[BehaviorType].

Student Performance Table: Table visual combining student details with [% Score], [Attendance %], [Behavior Count per Type], and [Performance Category].

4. How to Use the Dashboard

Open the .pbix file in Power BI Desktop.

Use the Class, Section, Subject, and Term slicers to filter KPIs, charts, and student records dynamically.

Click any bar, line point, or donut slice to cross-filter related visuals across the canvas.