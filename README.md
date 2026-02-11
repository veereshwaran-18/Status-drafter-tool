from flask import Flask, render_template, request, redirect
import sqlite3
from datetime import date

app = Flask(__name__)

def init_db():
    conn = sqlite3.connect("database.db")
    cursor = conn.cursor()
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS reports (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            employee TEXT,
            date TEXT,
            completed TEXT,
            progress TEXT,
            blockers TEXT,
            next_plan TEXT
        )
    """)
    conn.commit()
    conn.close()

init_db()

@app.route("/")
def index():
    return render_template("index.html")

@app.route("/submit", methods=["POST"])
def submit():
    employee = request.form["employee"]
    completed = request.form["completed"]
    progress = request.form["progress"]
    blockers = request.form["blockers"]
    next_plan = request.form["next_plan"]
    today = str(date.today())

    conn = sqlite3.connect("database.db")
    cursor = conn.cursor()

    cursor.execute("SELECT * FROM reports WHERE employee=? AND date=?", (employee, today))
    if cursor.fetchone():
        return "Status already submitted today!"

    if completed.strip() == "":
        return "Completed tasks cannot be empty!"

    cursor.execute("""
        INSERT INTO reports (employee, date, completed, progress, blockers, next_plan)
        VALUES (?, ?, ?, ?, ?, ?)
    """, (employee, today, completed, progress, blockers, next_plan))

    conn.commit()
    conn.close()

    return redirect("/reports")

@app.route("/reports")
def reports():
    conn = sqlite3.connect("database.db")
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM reports ORDER BY date DESC")
    data = cursor.fetchall()
    conn.close()

    return render_template("reports.html", reports=data)

if __name__ == "__main__":
    app.run(debug=True)# Status-drafter-tool