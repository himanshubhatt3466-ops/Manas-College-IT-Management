# Manas College – Computer & IT Asset Management System

A GitHub Pages-compatible, no-Node.js asset management website.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Sign in with the initial credentials below.

## Initial admin login
- Username: `admin`
- Password: `Manas@123`

Immediately change the password from **Admin Settings**.

## Publish on GitHub Pages
1. Create a new GitHub repository (for example `manas-college-it-assets`).
2. Upload `index.html`, `style.css`, `app.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Features
- Dashboard with total, working, non-working and under-repair asset counts.
- Computer, CPU, monitor, camera, printer, UPS, networking and other asset inventory.
- Purchase date, price, serial number, warranty years and expiry.
- Repair register with vendor, sent date, cost, return date and status.
- Student usage log with student name/ID, asset, date, duration and purpose.
- CSV reports for assets, repairs and usage.
- Full JSON backup and restore.
- Changeable admin password.

## Important local database limitation
This version stores data in browser `localStorage`. It is local to the browser profile and device. GitHub Pages only hosts the app; it does **not** synchronize records between computers or users. Open the site on the same device/browser to see the same records. Download JSON backups regularly and keep them safely. Clearing browser data can erase records.

The login is a basic client-side gate, not enterprise-grade security. Anyone with access to the browser developer tools or source code may bypass it. Do not store sensitive personal information. For secure multi-user access, a server-side authentication and database service would be required.

## Warranty
If you enter a purchase date and warranty duration but leave warranty expiry blank, the app calculates the expiry date automatically.
