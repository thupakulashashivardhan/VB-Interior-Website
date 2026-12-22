# VB Interior Cupboards Work Designs

A responsive modular web catalog and dealer dashboard for showcasing custom cupboard designs, full uncropped photos, and exact per-design pricing (₹), with direct WhatsApp and link sharing.

## Folder Structure
```text
vb-interior-cupboards/
├── index.html          # Main structure (Customer Showroom + Dealer Dashboard)
├── css/
│   └── style.css       # Warm luxury theme, responsive layout, modals & tables
├── js/
│   └── app.js          # Photo compression, localStorage CRUD, filters & WhatsApp share
└── README.md           # Setup & GitHub Pages guide
```

## Features
- **Customer Showroom**: Category filters, full uncropped photo view (`object-fit: contain`), detail modal, and callback inquiry form.
- **Dealer Dashboard**: Upload cupboard photos, set/edit exact prices (₹), track customer inquiries, and share individual designs or the full catalog via WhatsApp.

## Live Hosting (GitHub Pages)
1. Upload all files maintaining the folder structure (`index.html`, `css/style.css`, `js/app.js`, `README.md`) to a public GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
