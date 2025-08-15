Spreadsheet Filler Automation
This project automates the process of filling in invoice templates from a CSV file using a mapping configuration. It’s compatible with Windows, macOS, and Linux.

📂 Files Included
clients.csv — The source file containing client data.

invoice_template.xlsx — Your Excel invoice template.

mapping.json — Defines how CSV columns map to the invoice template.

config.json — Optional settings for the automation.

spreadsheet_filler.py — The main Python automation script.

⚙️ Prerequisites
Before running the automation, ensure you have:

Python 3.8+ installed

Pip (Python package manager) installed

Required Python libraries:

bash
Copy
Edit
pip install pandas openpyxl
💻 How to Run
Windows
Place all files in the same folder.

Open Command Prompt (Win + R → type cmd → press Enter).

Navigate to the project folder:

bash
Copy
Edit
cd "C:\path\to\your\Fiverr-Project"
Run:

bash
Copy
Edit
python spreadsheet_filler.py --source "clients.csv" --template "invoice_template.xlsx" --out "filled_clients.xlsx" --mapping "mapping.json"
macOS / Linux
Place all files in the same folder.

Open Terminal.

Navigate to the project folder:

bash
Copy
Edit
cd /path/to/Fiverr-Project
Run:

bash
Copy
Edit
python3 spreadsheet_filler.py --source "clients.csv" --template "invoice_template.xlsx" --out "filled_clients.xlsx" --mapping "mapping.json"
📄 Output
The filled invoice spreadsheet will be saved as filled_clients.xlsx in the same folder.

📌 Notes
Ensure the mapping.json file matches the column names in clients.csv and the invoice template.

Use Fiverr’s messaging system for any support or adjustments you require.

