# Hawaii Multi-Retail Decision Lab

A standalone browser-based pricing, promotion and POS simulator with three separate retailer workspaces: HouseMart, Ace Hardware and Ben Franklin Crafts.

## Run locally
1. Extract the ZIP.
2. Open the extracted folder in Visual Studio Code.
3. Install the **Live Server** extension if needed.
4. Right-click `index.html` → **Open with Live Server**.
5. Switch companies with the retailer selector in the upper-right corner.

The app now bundles its sample data in `data.js`, so you can open `index.html` directly in a browser (`file://`) or use VS Code Live Server. Keep `data.js` in the same folder as `index.html` and `app.js`. No Python, Node, build process or package installation is required.

## Seven tabs
1. Executive Overview
2. Pricing Lab
3. Promotion Lab
4. POS Explorer
5. Opportunity Finder
6. Island View
7. Executive Actions — executive summary, SKU scatter plots (price vs gross margin; sales vs gross profit), and next-step decision recommendations.

## Data files
Each retailer has separate `*_products.csv`, `*_stores.csv` and `*_pos_60d.csv` files in `data/`. The browser-ready `data.js` bundle mirrors these CSVs and is what the dashboard reads, avoiding browser fetch/CORS restrictions. The sample contains 60 days of synthetic POS activity, 8–10 fictionalized store locations and 16 SKUs per retailer. Assortments, prices, costs, store footprints and sales patterns differ by retailer.

## Important disclaimer
All data and outputs are synthetic examples, not actual HouseMart, Ace Hardware or Ben Franklin Crafts POS, cost, pricing, inventory, promotion or vendor-funding data. The businesses are not affiliated with or endorsing this demo. The pricing and promotion models are simplified heuristics, not validated forecasts or approved recommendations. Replace the demo files with authorized company data and validate assumptions before operational use.
