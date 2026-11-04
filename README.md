* # 🎧 Music Store Data Analysis:
 ## Main Character Energy 💅

> **TL;DR:** We took raw transactional music store data, threw it into **MySQL Workbench**, ran high-key sophisticated CTEs and Window Functions, and pulled actionable business insights. No boring basic queries allowed. 🚀



## 📁 Repository Structure

* 📜 [SQL Queries & Analysis Script](MUSIC_STORE.sql)
* 📄 [Music Store Data Schema (PDF)](music%20data%20schema.pdf)


---


## 🛠️ The Tech Stack (No Cap)

* **Engine:** MySQL 8.0+
* **IDE:** MySQL Workbench
* **Flexing These Skills:**
  * 🪟 **Window Functions:** `ROW_NUMBER()`, `PARTITION BY` for ranking top genres and top country spenders.
  * 🧱 **CTEs (Common Table Expressions):** Modular `WITH` clauses for clean, non-spaghetti code.
  * 🧹 **Data Wrangling & Schema Fixes:** Enforcing PK/FK constraints, handling nulls, and resolving data loading choke points (`LOAD DATA INFILE`).

---

## 📁 Repo Architecture

```text
├── DATA/                       # Raw CSVs & Dataset files
├── MUSIC_STORE.sql             # The whole SQL script (Schema + Analytics)
├── music data schema.pdf       # Database ERD/Schema visual
└── README.md                   # You are here!
