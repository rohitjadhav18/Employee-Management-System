# Employee Management System

A Python desktop application for managing employee records, with a graphical interface and a local SQLite database.

## Features
- Create, view, update and delete employee records
- Validate employee IDs, names and salary inputs
- Visualize the five highest salaries using a bar chart
- Display weather information for Mumbai using a weather API

## Tech stack
- Python 3
- Tkinter — desktop interface
- SQLite — local data storage
- Matplotlib — charts
- Requests — HTTP requests

## Getting started
Clone the repository, then run the following from the repository root (Windows is recommended because the GUI uses an ICO icon):

```bash
cd Employee-Management-main
python -m pip install matplotlib requests
python main.py
```

Tkinter and sqlite3 are part of a standard Python installation on Windows. Run the script from the project directory so the included database and image files can be located.

## Project files
- [`main.py`](Employee-Management-main/main.py) — application logic and screens
- `emp.db` — local SQLite database
- `bg.png` and `emp.ico` — interface assets
- [Original project README](Employee-Management-main/README.md)

## Notes
The weather feature requires internet access and valid API configuration. Keep credentials outside source control and use only sample employee records when sharing the project. This is a learning project, not a production HR system.
