# The Predictability Paradox: Decoding the "Maotai Anomaly" 🍶📈

**Project Type:** Financial Analysis / Statistical Learning
**Tech Stack:** Python, Pandas, Scikit-learn, Matplotlib

## 🧐 The Research Question
Can standard financial metrics (ROA and Debt) predict future profitability (ROE) in the Chinese liquor industry?

## 💡 Key Finding: "The Stability Paradox"
Using a Linear Regression model on panel data (2016-2024), I discovered a striking anomaly:
* **Growth Firms (e.g., Shanxi Fenjiu):** High predictability ($R^2 \approx 0.92$), suggesting performance is driven by capital inputs.
* **Market Leader (Kweichow Maotai):** Low predictability ($R^2 \approx 0.24$) but **extremely low prediction error**.
* **Conclusion:** Maotai's performance has decoupled from traditional financial levers, behaving more like a bond than a stock. This is not a model failure, but a detection of its "Moat-driven Stability."

## 📂 Project Structure
* `notebooks/`: Contains the Jupyter Notebook with full analysis.
* `data/`: The dataset used for regression.
* `figures/`: Generated plots (Residual Analysis, etc.).
* `Maotai_Research_Paper.pdf`: The final research paper.

## 🚀 How to Run
1.  Clone the repo.
2.  Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3.  Run `notebooks/regression.ipynb`.