# INTERNAL REPORT: AI-Driven Supply Chain Optimization 🏭

![Status](https://img.shields.io/badge/STATUS-CONFIDENTIAL-red?style=for-the-badge)
![Domain](https://img.shields.io/badge/SECTOR-FMCG%20%2F%20HPC-blue?style=for-the-badge)
![Impact](https://img.shields.io/badge/COST%20SAVING-32.6%25-brightgreen?style=for-the-badge)

> **PROJECT CODENAME:** Dynamic Safety Stock (DSS-AI)  
> **TARGET FACILITY:** Liquid Filling Lines (Detergent/HPC)  
> **OBJECTIVE:** Minimize inventory holding costs without compromising the 95% Service Level Agreement (SLA).

---

## 1. Executive Summary

Traditional inventory management relies on static formulas (EOQ) that inflate safety stocks to buffer against demand uncertainty. This simulation demonstrates that by replacing statistical variance with **AI-Driven Demand Forecasting (XGBoost)**, we can dynamically adjust stock levels based on future needs rather than past fears.

**Key Outcome:** The pilot study indicates a potential **32.6% reduction in average inventory levels**, directly unlocking working capital while maintaining zero stock-outs during the simulation period.

---

## 2. Methodology & Architecture

### The Problem: The Cost of Uncertainty
In high-volume manufacturing (e.g., Omo/Domestos lines), raw material demand fluctuates due to seasonality and production shifts. Traditional engineering calculates Safety Stock using standard deviation of *historical demand*:

*Result:* Warehouses are overstocked to prevent line stoppages.

### The Solution: AI-Powered Precision
We utilized a Gradient Boosting Machine (XGBoost) to predict consumption. By using the model's **Root Mean Squared Error (RMSE)** instead of raw demand deviation, we reduce the "uncertainty factor" in the safety stock equation:

`$$Safety Stock_{AI} = Z \times \mathbf{RMSE_{model}} \times \sqrt{Lead Time}$$`

---

## 3. Performance Analysis

### A. Forecast Accuracy
The model successfully captured weekly seasonality and trend shifts in raw material consumption (SLES/Surfactants).

![Demand Forecast](reports/figures/forecast_vs_actual.png)
*Figure 1: AI Model (Orange) tracking actual consumption (Blue) with an RMSE of 4.62 kg.*

### B. Inventory Optimization (The Business Impact)
The chart below illustrates the "Green Zone" — the excess inventory that traditional methods hold but AI eliminates.

![Inventory Optimization](reports/figures/inventory_optimization.png)
*Figure 2: Comparison of Traditional Policy (Grey) vs. AI Policy (Green). The shaded area represents cost savings.*

| Metric | Traditional Policy (Static) | AI-Driven Policy (Dynamic) | Improvement |
| :--- | :--- | :--- | :--- |
| **Avg. Inventory Level** | ~52.4 kg | ~35.3 kg | **🔻 32.6% Reduction** |
| **Service Level** | 95% | 95% (Maintained) | ✅ No Change |
| **Stock-Out Events** | 0 | 0 | ✅ Safe |
| **Holding Cost Score** | High | Optimized | **💰 Cost Saving** |

---

## 4. Technical Implementation

This simulation was built using a robust Python data science stack, designed for scalability in industrial environments.

* **Core Engine:** XGBoost (Gradient Boosting for Time Series)
* **Data Processing:** Pandas (Vectorized Operations for high-speed ETL)
* **Optimization Logic:** Custom implementation of *Dynamic Safety Stock* formulas.

### Reproduction Steps
For technical audit or reproduction of these results:

```bash
# 1. Clone the repository
git clone [https://github.com/MEK-0/Industrial-AI-Inventory-Optimization.git](https://github.com/MEK-0/Industrial-AI-Inventory-Optimization.git)

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the optimization simulation
python notebooks/3_Safety_Stock_Optimization.ipynb
```
---

## 5. Strategic Recommendation
* Based on the simulation results, transitioning from Static Safety Stock to AI-Dynamic Safety Stock is recommended for high-volume raw materials (Class A items). This shift will:

* Free up warehouse space.

* Reduce capital tied up in stock.

* Modernize the supply chain planning process.
