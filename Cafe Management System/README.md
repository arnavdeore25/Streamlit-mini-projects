# Smart Café Management System

A Streamlit-based café management application for managing menu items, customer orders, inventory, and sales reports. The app stores operational data in a local SQLite database.

## Features

- Dashboard with net revenue, completed orders, average order value, and stock alerts
- Menu item management for adding, updating, and deleting products
- Customer checkout with quantity selection and shopping-cart totals
- Automatic discounts for qualifying order totals
- Order history filters for customer, date, and status
- Order-detail inspection and completed-order cancellation
- Stock restoration when an order is cancelled
- Inventory filters based on category and stock status
- Restocking controls and low-stock indicators
- Date-range sales reports with category, daily-sales, status, and best-seller charts
- CSV export for sales reports

## Tech Stack

- Python
- Streamlit
- Pandas
- Matplotlib
- SQLite

## Database

The app automatically creates `cafe.db` in the project folder when it starts. It initializes three tables:

- `menu` — item names, categories, prices, and stock
- `orders` — customer and billing information
- `order_details` — item-level order details

Order placement and cancellation are handled as database transactions to keep stock, order details, and order status consistent.

## Discount Rules

| Order Total | Discount |
| --- | --- |
| ₹1,500 and above | 15% |
| ₹1,000 to ₹1,499.99 | 10% |
| ₹500 to ₹999.99 | 5% |
| Below ₹500 | 0% |

## Stock Status

| Stock | Status |
| --- | --- |
| 0 | Out of Stock |
| 1–5 | Critical Stock |
| 6–10 | Low Stock |
| Above 10 | Sufficient Stock |

## Run Locally

Run these commands from the repository root:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd "Cafe Management System"
streamlit run main.py
```

Open the local address shown by Streamlit, usually `http://localhost:8501`.

The app includes an initial menu and creates its database automatically. Keep `main.py`, `cafe.db`, and the `.streamlit` folder together when moving or backing up the project.
