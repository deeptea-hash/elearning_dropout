# Predictive Analytics for E-Learning Dropout Rates

BCA - Data Analytics - Machine Learning project. A complete, working implementation of
the project presentation: an **e-learning website** that records learner activity, an
**ML model** that estimates dropout risk, and **dashboards** that show educators who may
need support.

Stack (slide 14): HTML/CSS/JavaScript + Python **Flask** + **SQLite** + **scikit-learn**.

---

## 1. Run it in the VS Code terminal

You need **Python 3.9 or newer** (check: `python --version`).

Open the folder in VS Code (File > Open Folder), open a terminal (Terminal > New Terminal):

**Windows (PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python run.py
```
If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
first (or use `cmd` and `.venv\Scripts\activate.bat`).

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 run.py
```

Then open **http://127.0.0.1:5000** in your browser.

On the **first run**, `run.py` automatically:
1. generates an OULAD-style sample dataset,
2. builds features and trains/compares 4 models (about 10 seconds),
3. creates the database and demo data (3 courses, 36 learners, ~90 days of activity),
4. starts the website.

Stop the server with `CTRL+C`.

### Demo accounts

| Role    | E-mail                | Password   |
|---------|-----------------------|------------|
| Admin   | admin@example.com     | admin123   |
| Teacher | teacher1@example.com  | teacher123 |
| Teacher | teacher2@example.com  | teacher123 |
| Student | student1@example.com  | student123 |

Students `student1` ... `student36` all use `student123`. Anyone can also sign up as a new student.

### Useful commands

| Command | What it does |
|---|---|
| `python run.py` | start the website |
| `python run.py --port 8000` | use another port (if 5000 is busy) |
| `python run.py --retrain` | retrain the model, then start |
| `python run.py --train-only` | only train (prints metrics, saves charts in `reports/`) |
| `python run.py --reset` | delete the database and re-create demo data |
| `python tests/test_app.py` | run the automated tests (~10 seconds) |

---

## 2. A 5-minute demo

1. **Student** (`student1`): open a course, read a material, take a quiz, submit an assignment.
   Every action is stored in the `activity_log` table.
2. **Teacher** (`teacher1`): open "Introduction to Python". Each learner has a risk badge,
   probability and *supporting indicators* such as "No course activity for 22 days".
   Grade assignments; add materials, quizzes (one question per line) and assignments.
3. **Admin**: dashboard cards (total / active / high-risk / inactive), risk distribution,
   learners to follow up, CSV export, model metrics and charts, and a **Retrain model** button.

---

## 3. How the project maps to the presentation

| Slide | Where in the code |
|---|---|
| 5 Architecture | `app/` (interface, API, DB) -> `app/risk.py` (processing) -> `ml/` (model) -> `app/admin.py` (dashboard) |
| 6-7 Data and features | `ml/generate_data.py` (OULAD-layout tables), `ml/dataset.py`, `ml/features.py` |
| 8 Workflow, time-aware cutoff | `ml/train.py`; `build_snapshot_features(..., cutoff)` uses only data up to the cutoff day |
| 9 Preprocessing, no leakage | The final result is **never** a feature; learners who already left are excluded from later snapshots |
| 10 Algorithms | Logistic Regression, Decision Tree, Random Forest, SVM, all compared in `ml/train.py` |
| 11 Evaluation | accuracy, precision, recall, F1, ROC-AUC, confusion matrix -> `reports/metrics.json` + PNG charts |
| 12-13 Platform + activity | `app/student.py`, `app/teacher.py`, `app/admin.py`; events stored by `log_activity()` (`app/utils.py`); `static/js/track.js` records time on page and clicks |
| 14 Website <-> ML | `app/risk.py` converts DB rows into the training layout, applies the **same** feature function, calls the saved model |
| 15 Dashboard | `/admin/` |
| 17 Ethics | demographics are **not** used as features; flags come with readable indicators; UI says flags are for support, not punishment |
| 18 Future scope | retrain button and explainable indicators are already included |

### How the model works

* **Snapshots**: for each learner, the data available up to day *N* of the course
  (N = 14, 30, 45 ... 210) forms one training row. The label says whether the learner
  withdrew afterwards ("will this learner leave from now on?").
* **13 behaviour features**: total clicks, active days, share of days active, clicks per
  active day, clicks and active days in the last 14 days, days since last activity,
  assessments submitted / due / submission rate, average score, has-score flag, cutoff day.
* **Evaluation by learner**: train, validation and test sets never share a learner.
* **Model choice**: best validation ROC-AUC; within 0.01 AUC the more interpretable model wins
  (so Logistic Regression is usually selected).
* **Risk bands**: Low < Medium threshold <= Medium < High (High from 0.5). The Medium threshold
  is tuned on validation data to balance recall and precision.
* **Live scoring**: a learner needs at least 7 days in the course to be scored ("New" before
  that). Late joiners are measured from their enrolment day.

---

## 4. IMPORTANT: about the data

The real **OULAD** dataset (~450 MB) cannot be downloaded automatically, so the project
includes a **generator that creates data with the same table layout** as OULAD
(`studentInfo`, `studentRegistration`, `studentVle`, `assessments`, `studentAssessment`).

* The sample data is **simulated, not real students**. The metrics you see (recall ~0.6,
  AUC ~0.87) describe the model on that simulated data. Do not present them as results on
  real students. The admin page states this too.
* **To use the real OULAD:** download it from https://analyse.kmi.open.ac.uk/open_dataset,
  unzip it and copy `studentInfo.csv`, `studentRegistration.csv`, `studentVle.csv`,
  `assessments.csv`, `studentAssessment.csv` into `data/oulad/`. Then run
  `python run.py --retrain`. The files are detected automatically. `studentVle.csv` has about
  10 million rows, so expect a few minutes and roughly 3-4 GB of free RAM.
  (This path uses the same code as the sample data, but was not run on the real files.)
* The seeded demo learners follow behaviour profiles (engaged, steady, sporadic, fading,
  dropped). The model never sees these labels, only activity numbers.
* Once your platform has real learners **and known outcomes**, retrain on your own data using
  the same feature definitions.

---

## 5. Project structure

```
elearning_dropout/
|-- run.py                 one-command launcher
|-- config.py              paths and ML settings
|-- requirements.txt
|-- app/                   Flask website
|   |-- __init__.py        app factory, CSRF protection, error pages
|   |-- schema.sql, db.py  SQLite tables and helpers
|   |-- auth.py            sign up / log in / log out
|   |-- student.py         courses, materials, quizzes, assignments
|   |-- teacher.py         course management, grading, learner risk table
|   |-- admin.py           analytics dashboard, users, retrain, CSV export
|   |-- api.py             JSON endpoints (activity tracking, risk, model info)
|   |-- risk.py            DB -> features -> model -> risk categories
|   |-- seed.py            demo data
|   |-- templates/, static/
|-- ml/
|   |-- generate_data.py   OULAD-layout sample data
|   |-- dataset.py         loads tables, builds the snapshot dataset
|   |-- features.py        feature engineering (shared by training and website)
|   |-- train.py           trains, compares, saves model + charts
|   |-- predict.py         loads model, risk bands, indicators
|-- tests/test_app.py      automated end-to-end tests
|-- data/ models/ reports/ instance/    generated at run time
```

---

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `python` not found | Use `python3`, or install Python from python.org and tick "Add to PATH" |
| `Address already in use` | `python run.py --port 8000` |
| `ModuleNotFoundError` | Activate the virtual environment, then `pip install -r requirements.txt` |
| Something looks broken or old | `python run.py --reset --retrain` |
| Model cannot be loaded after upgrading scikit-learn | It is retrained automatically, or run `python run.py --retrain` |

## 7. Security notes

This is a student project on Flask's development server. For any real use: set a strong
`SECRET_KEY` environment variable, change the demo passwords, serve over HTTPS with a
production server (gunicorn / waitress) and follow your institution's data-protection rules.
Passwords are hashed, forms are CSRF-protected and SQL is parameterised.
