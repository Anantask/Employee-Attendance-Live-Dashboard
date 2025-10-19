# Employee-Attendance-Live-Dashboard
Looker Studio Dashboard for Employee Attendance System (Google Sheets + Google Forms Data Source)


#  Live Attendance System Dashboard (Looker Studio)

This is a **Live Attendance Management Dashboard** built using **Google Looker Studio (formerly Google Data Studio)**.  
It visualizes real-time attendance data collected from a **Google Form**, stored in **Google Sheets**, and modeled in Looker Studio.

---


## 🔗 Live Dashboard Link
👉 **(https://lookerstudio.google.com/reporting/46e9f9ff-33dc-4ea9-b821-35b04e8a231d/page/rnIbF)**  

---

## 🖼️ Screenshots

**Dashboard Preview**  
<img width="1039" height="776" alt="image" src="https://github.com/user-attachments/assets/99db1451-4dda-4715-8800-ede3c70d508e" />


## Project Overview

The system automates attendance tracking and performance monitoring by connecting three Google platforms:
1. **Google Form** – for employees to mark attendance.
2. **Google Sheets** – stores the live responses automatically.
3. **Looker Studio** – visualizes and analyzes attendance metrics.

---

## Objectives
- Automate employee attendance tracking.
- Visualize trends and patterns over time.
- Monitor punctuality and lateness across departments.
- Enable filtering by department and date range for analysis.

---

##  Data Modeling & Calculated Fields

| Field Name | Formula | Description |
|-------------|----------|-------------|
| **Day_of_Week** | `FORMAT_DATETIME('%A', Timestamp)` | Extracts the weekday name (e.g., Monday, Tuesday) |
| **Date_Only** | `CAST(Timestamp AS DATE)` | Converts the timestamp to date for grouping |
| **Attendance_Status** | ```CASE WHEN EXTRACT(HOUR FROM Timestamp) < 9 THEN 'Present' WHEN EXTRACT(HOUR FROM Timestamp) = 9 AND EXTRACT(MINUTE FROM Timestamp) = 0 THEN 'Present' WHEN EXTRACT(HOUR FROM Timestamp) > 9 OR (EXTRACT(HOUR FROM Timestamp) = 9 AND EXTRACT(MINUTE FROM Timestamp) > 0) THEN 'Late' ELSE 'N/A' END``` | Categorizes attendance status |
| **Late_Flag** | `CASE WHEN Attendance_Status = 'Late' THEN 1 ELSE 0 END` | Converts Late/Present into binary form |
| **Late_Percentage** | `SUM(Late_Flag) / COUNT(Late_Flag)` | Calculates percentage of late records |
| **Total_Attendance** | `COUNT(Employee_ID)` | Counts daily total records |

---


## ⚙️ Tools Used
- **Google Forms** – for attendance collection  
- **Google Sheets** – for live data storage  
- **Google Looker Studio** – for interactive visualization  
- **GitHub** – for project documentation and sharing  

---

## 👤 Author

**Ananta**  
📧 anantask.e04@gmail.com
📅 October 2025  


⭐ *If you found this project useful, give it a star on GitHub!*  
