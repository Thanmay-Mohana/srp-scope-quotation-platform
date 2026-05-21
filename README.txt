# SRP Scope & Quotation Platform

## Files
1. Code.gs - paste into Google Apps Script.
2. index.html - upload to GitHub Pages after adding your deployed Apps Script /exec URL.

## Current configuration
Google Sheet ID:
1dH-ZFfB8RVv832Nu2TfagjwnXIBMxG50Ofab9FFgIQc

Google Drive Folder ID:
1rKnEa8W6uynnjajSteuLYWlePxWb4h99

## Setup steps
1. Open your Google Sheet.
2. Go to Extensions > Apps Script.
3. Replace Code.gs with the provided Code.gs content.
4. Save.
5. Run setupDatabase once manually and authorise permissions.
6. Deploy > New deployment > Web app.
7. Execute as: Me.
8. Who has access: Anyone.
9. Copy the /exec URL.
10. Open index.html and replace:
   const SCRIPT_URL = "PASTE_YOUR_DEPLOYED_WEB_APP_URL_HERE";
11. Upload index.html to GitHub Pages.
12. Hard refresh the app with Ctrl + Shift + R.

## Sheet tabs required
Projects
Contractors
QuoteRequests
Quotes

The script will create/check headers automatically when setupDatabase runs.

## MVP coverage
- PM login
- Dashboard
- Project creation
- SOW upload to Drive
- SOW and client decision tracking
- Contractor display and filtering
- Send quote request emails
- Record received quotes
- Quote comparison
- Select winning contractor
