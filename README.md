# Email-Birth-Day-Wisher-Automation
DAY - 32/100 - Project - python X Email Birth Day Wisher Automation 

# 🎂 Email Birthday Wisher Automation (Python)

A Python automation project that sends birthday emails automatically.

The program reads birthday data from a CSV file, checks today's date, selects a random birthday message, replaces placeholders, and sends emails using Gmail SMTP.

---

## 🚀 Features

✔ Read birthday data from CSV  
✔ Automatically check today’s date  
✔ Send multiple emails in one click  
✔ Random message template (3 TXT files)  
✔ Random sender name  
✔ Emoji support (UTF-8)  
✔ Ignore comment lines in TXT (`#`)  
✔ Works for everyone (no FileNotFoundError)

---

## 📂 Project Structure

ProjectFolder/
│
├── 32_EMAIL_BIRTHDAY_WISHER_AUTOMATION.py
│
├── RawDataofcsv/
│ └── BIRTHDAY_DATA.csv
│
└── RawDataoftxt/
├── BIIRTHDAY_WISHER_LETTER_1.txt
├── BIIRTHDAY_WISHER_LETTER_2.txt
└── BIIRTHDAY_WISHER_LETTER_3.txt


---

## 🧾 CSV Format

Name,Gmail,Year,Month,Day


Example:

Robin,example@gmail.com,2006,2,14


---

## 📨 TXT Letter Example

Dear [NAME] 🎉,

Happy Birthday! 🥳

— [SENDER]


Placeholders:

- `[NAME]` → replaced automatically
- `[SENDER]` → random sender name

---

## ⚠️ FileNotFoundError Fix (Important)

This project uses **relative paths** so it works for everyone.

Example:

```python
from pathlib import Path
import random

BASE_DIR = Path(__file__).parent

path = BASE_DIR / "RawDataofcsv" / "BIRTHDAY_DATA.csv"

path_for_letter = BASE_DIR / "RawDataoftxt" / f"BIIRTHDAY_WISHER_LETTER_{random.randint(1,3)}.txt"
❌ Do NOT use personal paths like:

E:\Documents_Files\...
Otherwise other users will get:

FileNotFoundError
☁️ Steps To Run
1️⃣ Download Project
Download or clone this repository.

2️⃣ Install Python
Check installation:

python --version
3️⃣ Install Required Package
pip install pandas
4️⃣ Setup Gmail
Use App Password (not normal password).

Google Account → Security → App Passwords

5️⃣ Edit Email Login
Inside script:

user_gmail = "YOUR_EMAIL@gmail.com"
user_password = "YOUR_APP_PASSWORD"

6️⃣ Run Program
python 32_EMAIL_BIRTHDAY_WISHER_AUTOMATION.py
📌 Project Status
✅ Completed
No upgrades planned.

👨‍💻 Author
ROBIN GUPTA
