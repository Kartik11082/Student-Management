# Student Management System (Tkinter)
A Python desktop app for adding, viewing, updating and deleting student records (roll number, name, marks) in SQLite, with a bar chart of marks.

**Context:** Personal project, 2021 · **Stack:** Python, Tkinter, SQLite, matplotlib, requests, BeautifulSoup

## Summary
- Student records (roll number, name, marks) managed from a desktop GUI.
- Manage a small table of student records with input validation and a simple visual summary.
- Built separate Tkinter windows for Add, View, Update and Delete on top of a SQLite table, plus a matplotlib chart. The home screen also shows the user's city (ipinfo.io), the local temperature (OpenWeatherMap) and a quote of the day scraped from BrainyQuote.
- A working desktop app with validated CRUD on student records and a marks bar chart.

## How it works
- Data lives in `student_data.db`, table `student_data(rno, name, marks)`.
- Add and Update check that the roll number is a non-negative integer, the name is alphabetic and at least 2 characters, and marks are between 0 and 100; duplicate roll numbers are rejected.
- Delete removes a record by roll number; View lists every record.
- Chart draws a bar chart of marks per student.

## Layout
```
Project.py   the Tkinter app
database.py  helper script that prints the current table contents
```

## Run it
```sh
pip install requests beautifulsoup4 matplotlib pandas
python Project.py
```
The app expects `student_data.db` with a `student_data(rno, name, marks)` table in the working directory.
