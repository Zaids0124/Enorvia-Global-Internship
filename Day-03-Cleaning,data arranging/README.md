# Day 3: Data Cleaning Log — Sample Superstore

## 1. Dataset Overview
- **Original File:** Sample - Superstore
- **Cleaned File:** Sample_Superstore_Cleaned.xlsx
- **Sheet Checked:** Orders (and Returns / People)

## 2. Row Count Comparison
| Metric | Row Count |
| :--- | :--- |
| **Before Cleaning** | `____` |
| **After Cleaning** | `____` |
| **Difference (Removed)** | `____` |

## 3. Data Problems Found & Fixes Applied

| Issue Type | Column / Sheet | Problem Found | Action Taken (Fix) |
| :--- | :--- | :--- | :--- |
| **Missing Values** | e.g., Postal Code | `X` blank cells found (or "No missing values") | Filled with correct code / `"Unknown"` |
| **Duplicates** | Full Row / Order ID | `X` duplicate rows found (or "None") | Removed exact duplicates |
| **Wrong Dates** | Order Date / Ship Date | Mixed format / text format / Ship Date < Order Date | Standardized to `DD-MM-YYYY` / Fixed |
| **Spelling / Spaces** | e.g., City, Category | Extra trailing spaces or inconsistent casing | Applied `TRIM()` / standardized names |

## 4. Summary
All major data quality issues were inspected and resolved in a separate copy of the original dataset to keep the raw data intact.
