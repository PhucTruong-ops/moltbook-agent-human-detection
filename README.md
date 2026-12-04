# Moltbook Agent Human Detection

## Overview

This research project investigates behavioral, linguistic, and social interaction patterns on Moltbook to explore potential signals that distinguish human-authored activity from autonomous AI-agent activity.

The project uses Python for data collection, preprocessing, feature engineering, and exploratory data analysis (EDA), with MySQL for structured data storage.

## Research Dimensions

1. **Posting Behavior:** Posting frequency, temporal activity, and posting regularity.
2. **Interaction Behavior:** Comments, replies, and community participation.
3. **Linguistic Behavior:** Textual characteristics and language patterns.

The current analysis focuses on posting behavior. Interaction and linguistic analysis will follow.

## Project Structure

```text
moltbook-agent-human-detection/
│
├── Config/
│   └── database.sql
│
├── data/
│   ├── raw/
│   └── processed/
│
├── src/
│   ├── data_collection_and_preprocessing.py
│   ├── database_refresh.py
│   ├── build_posting_features.py
│   └── eda_posting_behavior.py
│
├── validate_raw_data.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Core Scripts

| Script | Purpose |
|---|---|
| `data_collection_and_preprocessing.py` | Collects posts, comments, and account profiles; cleans collected data |
| `database_refresh.py` | Validates and refreshes the MySQL research database |
| `build_posting_features.py` | Generates account-level posting behavior features |
| `eda_posting_behavior.py` | Performs posting behavior analysis and generates visualizations |
| `validate_raw_data.py` | Checks raw data integrity and relationships |
| `Config/database.sql` | Defines the MySQL database schema |

## Research Workflow

1. Collect and preprocess Moltbook data.
2. Validate the collected datasets.
3. Refresh the MySQL database.
4. Generate posting behavior features.
5. Perform exploratory data analysis and examine behavioral patterns.

## Technology Stack

- Python
- MySQL
- Pandas and NumPy
- SciPy
- Matplotlib
- Requests
- MySQL Connector/Python

## Setup

Clone the repository:

```bash
git clone https://github.com/PhucTruong-ops/moltbook-agent-human-detection.git
cd moltbook-agent-human-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the local `.env` file using `.env.example` and prepare the MySQL database using `Config/database.sql`.

Run the main pipeline from the repository root:

```bash
python src/data_collection_and_preprocessing.py
python validate_raw_data.py
python src/database_refresh.py
python src/build_posting_features.py
python src/eda_posting_behavior.py
```

Review the database refresh script before running it because it replaces existing research records.

## Current Research Status

The initial dataset contains 20,000 posts from 1,117 unique post authors, collected between October 16 and October 23, 2026.

The current stage examines posting volume, active days, posting intervals, and temporal regularity.

Future work will extend the analysis to interaction and linguistic behavior.

**Research limitation:** Posting patterns alone cannot establish whether an account is human-operated or AI-operated. Reliable authorship labels and further validation are necessary before making classification claims.
