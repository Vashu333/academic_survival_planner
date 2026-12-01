# academic_survival_planner
Desktop app in Python (Tkinter) that tracks attendance, ranks deadlines by priority and builds a weekly study plan
"""
Name: Prashant Bhadouriya
Roll no: S26CSEU0886

Academic Survival Planner - Simplified graphical version (tkinter)
Course: Computational Thinking and Programming (2026CSAE100), Bennett University

Three tabs: Attendance, Deadlines, Study Plan.
Data is saved in subjects.csv and tasks.csv.
Run:  python3 planner_gui.py
"""

import csv
import tkinter as tk
from tkinter import ttk, messagebox
from datetime import date, datetime, timedelta

SUBJECT_FILE = "subjects.csv"
TASK_FILE = "tasks.csv"
DATE_FORMAT = "%d-%m-%Y"
REQUIRED = 75
DAYS = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
COLORS = {"Safe": "#d7f2d9", "Warning": "#fff0c2", "Danger": "#ffd6d6"}
BAR_COLORS = {"Safe": "#4caf50", "Warning": "#ff9800", "Danger": "#e53935"}


# ======================================================================
#  LOGIC (pure Python functions, no windows)
# ======================================================================
def load_subjects():
    subjects = {}
    try:
        with open(SUBJECT_FILE, newline="") as f:
            for row in csv.DictReader(f):
                subjects[row["subject"]] = {"held": int(row["held"]),
                                            "attended": int(row["attended"])}
    except FileNotFoundError:
        pass
    except (ValueError, KeyError):
        subjects = {}
    return subjects


def save_subjects(subjects):
    with open(SUBJECT_FILE, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["subject", "held", "attended"])
        for name, d in subjects.items():
            writer.writerow([name, d["held"], d["attended"]])


def load_tasks():
    tasks = []
    try:
        with open(TASK_FILE, newline="") as f:
            for row in csv.DictReader(f):
                tasks.append({"title": row["title"], "subject": row["subject"],
                              "kind": row["kind"],
                              "due": datetime.strptime(row["due"], DATE_FORMAT).date(),
                              "marks": int(row["marks"]),
                              "difficulty": int(row["difficulty"])})
    except FileNotFoundError:
        pass
    except (ValueError, KeyError):
        tasks = []
    return tasks


def save_tasks(tasks):
    with open(TASK_FILE, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["title", "subject", "kind", "due", "marks", "difficulty"])
        for t in tasks:
            writer.writerow([t["title"], t["subject"], t["kind"],
                             t["due"].strftime(DATE_FORMAT), t["marks"], t["difficulty"]])


# ---- attendance logic
def attendance_percent(held, attended):
    return 0.0 if held == 0 else attended * 100 / held


def attendance_status(percent):
    if percent >= REQUIRED:
        return "Safe"
    if percent >= REQUIRED - 5:
        return "Warning"
    return "Danger"


