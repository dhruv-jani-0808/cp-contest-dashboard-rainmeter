# CP Contest Calendar (Rainmeter) - Version 2.0

> **Note**: This is a perfectly vibe coded project, created because I was facing problems remembering contest dates. 🚀

A lightweight, production-quality, zero-maintenance desktop calendar dashboard for Competitive Programming that displays upcoming contests from **Codeforces** and **LeetCode**.

---

## Key Features
- **Monday-Sunday Aligned Calendar**: A 28-day week-aligned grid showing contest days categorized by platform. Shifts automatically week-by-week on Mondays.
- **Contest Time Collision Checking**: Cell colors reflect scheduling:
  - **Blue**: Codeforces contests only.
  - **Orange**: LeetCode contests only.
  - **Yellow**: Both platforms on the same day (different times).
  - **Red**: Platform schedules overlap (time collision!).
- **Dynamic Contest List**: Displays detailed contest information occurring within the next 7 days in a clean 12-hour AM/PM format (scrollable up to 4 visible slots).
- **Daily POTD & Streak Reminders (New in v2.0)**: A checkbox checklist (`LC`, `CF`) inside a dedicated rounded panel card to track whether you completed today's **Problem of the Day** or maintained your streak, synced to Ntfy.sh / GitHub Actions cloud alerts (6:00 PM & 8:00 PM IST).
- **Automated Checkbox Reset Schedules (New in v2.0)**: Checkbox reminders automatically untick once a day:
  - **LC & CF Checkboxes**: Reset at **5:30 AM** local time (00:00 UTC).
- **Zero Maintenance / No Background Processes**: Fetches only once when Windows starts or when you press the refresh button. The skin remains static, consuming zero background CPU/RAM.

---

## Prerequisites

Before setting up the dashboard, ensure you have the following installed on your system:

1.  **Rainmeter**: Desktop customization tool for Windows.
    - [Download Rainmeter (Standard Installer)](https://www.rainmeter.net/)
2.  **Python 3**: Scripting language used to run the fetcher.
    - [Download Python 3](https://www.python.org/downloads/) *(Ensure you check **"Add Python to PATH"** during installation)*.

---

## Installation & Setup

We have packaged a single-click installer that auto-detects your system configuration:

1.  **Clone or download** this repository to the path: `D:\Projects\CPDashboard\`
2.  Open the folder in Windows Explorer and double-click **`setup.bat`**.

*That's it!* The installer will automatically:
- Find your active Rainmeter skins folder (including OneDrive redirected paths).
- Deploy the files to `Skins\CPDashboard`.
- Auto-resolve your Python executable path and write it to variables.
- Run the python fetcher once to compile the database.
- Refresh Rainmeter and load the skin directly onto your desktop.

---

## Automation (Optional)

### Run on Windows Startup
To fetch and update contest schedules automatically every time you log in to Windows:
1. Press `Win + R`, type `shell:startup`, and press Enter.
2. Right-click and drag `D:\Projects\CPDashboard\fetch\CPDashboard_Startup.bat` to your Windows startup folder, then select **Create shortcuts here**.

---

## Architecture
```
      Internet
         │
         ▼
  Codeforces API
         │
         ▼
   Python Fetcher  ◄─── (Triggered on startup OR manual refresh button click)
         │
         ▼
    contest.json   ◄─── (Local JSON database, also includes dynamic LeetCode generation)
         │
         ▼
   Rainmeter Lua   ◄─── (CPDashboard.lua parses JSON and updates cells)
         │
         ▼
   Rainmeter Skin  ◄─── (Visual presentation & interactive legend/refresh/POTD reminders)
```
*Rainmeter never connects directly to the internet to query contest details, preventing UI freezes.*
