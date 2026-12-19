# Credit Card Fraud Detection System

A machine learning project that audits uploaded credit card statement PDFs to flag potentially fraudulent transactions. It combines a synthetic baseline for cold-start detection with personalized spending profiling built from a user's previously uploaded statements, backed by SQLite for local history.

> **Project Type:** Machine Learning & Statement-Profiling Pipeline (Post-Transaction Auditing)

---

## How It Works

1. **First Statement (Cold Start):** When a user uploads their first credit card statement PDF, the system evaluates individual transactions against a synthetic average spending baseline to flag anomalies as **Genuine** or **Fraud**.
2. **Subsequent Statements (Personalized Profiling):** Once prior statements are stored, new PDFs are compared against the user's own historical spending behavior—blending general statistical anomaly detection with personalized behavior profiling.
3. **Storage:** Parsed statements and transaction history are persisted locally using **SQLite**.

---

## Tech Stack

* **Backend / ML:** Python (PDF parsing, anomaly detection, transaction profiling)
* **Database:** SQLite (local statement history & persistence)
* **Frontend:** React *(remove if your branch only runs the Python pipeline)*
* **Environment:** Linux / WSL2 (Ubuntu) recommended for Python dependency compatibility

---

## Local Setup (WSL2 / Ubuntu)

```bash
# 1. Clone the repository
git clone [https://github.com/mrithul05/Credit-Card-Fraud-Detection-System.git](https://github.com/mrithul05/Credit-Card-Fraud-Detection-System.git)
cd Credit-Card-Fraud-Detection-System

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the application
# Replace with the actual entry point in this repo (e.g., python app.py)
<your-backend-run-command>
