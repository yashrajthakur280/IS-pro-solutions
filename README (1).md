# IntelliStock – AI-Driven Inventory Optimisation & Demand Forecasting

A simple, professional inventory, billing and demand-forecasting tool for small retailers, supermarkets and wholesalers. It runs fully in the browser as a single static page, with no backend and no build step.

## Features
- **Login by business name** – no email or password. Each business keeps its own data on the device.
- **Setup flow** – enter total investment, add products and opening stock, then start billing.
- **Billing** – customer bills with discount, GST and payment mode. A bill deducts stock automatically and produces a printable tax invoice. Bills can be voided.
- **Purchase orders** – generate a PO invoice, send it via WhatsApp, and mark it received to add stock. Pending orders are counted so you don't reorder twice.
- **Sales analysis** – month-wise ranking of top and lowest sellers, plus a 12-month heatmap with best and weakest month per product.
- **AI demand forecasting** – each product is backtested against moving average, exponential smoothing and Holt trend, and the best model is used. Measured accuracy is shown per product.
- **Reorder recommendations** – EOQ, safety stock (selectable service level) and reorder point.
- **ABC analysis** – classification by annual consumption value.
- **Alerts** – critical, reorder, on-order and overstock warnings, with optional browser notifications.
- **Project & finance** – Gantt chart, budget, break-even, payback and ROI model.
- **CSV import and export** for backup and bulk upload.

## CSV format
```
name,category,stock,cost,price,lead,m1,m2,...,m12
```
`m1` to `m12` are units sold in the last 12 months (oldest to latest).

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. On vercel.com choose **Add New → Project** and import the repository.
3. Keep the defaults (Framework: Other, no build command) and click **Deploy**.

To run locally, open `index.html` in a browser.

## Data and privacy
All data is stored in the browser's `localStorage` on the device. Nothing is sent to a server. Use **Export CSV** to back up. There is no password, so anyone using the same browser can open the same business name.

## Forecasting method
Sales history is used month by month, ignoring the incomplete current month where possible. Forecast accuracy is measured by testing each model on the most recent months and is shown as `100 − WAPE`. A product needs at least 4 months of data to show an accuracy figure.

## Roadmap
User accounts and a cloud database (for example Supabase), barcode scanning, multi-store support and a PERT and risk matrix module.

## License
MIT
