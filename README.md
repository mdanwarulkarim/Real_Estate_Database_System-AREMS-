# AREMS — ABC Real Estate Management System

<img width="1919" height="1037" alt="web 1" src="https://github.com/user-attachments/assets/b65f349c-e140-47b1-9f0b-8d3a1fff200b" />
<img width="1919" height="1033" alt="web 2" src="https://github.com/user-attachments/assets/575b8e82-8199-4bc2-a9dd-81a654bae572" />
<img width="544" height="495" alt="case 1" src="https://github.com/user-attachments/assets/12e38d13-f595-40eb-a917-0e3d3f3247ed" />



## How to Run in VS Code

### Step 1 — Install VS Code
Download from https://code.visualstudio.com

### Step 2 — Install these VS Code Extensions
Open VS Code → press Ctrl+Shift+X → search and install each:

| Extension | Publisher | Why you need it |
|---|---|---|
| **Python** | Microsoft | Run Flask, syntax highlighting, IntelliSense |
| **Pylance** | Microsoft | Smarter Python autocomplete |
| **SQLite Viewer** | Florian Klampfer | Browse arems.db visually inside VS Code |
| **REST Client** | Huachao Mao | Test your API endpoints from .http files |
| **Live Server** | Ritwick Dey | Optional: for static HTML preview |
| **Prettier** | Prettier | Auto-format JS and CSS |

### Step 3 — Open the Project
```
File → Open Folder → select the arems_web folder
```

### Step 4 — Install Python dependency
Open the VS Code Terminal (Ctrl+` ) and run:
```bash
pip install flask
```

### Step 5 — Run the server
In the VS Code Terminal:
```bash
python app.py
```
You will see: `Running on http://127.0.0.1:5050`

### Step 6 — Open in browser
Go to: **http://localhost:5050**

---

## Project Structure
```
arems_web/
├── app.py              ← Flask backend (all API routes + SQLite DB)
├── arems.db            ← Auto-created on first run (SQLite database)
├── templates/
│   └── index.html      ← Single-page HTML shell
├── static/
│   ├── css/style.css   ← Full dark/light theme CSS
│   └── js/app.js       ← Complete frontend SPA
└── README.md           ← This file
```

## Pages
| Page | Features |
|---|---|
| Dashboard | Stats, donut chart, recent transactions |
| Properties | Add / Edit / Delete, filter by status |
| Projects | View and add development projects |
| Agents | Card view with auto-calculated commissions |
| Clients | Register and view buyers/renters |
| Transactions | Record sales and rentals (auto-updates property status) |
| Payments | Installment ledger |
| Reports | Monthly revenue + available inventory SQL views |
| Admin Users | Add, edit username/role, remove system users |
| Settings | Dark/Light theme, Font size (S/M/L), Clock on/off |

## Switch to MySQL (optional)
Replace `get_db()` in app.py with:
```python
import pymysql
def get_db():
    return pymysql.connect(
        host='localhost', user='root', password='yourpassword',
        database='AREMS_DB', cursorclass=pymysql.cursors.DictCursor
    )
```
Then `pip install pymysql` and run your MySQL schema first.
