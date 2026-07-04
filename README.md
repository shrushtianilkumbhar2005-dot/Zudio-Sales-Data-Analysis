# Zudio Sales Data — Exploratory Data Analysis

Exploratory data analysis of sales performance across Zudio retail stores in India — covering store, city, category, clothing type, monthly, and staffing trends.

## Dataset

`data/Zudio_sales_data.csv` — 7,899 rows, 28 columns, including store details (location, type, size, staff count), order details (date, product, price, quantity), and customer information.

## Key Insights

- **Store type:** Rented stores generate marginally higher total sales than owned stores.
- **Top cities:** Jalna, Mysuru, and Jammu lead in total sales.
- **Category split:** Fairly even across Kids, Women, and Men — no single category dominates.
- **Clothing type:** Dresses, Skirts, and Pants are the top-selling clothing types.
- **Seasonality:** October is the peak sales month; December is the lowest.
- **Average sale value:** ~₹1,754 per unit sold.
- **Customers:** 7,870 unique customers across 7,899 orders.

## Project Structure

```
├── data/
│   └── Zudio_sales_data.csv
├── notebooks/
│   └── EDA.ipynb
├── requirements.txt
└── README.md
```

## How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook notebooks/EDA.ipynb
   ```

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn

## Next Steps

- Add correlation analysis between staff count and sales per store.
- Break down seasonality by category (e.g., does Kids' clothing peak in different months than Men's?).
- Add a simple sales forecast for the next quarter.
