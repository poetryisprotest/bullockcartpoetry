# Bullock Cart Poetry Portal

This repository publishes a read-only static mirror of the Bullock Cart Poetry Google Apps Script dashboard.

- Public domain: https://www.bullockcartpoetry.com
- Source of truth: the Google Apps Script deployment URL in `scripts/bullockcart_capture.py`
- Refresh cadence: approximately every 10 minutes
- Static output: `site/index.html`

The capture visits the four dashboard tabs (Live Lineup, Past Events Archive, Star & Poop Policy, About), combines their rendered content, and publishes the result through GitHub Pages.

Bookings, attendance changes and other administration remain on the original Apps Script workflow. This public mirror does not create or store new bookings or payments.

## GitHub Pages setup

In repository Settings → Pages:
1. Set Build and deployment → Source to **GitHub Actions**.
2. Set Custom domain to **www.bullockcartpoetry.com** and save.
3. Enable Enforce HTTPS when GitHub makes it available.

The custom domain must be set in repository settings. The `CNAME` files in this repository are retained as reference metadata; they do not configure a custom domain for a custom GitHub Actions publishing workflow.

The source dashboard is captured on a schedule. GitHub may delay scheduled workflow starts, so ten minutes is approximate rather than an exact freshness guarantee.
