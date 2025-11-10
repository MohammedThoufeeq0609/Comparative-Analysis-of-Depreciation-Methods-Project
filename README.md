# Financial Depreciation Calculator & Comparative Analysis

## Project Overview

This project provides a comparative analysis of two critical accounting methods for asset depreciation: **Straight-Line** and **Diminishing Balance**. Developed primarily in **Microsoft Excel**, the calculator automatically generates year-by-year depreciation schedules, allowing for direct comparison of the financial impact of each method.

The goal is to provide a clear, practical demonstration of how different depreciation approaches affect an asset's book value and annual expense reporting, informing strategic financial and tax decisions.

## Key Project Objectives

The project addresses the following financial and analytical requirements:

1.  **Method Implementation:** Accurately calculate annual depreciation using both the **Straight-Line** (constant expense) and **Diminishing Balance** (accelerated expense) formulas.
2.  **Schedule Generation:** Generate a comprehensive, year-by-year schedule detailing annual depreciation expense, accumulated depreciation, and the residual book value for a given asset.
3.  **Comparative Insight:** Analyze and visualize how the two methods create different expense profiles over an asset's useful life.
4.  **Actionable Recommendations:** Provide data-driven recommendations on which method is appropriate based on asset utility (e.g., consistent utility vs. rapid obsolescence).

## Technical Implementation

* **Primary Tool:** **Microsoft Excel** (or Google Sheets for cloud-based demonstration).
* **Key Excel Functions:** Utilized financial and mathematical functions to automate depreciation calculations.
    * `SLN` or manual formula for Straight-Line calculation.
    * `DB` or the `Rate` formula for Diminishing Balance calculation.
    * **Data Tables and Pivot Tables** (implied) for scheduling and summarizing results.
* **Methodology:** The calculator requires five core inputs: **Asset Price, Scrap Value, Estimated Life Span, Rate of Depreciation (for DB), and Additional Asset Cost**.

## Core Financial Insights

The comparative analysis reveals key differences that drive financial strategy:

* **Straight-Line Method:** Offers **predictable budgeting** due to consistent annual depreciation, best suited for assets with uniform utility (e.g., buildings).
* **Diminishing Balance Method:** Provides **accelerated depreciation**, resulting in higher tax advantages in the early years and better matching of expense to the asset's early high usage/rapid technological decline (e.g., IT hardware).
* **Book Value Curve:** The analysis clearly shows the Straight-Line book value declining uniformly, while the Diminishing Balance book value curve is **steep initially, then flattens**.

## Repository Contents

| File Name | Description |
| :--- | :--- |
| `Depreciation Calculator Excel.xlsx - Depreciation Calculator.csv` | The output data from the Excel spreadsheet, detailing all the inputs, parameters, and the year-by-year depreciation schedules for both methods. |
| `Depreciation Calculator Demonstration.pdf` | The final report and presentation, detailing the definition of depreciation, the formulas used, the key findings, and final recommendations. |

