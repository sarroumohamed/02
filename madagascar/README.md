# AfriVel Madagascar Calculator

A lightweight, static calculator for estimating the required selling price per piece and the import capital required for Madagascar.

## Run locally

Open `index.html` in any modern browser. No build tools, backend, account, or dependencies are required.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `afrivel-madagascar-calculator`).
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. GitHub Pages will publish the calculator at the URL shown in the Pages settings.

## Calculation rules

- Total product purchase = unit product cost × quantity.
- Total shipment weight (kg) = piece weight (g) × quantity ÷ 1,000.
- International shipping = total shipment weight × selected rate per kg.
- Import capital required = total product purchase + international shipping.
- Landed cost per piece = import capital required ÷ quantity.
- Required selling price per piece = landed cost per piece + ads cost per piece + $8 service fee + desired profit per piece.

The $8 service fee is included once per piece in the selling-price calculation, assuming one piece per delivered order. Shipping is calculated proportionally from the entered weight; no per-kg rounding or additional charges are applied.

## Shipping rates configured

### China
- Normal: $16/kg, 7–10 days
- Sensitive: $19/kg, 10–15 days
- Batteries: $20/kg, 15–20 days
- Express (normal products only): $19/kg, 3–5 days

### Dubai
- General merchandise: $16/kg, 13–18 days
- Parts, liquids, electronics without battery: $19/kg, 13–18 days
- Items with battery: $20/kg, 13–18 days
