# FoodCost Pro – PWA starter

A local-first recipe costing and pricing PWA prototype.

## Run locally
Because service workers require HTTPS or localhost, run a local static server from this folder, for example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `foodcost-pro`).
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, choose Deploy from a branch.
4. Select `main` and `/ (root)`, then Save.
5. Open the published HTTPS URL. On iPhone, use Share → Add to Home Screen. On Android, use the browser install option.

## Included in this prototype
- Materials with purchase quantity, unit, currency and calculated unit cost.
- Recipes that combine direct materials and saved sub-recipes.
- Recipe yield and batch/unit ingredient costing.
- Overhead allocation using total expenses divided by planned output units.
- Margin and markup selling-price calculations.
- USD/ZAR conversion using a manually maintained exchange rate.
- Dashboard, CSV report and JSON backup/restore.
- IndexedDB local persistence and service-worker offline caching.

## Important limitations before commercial use
- Data is stored only in the current browser/device. Export backups regularly.
- No account login, cloud sync, multi-user access, tax/VAT, stock ledger, supplier purchase orders or sales integration yet.
- The overhead allocator is a simple business-wide average. For better accuracy, assign expenses to production groups or use time/usage-based allocation.
- Recipe edits use current material prices for recalculated costs. Keep dated snapshots if you need historical cost audit trails.
- Verify exchange rates and supplier prices before making purchasing or selling decisions.

## Currency and costing rules
- Materials are costed in their purchase currency and converted into the recipe currency using the saved USD/ZAR rate.
- Margin price = full unit cost / (1 - margin percentage).
- Markup price = full unit cost × (1 + markup percentage).
- Supported measurement conversions: kg/g, L/ml, unit/each/dozen (dozen purchase pack).
