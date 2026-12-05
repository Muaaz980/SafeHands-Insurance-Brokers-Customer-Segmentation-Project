# SafeHands Insurance Customer Segmentation

**Public Repository:** [SafeHands Insurance Customer Segmentation](https://github.com/Muaaz980/SafeHands-Insurance-Brokers-Customer-Segmentation-Project)

## Project Overview

This project focuses on preparing and analyzing customer data for the SafeHands Insurance project. It begins with data cleaning and preprocessing of a public medical insurance dataset sourced from Kaggle/GitHub, followed by the creation of synthetic claims data and the calculation of Recency, Frequency, and Monetary (RFM) features for customer analysis.

## Repository Contents

- `data_cleaning.ipynb` — Jupyter notebook containing data inspection, handling missing values, and data cleaning and preprocessing.
- `cleaned_customers.csv` — Cleaned customer dataset prepared for further analysis.
- `rfm_creation.ipynb` — Jupyter notebook used to generate synthetic claims data and calculate RFM features.
- `customers.csv` — Customer dataset containing unique customer IDs.
- `claims.csv` — Synthetic claims records containing customer IDs, claim dates, and premium amounts.
- `rfm_features.csv` — Dataset containing the calculated Recency, Frequency, and Monetary features.
- `README.md` — Documentation describing the project, repository contents, and setup instructions.

## Project Workflow

### 1. Data Cleaning and Preprocessing

The original insurance dataset is inspected, cleaned, and prepared for further analysis. The resulting dataset is saved as `cleaned_customers.csv`.

### 2. Synthetic Claims Generation

The cleaned customer dataset is used to generate synthetic claims records. Each customer is assigned multiple randomly generated claim dates, while the original `charges` feature is distributed across their claims to determine `premium_paid`.

### 3. RFM Feature Creation

The synthetic claims data is used to calculate three customer-level metrics:

- **Recency:** Number of days since the customer's most recent claim.
- **Frequency:** Total number of claims made by the customer.
- **Monetary:** Total premium amount associated with the customer's claims.

The resulting features are exported to `rfm_features.csv`.

## Setup & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/Muaaz980/SafeHands-Insurance-Brokers-Customer-Segmentation-Project.git

cd SafeHands-Insurance-Brokers-Customer-Segmentation-Project
```

### 2. Install Required Dependencies

Ensure Python is installed, then install the required packages:

```bash
pip install pandas numpy jupyter
```

### 3. Run the Notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. `data_cleaning.ipynb`
2. `rfm_creation.ipynb`

The data cleaning notebook should be executed first to generate `cleaned_customers.csv`, which is then used by the RFM creation notebook.

---

**Note:** The claims data generated in this project is synthetic and is intended for analytical and demonstration purposes.
