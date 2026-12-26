# Expense_tracker_01#
#!/usr/bin/env python3
"""Project Expense Tracker: track budgets and expenses (standard library only)."""
import csv
import sqlite3
from datetime import date
from decimal import Decimal, InvalidOperation
from pathlib import Path

DB_FILE = Path(__file__).with_name("expenses.db")
CURRENCY = "₹"
CATEGORIES = ["Labour", "Materials", "Software", "Travel", "Equipment", "Other"]

SCHEMA = """
CREATE TABLE IF NOT EXISTS projects (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL UNIQUE COLLATE NOCASE,
    budget INTEGER NOT NULL CHECK (budget > 0)
);
CREATE TABLE IF NOT EXISTS expenses (
    id INTEGER PRIMARY KEY,
    project_id INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    spent_on TEXT NOT NULL,
    category TEXT NOT NULL,
    description TEXT NOT NULL,
    amount INTEGER NOT NULL CHECK (amount > 0)
);
"""


def connect(path=DB_FILE):
    db = sqlite3.connect(path)
    db.execute("PRAGMA foreign_keys = ON")
    db.executescript(SCHEMA)
    return db


# Money is stored as integer paise to avoid floating-point errors.
def to_paise(text):
    try:
        value = Decimal(text.replace(",", "").strip())
        if not value.is_finite() or not 0 < value <= Decimal("1000000000000"):
            raise ValueError
    except (InvalidOperation, ValueError):
        raise ValueError("Enter a positive amount, e.g. 1500.50")
    if value != value.quantize(Decimal("0.01")):
        raise ValueError("Use at most 2 decimal places")
    return int(value * 100)


def money(paise):
    sign = "-" if paise < 0 else ""
    return f"{sign}{CURRENCY}{abs(paise) / 100:,.2f}"


def ask(prompt, convert=str, default=None):
    """Prompt until the input is valid."""
    while True:
        text = input(prompt).strip() or (default or "")
        if not text:
            print("  This field is required.")
            continue
        try:
            return convert(text)
        except ValueError as err:
            print(f"  {err}")


def valid_date(text):
    try:
        return date.fromisoformat(text).isoformat()
    except ValueError:
        raise ValueError("Use the format YYYY-MM-DD")


def valid_category(text):
    if text.isdecimal() and 1 <= int(text) <= len(CATEGORIES):
        return CATEGORIES[int(text) - 1]
    raise ValueError(f"Choose a number from 1 to {len(CATEGORIES)}")


def list_projects(db):
    rows = db.execute("""
        SELECT p.id, p.name, p.budget, COALESCE(SUM(e.amount), 0)
        FROM projects p LEFT JOIN expenses e ON e.project_id = p.id
        GROUP BY p.id ORDER BY p.id""").fetchall()
    if not rows:
        print("No projects yet.")
    for pid, name, budget, spent in rows:
        used = spent * 100 / budget
        status = "OVER BUDGET" if spent > budget else "WARNING" if used >= 80 else "OK"
        print(f"[{pid}] {name}: spent {money(spent)} of {money(budget)} "
              f"({used:.1f}%) {status}")
    return rows


def pick_project(db):
    rows = list_projects(db)
    if not rows:
        return None
    ids = {str(r[0]): r[0] for r in rows}
    choice = input("Project ID: ").strip()
    if choice not in ids:
        print("No such project.")
    return ids.get(choice)


def add_project(db):
    name = ask("Project name: ")
    budget = ask("Budget: ", to_paise)
    try:
        with db:
            db.execute("INSERT INTO projects (name, budget) VALUES (?, ?)", (name, budget))
        print("Project added.")
    except sqlite3.IntegrityError:
        print("A project with that name already exists.")


def add_expense(db):
    pid = pick_project(db)
    if pid is None:
        return
    today = date.today().isoformat()
    spent_on = ask(f"Date [{today}]: ", valid_date, today)
    for number, category in enumerate(CATEGORIES, 1):
        print(f"  {number}. {category}")
    category = ask("Category number: ", valid_category)
    description = ask("Description: ")
    amount = ask("Amount: ", to_paise)
    with db:
        db.execute("INSERT INTO expenses (project_id, spent_on, category, description, amount) "
                   "VALUES (?, ?, ?, ?, ?)", (pid, spent_on, category, description, amount))
    print("Expense added.")


def get_expenses(db, pid):
    return db.execute("SELECT id, spent_on, category, description, amount FROM expenses "
                      "WHERE project_id = ? ORDER BY spent_on, id", (pid,)).fetchall()


def report(db):
    pid = pick_project(db)
    if pid is None:
        return
    name, budget = db.execute("SELECT name, budget FROM projects WHERE id = ?", (pid,)).fetchone()
    rows = get_expenses(db, pid)
    total = sum(r[4] for r in rows)
    print(f"\n=== {name} ===")
    for eid, day, category, description, amount in rows:
        print(f"#{eid:<4} {day}  {category:<10} {money(amount):>14}  {description}")
    print("\nBy category:")
    for category, subtotal in db.execute(
            "SELECT category, SUM(amount) FROM expenses WHERE project_id = ? "
            "GROUP BY category ORDER BY 2 DESC", (pid,)):
        print(f"  {category:<10} {money(subtotal):>14}  ({subtotal * 100 / total:.1f}%)")
    print(f"\nBudget: {money(budget)}  Spent: {money(total)}  Remaining: {money(budget - total)}")


def delete_expense(db):
    pid = pick_project(db)
    if pid is None:
        return
    for row in get_expenses(db, pid):
        print(f"#{row[0]} {row[1]} {row[3]} {money(row[4])}")
    eid = ask("Expense ID to delete: ")
    with db:
        cur = db.execute("DELETE FROM expenses WHERE id = ? AND project_id = ?", (eid, pid))
    print("Deleted." if cur.rowcount else "No such expense.")


def delete_project(db):
    pid = pick_project(db)
    if pid is None:
        return
    if input("Delete this project and all its expenses? (y/n): ").strip().lower() == "y":
        with db:
            db.execute("DELETE FROM projects WHERE id = ?", (pid,))
        print("Project deleted.")


def safe_cell(text):
    """Stop spreadsheet apps from running text as a formula."""
    return "'" + text if text.startswith(("=", "+", "-", "@")) else text


def export_csv(db):
    pid = pick_project(db)
    if pid is None:
        return
    path = Path(f"project_{pid}_expenses.csv")
    with path.open("w", newline="", encoding="utf-8-sig") as file:
        writer = csv.writer(file)
        writer.writerow(["ID", "Date", "Category", "Description", "Amount"])
        for eid, day, category, description, amount in get_expenses(db, pid):
            writer.writerow([eid, day, category, safe_cell(description), f"{amount / 100:.2f}"])
    print(f"Saved to {path.resolve()}")


def main():
    actions = {
        "1": ("Add project", add_project),
        "2": ("List projects", list_projects),
        "3": ("Add expense", add_expense),
        "4": ("Project report", report),
        "5": ("Delete expense", delete_expense),
        "6": ("Delete project", delete_project),
        "7": ("Export to CSV", export_csv),
    }
    db = connect()
    try:
        while True:
            print("\n--- Project Expense Tracker ---")
            for key, (label, _) in actions.items():
                print(f"{key}. {label}")
            print("0. Exit")
            choice = input("Choose: ").strip()
            if choice == "0":
                break
            if choice in actions:
                actions[choice][1](db)
            else:
                print("Invalid choice.")
    except (KeyboardInterrupt, EOFError):
        print()
    finally:
        db.close()
    print("Goodbye!")


if __name__ == "__main__":
    main()
