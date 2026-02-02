# Inventory Dead Stock Analysis

## Overview
This project identifies slow-moving and dead inventory that blocks working capital and increases storage costs.  
Using Python-based analysis, the project classifies inventory risk levels and highlights where corrective action is needed.

## Business Problem
Organizations often hold inventory that does not sell for long periods, leading to:
- Capital blockage
- Higher storage and handling costs
- Increased risk of obsolescence

The goal is to detect dead stock early and provide clear, actionable insights.

## Data Description
The dataset contains product-level inventory information, including:
- Product identifiers and categories
- Stock quantities
- Sales history
- Inventory age

The data reflects real-world issues such as missing values and inconsistent records.

## Data Cleaning & Preparation
Key steps performed:
- Handling missing and inconsistent entries
- Normalizing inventory age and sales fields
- Filtering zero-sale and low-movement items
- Creating derived metrics for analysis

## Analysis Approach
- Rule-based identification of slow-moving and dead stock
- Inventory aging analysis
- Severity classification based on risk levels
- Aggregation to identify high-risk categories and products

## Key Insights
- A small subset of products contributes disproportionately to inventory value at risk
- Certain categories show persistent zero-sale behavior
- Inventory aging is a strong indicator of dead stock risk

## Final Outputs
- Cleaned dataset for analysis
- Risk classification tables
- Visual summaries highlighting dead stock severity

## Tools Used
- Python
- pandas
- numpy
- matplotlib

## How This Project Helps
This analysis helps decision-makers:
- Identify inventory tying up capital
- Prioritize liquidation or discount strategies
- Improve inventory planning and control

---
