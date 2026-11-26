# ByNoa: Information System for a Beauty Clinic
## Systems Analysis, Design and C# Implementation

### Project Overview
A full information-systems project for a small beauty clinic: from analyzing how the business works today, through designing the new system, to building a working desktop application connected to a SQL Server database.

### What We Did
* **As-Is analysis:** Mapped the existing workflow of appointments, customers, treatments and payments, and identified bottlenecks and manual work.
* **To-Be design:** Defined requirements and designed the new process with BPMN diagrams and Use Case modeling (Visual Paradigm).
* **Database:** Designed and built the relational database in SQL Server, including sample data (`database/ByNoa_Database.sql`).
* **Application:** Developed a C# Windows Forms application with login, appointment scheduling, customer cards, client history, financial transactions and file attachments, reading and writing data to the database.

### Repository Structure
```
docs/       System analysis and system design reports (Hebrew, PDF)
diagrams/   BPMN and Use Case diagrams (Visual Paradigm .vpp)
database/   SQL script: schema and sample data
src/        C# Windows Forms source code (Visual Studio project)
```

### Tech Stack
C#, .NET Framework (Windows Forms), SQL Server, Visual Paradigm (BPMN, Use Cases)

### How to Run
1. Run `database/ByNoa_Database.sql` on a SQL Server instance.
2. Update the connection string in `src/ByNoa/App.config`.
3. Open `src/ByNoa/ByNoa.csproj` in Visual Studio and run.

*Course project ("Information Systems Analysis & Design", grade 100/100), built as part of a team. Sample data in the database is fictitious.*
