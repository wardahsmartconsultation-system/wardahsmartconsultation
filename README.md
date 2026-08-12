# Wardah Smart Consultation — Production Package

This package follows the supplied SRS and latest Excel catalog. It contains no demo accounts or dummy consultation records.

## Frontend
Static Vercel-compatible web app. Product images are bundled under `assets/products` and mapped by Product ID.

## Backend
Google Apps Script backend uses the supplied Google Drive folder as root and creates a Google Sheets database inside it. Deploy `backend/Code.gs` as a Web App, run `setup_()` once, then paste the Web App URL into the app's Backend Configuration on the login page.

## Important
The application is production-oriented, but the Google Apps Script deployment and authorization must be performed in the owner's Google account. Do not put Google credentials in the frontend.
