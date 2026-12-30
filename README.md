# Expense Tracker

A simple menu-driven command-line application, written in Python, for recording and reviewing daily expenses. Data is saved to a plain text file, so it remains available after you close the program.

## Features

- **Add expenses** with a date, category and amount
- **View all expenses** along with the overall total
- **Search by category** (not case-sensitive)
- **Show total expense** without listing every entry
- **Persistent storage** in a text file, with no database needed

## Requirements

- Python 3.6 or later (the code uses f-strings)
- No third-party libraries

## Getting Started

1. Download or clone the project.
2. Make sure the source file is named `expense_tracker.py`. If yours is `Expense_Tracker.txt`, rename it.
3. Open a terminal in the project folder and run:

```bash
python expense_tracker.py
```

On macOS or Linux, you may need to use `python3` instead.

## Usage

The program shows this menu until you choose to exit:

```text
====== Expense Tracker ======
1. Add Expense
2. View Expenses
3. Search by Category
4. Show Total Expense
5. Exit
Enter your choice:
```

### 1. Add an expense

```text
Enter Date (DD-MM-YYYY): 30-12-2026
Enter Category (Food, Travel, Shopping, etc.): Food
Enter Amount: 250
Expense added successfully!
```

### 2. View expenses

```text
----- Expense List -----
Date: 30-12-2026
Category: Food
Amount: ₹250.0
------------------------
Total Expense = ₹250.0
```

### 3. Search by category

```text
Enter category to search: food
30-12-2026 | Food | ₹250.0
```

### 4. Show total expense

```text
Total Expense = ₹250.0
```

### 5. Exit

```text
Thank you for using Expense Tracker!
```

## Data Storage

Expenses are appended to `expenses.txt`, one per line, in comma-separated form:

```text
date,category,amount
```

For example:

```text
30-12-2026,Food,250.0
31-12-2026,Travel,120.5
```

The file has no header row. It is created when you add your first expense, in the folder you run the program from. Running it from a different folder will use a different `expenses.txt`.

## Project Structure

```text
.
├── expense_tracker.py   # Application source code
├── expenses.txt         # Created automatically to store data
└── README.md            # Project documentation
```

## Code Overview

| Part | Purpose |
|---|---|
| `FILENAME` | Name of the data file |
| `add_expense()` | Reads the details and appends them to the file |
| `view_expenses()` | Lists every expense and the total |
| `search_expense()` | Lists expenses matching a category |
| `total_expense()` | Adds up all amounts |
| Main loop | Shows the menu and calls the chosen function |

## Error Handling

- A non-numeric amount shows an error message and nothing is saved.
- A missing data file shows a message instead of crashing.
- An invalid menu choice prompts you to try again.

## Known Limitations

- Dates are not validated, so any text is accepted.
- A comma in the date or category breaks the file format and can crash the view, search or total options.
- A blank or malformed line in `expenses.txt` can also cause a crash.
- Negative values, `nan` and `inf` are accepted as amounts.
- Extra spaces in a category can stop a search from matching.
- Expenses cannot be edited or deleted from within the program.

## Future Improvements

- Validate dates with `datetime.strptime`
- Accept only positive, finite amounts
- Use Python's `csv` module for safer file handling
- Add edit and delete options
- Add monthly and category-wise summaries
- Export reports or show charts
