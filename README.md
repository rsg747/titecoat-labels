# TiteCoat Label Printer

Internal web app for TiteCoat Flooring employees to open and print bucket labels.

## What it is

A single-page static site. Employees open it on any device, tap the label they
need, and the browser opens the PDF with a Print button.

- **Part A** labels (big and small)
- **Part B HARDENER** labels (big and small)
- Eagle recanner color labels — coming later

## File layout

```
label-app/
├── index.html         # the app
├── labels/            # the printable PDFs
│   ├── TiteCoat_A_label_big.pdf
│   ├── TiteCoat_A_label_small.pdf
│   ├── TiteCoat_B_label_big.pdf
│   └── TiteCoat_B_label_small.pdf
├── assets/            # reserved for future art
├── .nojekyll          # tells GitHub Pages to serve files as-is
└── README.md
```

## Hosting on GitHub Pages

The app is designed to run as a GitHub Pages static site. Any GitHub account
works — pick one that is **not** tied to any other business or employer.

### One-time setup

1. Create a new GitHub repo named `titecoat-labels` (any name works).
   - Make it **Private** if you only want internal use. GitHub Pages works on
     private repos for paid (Pro / Team) accounts. For free accounts, make the
     repo **Public** — only people with the exact URL will find it.
2. Upload every file in this folder to the repo root (drag-and-drop in the
   browser is easiest).
3. Go to **Settings → Pages**. Under "Source" pick the `main` branch and `/ (root)`
   folder. Save.
4. GitHub gives you a URL like `https://YOUR_USERNAME.github.io/titecoat-labels/`.
   That's the link you share with employees.

### Updating a label

1. Replace the PDF in `labels/` with the new version (same filename).
2. Commit the change — GitHub Pages redeploys in under a minute.

### Adding color labels later

Drop the PDFs into `labels/`, then edit `index.html` to swap the "Coming soon"
block for a grid of color buttons. The pattern is the same as the Part A / B
cards.

## Printing tips for employees

- **Big labels** → load 8.5 × 5.5 half-sheet adhesive paper, print at 100% scale.
- **Small labels** → load quarter-sheet (4-up) adhesive paper, print at 100%.
- Always confirm "Actual size" (not "Fit to page") in the print dialog — scaling
  will throw off the perforation alignment.
- For color GHS pictograms, print in **color**. All text prints fine in B&W.

## Not affiliated with anything else

This project is TiteCoat Flooring LLC internal only.