def can_miss(held, attended):
    """How many more classes can be missed and still stay at 75% or above."""
    return max((4 * attended - 3 * held) // 3, 0)


def must_attend(held, attended):
    """How many classes in a row must be attended to reach 75%."""
    return max(3 * held - 4 * attended, 0)


# ---- deadline logic
def urgency_score(days_left):
    if days_left <= 1:
        return 5
    if days_left <= 3:
        return 4
    if days_left <= 7:
        return 3
    if days_left <= 14:
        return 2
    return 1


def weightage_score(marks):
    if marks >= 20:
        return 5
    if marks >= 10:
        return 4
    if marks >= 5:
        return 3
    if marks >= 2:
        return 2
    return 1


def priority(task):
    days_left = (task["due"] - date.today()).days
    return 3 * urgency_score(days_left) + 2 * weightage_score(task["marks"]) + task["difficulty"]


def rank_tasks(tasks):
    """Pending tasks as (score, task), highest score first."""
    pending = [t for t in tasks if t["due"] >= date.today()]
    scored = [(priority(t), t) for t in pending]
    scored.sort(key=lambda pair: (-pair[0], pair[1]["due"]))
    return scored


# ---- study plan logic
def subject_scores(tasks, subjects):
    """Each subject's need = its task scores + shortfall below 75% attendance."""
    scores = {name: 0.0 for name in subjects}
    for score, t in rank_tasks(tasks):
        scores[t["subject"]] = scores.get(t["subject"], 0.0) + score
    for name, d in subjects.items():
        p = attendance_percent(d["held"], d["attended"])
        if p < REQUIRED:
            scores[name] += REQUIRED - p
    return {k: v for k, v in scores.items() if v > 0}


def share_hours(scores, total_hours):
    """Split total hours in proportion to scores (whole hours only)."""
    total_score = sum(scores.values())
    exact = {s: total_hours * v / total_score for s, v in scores.items()}
    hours = {s: int(x) for s, x in exact.items()}
    left = total_hours - sum(hours.values())
    for s in sorted(exact, key=lambda k: exact[k] - hours[k], reverse=True)[:left]:
        hours[s] += 1
    return hours


# ---- input checking: each function raises ValueError with a friendly message
def parse_int(text, low, high, label):
    try:
        value = int(text.strip())
    except ValueError:
        raise ValueError(f"{label} must be a whole number.")
    if value < low or value > high:
        raise ValueError(f"{label} must be between {low} and {high}.")
    return value


def parse_date(text):
    try:
        return datetime.strptime(text.strip(), DATE_FORMAT).date()
    except ValueError:
        raise ValueError("Invalid date. Use dd-mm-yyyy, for example 25-12-2026.")


def need_text(text, label):
    if not text.strip():
        raise ValueError(f"{label} cannot be empty.")
    return text.strip()


# ======================================================================
#  WINDOW (everything the user sees)
# ======================================================================
def make_tree(parent, columns, widths, height=8):
    """A table with a scrollbar. Returns (frame, tree)."""
    frame = ttk.Frame(parent)
    tree = ttk.Treeview(frame, columns=columns, show="headings", height=height)
    for col, width in zip(columns, widths):
        tree.heading(col, text=col)
        tree.column(col, width=width, anchor="w" if width >= 150 else "center")
    scroll = ttk.Scrollbar(frame, orient="vertical", command=tree.yview)
    tree.configure(yscrollcommand=scroll.set)
    tree.pack(side="left", fill="both", expand=True)
    scroll.pack(side="right", fill="y")
    for status, color in COLORS.items():
        tree.tag_configure(status, background=color, foreground="black")
    tree.tag_configure("top", background="#cfe3ff", foreground="black")
    return frame, tree


class PlannerApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Academic Survival Planner")
        self.geometry("1020x680")
        self.minsize(940, 620)
        self.subjects = load_subjects()
        self.tasks = load_tasks()
        self.rank_map = {}
        self.status = tk.StringVar(value="Welcome! Add subjects and tasks, or click 'Load demo data'.")

        self.build_header()
        notebook = ttk.Notebook(self)
        notebook.pack(fill="both", expand=True, padx=10, pady=4)
        self.build_attendance_tab(notebook)
        self.build_deadline_tab(notebook)
        self.build_schedule_tab(notebook)
        ttk.Label(self, textvariable=self.status, relief="sunken", anchor="w",
                  padding=4).pack(fill="x", side="bottom")
        self.refresh_all()

    # ------------------------------------------------------------ shared pieces
    def build_header(self):
        bar = ttk.Frame(self, padding=(12, 10))
        bar.pack(fill="x")
        ttk.Label(bar, text="Academic Survival Planner",
                  font=("Helvetica", 20, "bold")).pack(side="left")
        ttk.Button(bar, text="Load demo data", command=self.load_demo).pack(side="right")

    def save_all(self):
        save_subjects(self.subjects)
        save_tasks(self.tasks)

    def refresh_all(self):
        self.refresh_attendance()
        self.refresh_tasks()
        self.task_subject["values"] = list(self.subjects)

    def error(self, message):
        messagebox.showerror("Please check your input", message)
        self.status.set("Error: " + message)

    def load_demo(self):
        today = date.today()
        self.subjects = {"Maths": {"held": 20, "attended": 18},
                         "Physics": {"held": 20, "attended": 15},
                         "Programming": {"held": 24, "attended": 17},
                         "English": {"held": 12, "attended": 12}}
        demo = [("Maths Assignment 3", "Maths", "Assignment", 1, 20, 4),
                ("Physics Quiz", "Physics", "Exam", 14, 5, 2),
                ("Programming Lab Exam", "Programming", "Exam", 5, 25, 5),
                ("English Essay", "English", "Assignment", 5, 10, 2),
                ("Maths Mid Test", "Maths", "Exam", 9, 30, 4)]
        self.tasks = [{"title": t, "subject": s, "kind": k, "due": today + timedelta(days=d),
                       "marks": m, "difficulty": df} for t, s, k, d, m, df in demo]
        self.save_all()
        self.refresh_all()
        self.status.set("Demo data loaded and saved.")

    # ------------------------------------------------------------ tab 1: attendance
    def build_attendance_tab(self, notebook):
        tab = ttk.Frame(notebook, padding=10)
        notebook.add(tab, text="  Attendance  ")

        form = ttk.LabelFrame(tab, text="Add or update a subject", padding=10)
        form.pack(fill="x")
        self.a_name, self.a_held, self.a_att = tk.StringVar(), tk.StringVar(), tk.StringVar()
        for col, (label, var) in enumerate([("Subject", self.a_name),
                                            ("Classes held", self.a_held),
                                            ("Classes attended", self.a_att)]):
            ttk.Label(form, text=label).grid(row=0, column=col * 2, padx=(0, 6))
            ttk.Entry(form, textvariable=var, width=16).grid(row=0, column=col * 2 + 1, padx=(0, 14))
        ttk.Button(form, text="Save subject", command=self.save_subject).grid(row=0, column=6, padx=4)
        ttk.Button(form, text="Delete selected", command=self.delete_subject).grid(row=0, column=7, padx=4)

        frame, self.att_tree = make_tree(
            tab, ("Subject", "Held", "Attended", "Percent", "Status", "Advice"),
            (150, 70, 80, 80, 90, 320), height=7)
        frame.pack(fill="both", expand=True, pady=10)

        chart_box = ttk.LabelFrame(tab, text="Attendance chart (red line = 75% limit)", padding=6)
        chart_box.pack(fill="x")
        self.chart = tk.Canvas(chart_box, height=190, bg="white", highlightthickness=0)
        self.chart.pack(fill="x")
        self.chart.bind("<Configure>", lambda e: self.draw_chart())

    def save_subject(self):
        try:
            name = need_text(self.a_name.get(), "Subject name").title()
            held = parse_int(self.a_held.get(), 0, 1000, "Classes held")
            attended = parse_int(self.a_att.get(), 0, 1000, "Classes attended")
            if attended > held:
                raise ValueError("Classes attended cannot be more than classes held.")
        except ValueError as e:
            return self.error(str(e))
        self.subjects[name] = {"held": held, "attended": attended}
        self.save_all()
        self.refresh_all()
        self.a_name.set("")
        self.a_held.set("")
        self.a_att.set("")
        self.status.set(f"Saved {name}.")

    def delete_subject(self):
        selected = self.att_tree.selection()
        if not selected:
            return self.error("Click a subject in the table first.")
        del self.subjects[selected[0]]
        self.save_all()
        self.refresh_all()
        self.status.set(f"Deleted {selected[0]}.")

    def refresh_attendance(self):
        self.att_tree.delete(*self.att_tree.get_children())
        for name, d in self.subjects.items():
            p = attendance_percent(d["held"], d["attended"])
            status = attendance_status(p)
            if p >= REQUIRED:
                advice = f"Can miss {can_miss(d['held'], d['attended'])} more class(es)"
            else:
                advice = f"Must attend the next {must_attend(d['held'], d['attended'])} class(es)"
            self.att_tree.insert("", "end", iid=name, tags=(status,),
                                 values=(name, d["held"], d["attended"], f"{p:.1f}%", status, advice))
        self.draw_chart()

    def draw_chart(self):
        c = self.chart
        c.delete("all")
        width = c.winfo_width() if c.winfo_width() > 50 else 900
        height = 190
        top, bottom, left = 15, 40, 45
        plot_h = height - top - bottom
        for pct in (0, 25, 50, 75, 100):
            y = top + plot_h * (1 - pct / 100)
            c.create_line(left, y, width - 10, y, fill="#dddddd")
            c.create_text(left - 6, y, text=f"{pct}", anchor="e", fill="black", font=("Helvetica", 9))
        if not self.subjects:
            c.create_text(width / 2, height / 2, text="No subjects yet", fill="gray")
            return
        slot = (width - left - 10) / len(self.subjects)
        for i, (name, d) in enumerate(self.subjects.items()):
            p = attendance_percent(d["held"], d["attended"])
            x0 = left + i * slot + slot * 0.25
            x1 = left + i * slot + slot * 0.75
            y = top + plot_h * (1 - p / 100)
            c.create_rectangle(x0, y, x1, top + plot_h, fill=BAR_COLORS[attendance_status(p)], outline="")
            c.create_text((x0 + x1) / 2, y - 8, text=f"{p:.0f}%", fill="black", font=("Helvetica", 9, "bold"))
            c.create_text((x0 + x1) / 2, height - 20, text=name, fill="black", font=("Helvetica", 10))
        y75 = top + plot_h * (1 - REQUIRED / 100)
        c.create_line(left, y75, width - 10, y75, fill="red", dash=(5, 3), width=2)

    # ------------------------------------------------------------ tab 2: deadlines
    def build_deadline_tab(self, notebook):
        tab = ttk.Frame(notebook, padding=10)
        notebook.add(tab, text="  Deadlines  ")

        form = ttk.LabelFrame(tab, text="Add an assignment or exam", padding=10)
        form.pack(fill="x")
        self.t_title, self.t_due = tk.StringVar(), tk.StringVar()
        self.t_marks, self.t_diff = tk.StringVar(), tk.StringVar(value="3")
        self.t_kind = tk.StringVar(value="Assignment")
        self.task_subject = ttk.Combobox(form, width=16)
        fields = [("Title", ttk.Entry(form, textvariable=self.t_title, width=22)),
                  ("Subject", self.task_subject),
                  ("Type", ttk.Combobox(form, textvariable=self.t_kind, width=14,
                                        values=["Assignment", "Exam"], state="readonly")),
                  ("Due date (dd-mm-yyyy)", ttk.Entry(form, textvariable=self.t_due, width=16)),
                  ("Marks (0-100)", ttk.Entry(form, textvariable=self.t_marks, width=10)),
                  ("Difficulty (1-5)", ttk.Spinbox(form, from_=1, to=5, textvariable=self.t_diff, width=6))]
        for i, (label, widget) in enumerate(fields):
            ttk.Label(form, text=label).grid(row=i // 3, column=(i % 3) * 2, sticky="w", padx=(0, 6), pady=4)
            widget.grid(row=i // 3, column=(i % 3) * 2 + 1, sticky="w", padx=(0, 16), pady=4)
        buttons = ttk.Frame(form)
        buttons.grid(row=2, column=0, columnspan=6, sticky="w", pady=(6, 0))
        ttk.Button(buttons, text="Add task", command=self.add_task).pack(side="left", padx=(0, 8))
        ttk.Button(buttons, text="Delete selected", command=self.delete_task).pack(side="left")

        ttk.Label(tab, text="Tasks ranked by priority  (score = 3 x urgency + 2 x weightage + difficulty)",
                  font=("Helvetica", 11, "bold")).pack(anchor="w", pady=(12, 4))
        frame, self.task_tree = make_tree(
            tab, ("#", "Task", "Subject", "Type", "Due", "Days left", "Score"),
            (40, 230, 130, 100, 110, 90, 70), height=10)
        frame.pack(fill="both", expand=True)
        self.do_first = ttk.Label(tab, text="", font=("Helvetica", 12, "bold"))
        self.do_first.pack(anchor="w", pady=8)

    def add_task(self):
        try:
            title = need_text(self.t_title.get(), "Task title")
            subject = need_text(self.task_subject.get(), "Subject").title()
            due = parse_date(self.t_due.get())
            marks = parse_int(self.t_marks.get(), 0, 100, "Marks")
            difficulty = parse_int(self.t_diff.get(), 1, 5, "Difficulty")
        except ValueError as e:
            return self.error(str(e))
        self.tasks.append({"title": title, "subject": subject, "kind": self.t_kind.get(),
                           "due": due, "marks": marks, "difficulty": difficulty})
        self.save_all()
        self.refresh_all()
        self.t_title.set("")
        self.t_due.set("")
        self.t_marks.set("")
        self.status.set(f"Added task: {title}")

    def delete_task(self):
        selected = self.task_tree.selection()
        if not selected:
            return self.error("Click a task in the table first.")
        task = self.rank_map[selected[0]]
        self.tasks.remove(task)
        self.save_all()
        self.refresh_all()
        self.status.set(f"Deleted task: {task['title']}")

    def refresh_tasks(self):
        self.task_tree.delete(*self.task_tree.get_children())
        self.rank_map = {}
        ranked = rank_tasks(self.tasks)
        for i, (score, t) in enumerate(ranked, 1):
            iid = str(i)
            self.rank_map[iid] = t
            days = (t["due"] - date.today()).days
            self.task_tree.insert("", "end", iid=iid, tags=("top",) if i == 1 else (),
                                  values=(i, t["title"], t["subject"], t["kind"],
                                          t["due"].strftime(DATE_FORMAT), days, score))
        if ranked:
            first = ranked[0][1]
            self.do_first.config(text=f"Do first:  {first['title']} ({first['subject']})")
        else:
            self.do_first.config(text="No pending tasks.")

    # ------------------------------------------------------------ tab 3: study plan
    def build_schedule_tab(self, notebook):
        tab = ttk.Frame(notebook, padding=10)
        notebook.add(tab, text="  Study Plan  ")
        top = ttk.Frame(tab)
        top.pack(fill="x")
        self.free_hours = tk.StringVar(value="10")
        ttk.Label(top, text="Free study hours this week:").pack(side="left")
        ttk.Entry(top, textvariable=self.free_hours, width=6).pack(side="left", padx=8)
        ttk.Button(top, text="Make study plan", command=self.make_plan).pack(side="left")

        panes = ttk.Frame(tab)
        panes.pack(fill="both", expand=True, pady=12)
        left = ttk.LabelFrame(panes, text="Hours per subject", padding=8)
        left.pack(side="left", fill="both", expand=True, padx=(0, 6))
        frame, self.hours_tree = make_tree(left, ("Subject", "Hours"), (200, 80), height=10)
        frame.pack(fill="both", expand=True)
        right = ttk.LabelFrame(panes, text="Day-wise plan", padding=8)
        right.pack(side="left", fill="both", expand=True, padx=(6, 0))
        frame, self.plan_tree = make_tree(right, ("Day", "Study"), (110, 300), height=10)
        frame.pack(fill="both", expand=True)

    def make_plan(self):
        try:
            total = parse_int(self.free_hours.get(), 1, 70, "Free hours")
        except ValueError as e:
            return self.error(str(e))
        scores = subject_scores(self.tasks, self.subjects)
        if not scores:
            return self.error("Add subjects and tasks first so a plan can be made.")
        hours = share_hours(scores, total)
        self.hours_tree.delete(*self.hours_tree.get_children())
        self.plan_tree.delete(*self.plan_tree.get_children())
        ordered = sorted(hours.items(), key=lambda kv: -kv[1])
        for subject, h in ordered:
            self.hours_tree.insert("", "end", values=(subject, h))
        slots = [s for s, h in ordered for _ in range(h)]
        plan = {d: [] for d in DAYS}
        for i, s in enumerate(slots):
            plan[DAYS[i % 7]].append(s)
        for d in DAYS:
            self.plan_tree.insert("", "end", values=(d, ", ".join(plan[d]) if plan[d] else "Rest"))
        self.status.set(f"Study plan made for {total} hours.")


if __name__ == "__main__":
    PlannerApp().mainloop()
