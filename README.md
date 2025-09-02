# Mini SIEM Log Analyzer 📊

A lightweight Python script to analyze web server logs for suspicious activity.  
It detects brute force, SQL injection, and traversal attempts — then outputs CSV summaries.

---

## ✨ Features
- Pattern matching for SQLi, traversal, brute force
- Outputs summary CSV (`output/summary.csv`)
- Comes with sample logs for testing
- Demo run and screenshots included

---

## 🚀 Usage
```powershell
python analyzer.py sample_logs/access.log
```

Check the generated `output/summary.csv`.

---

## 📸 Screenshots
![log analysis](assets/screenshots/log_analysis.png)

---

## 📂 Project Structure
```
log_analyzer/
├── analyzer.py
├── sample_logs/
├── output/
├── assets/screenshots/
├── demo_run.txt
├── CHANGELOG.md
└── README.md
```

---

⚠️ **Disclaimer:** Educational/lab use only.
