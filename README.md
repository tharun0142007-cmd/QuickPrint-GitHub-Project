# QuickPrint — Xerox Shop Website

A responsive frontend prototype for an online Xerox and printing shop, built with HTML, CSS and JavaScript.

## Folder structure

```text
QuickPrint-GitHub-Project/
├── index.html          # GitHub Pages entry point
├── README.md
├── HTML/
│   ├── index.html      # Customer website
│   └── admin.html      # Admin dashboard
├── CSS/
│   └── style.css       # Website styling
└── JS/
    ├── app.js          # Customer-side functionality
    └── admin.js        # Admin dashboard functionality
```

## Run locally
1. Open this folder in VS Code.
2. Install the Live Server extension.
3. Right-click `HTML/index.html` and choose **Open with Live Server**.
4. Use **Admin login** on the customer page to open the demo admin dashboard.

Demo admin login:
- Email: `admin@quickprint.demo`
- Password: `print1234`

## Upload to GitHub
Open the terminal in this main folder and run:

```bash
git init
git add .
git commit -m "Add QuickPrint Xerox shop website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/QuickPrint-Xerox-Shop.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Important prototype limitations
This is a frontend-only demonstration. It stores order metadata in the current browser's localStorage; it does not transfer document contents or synchronise orders between customer and admin devices. The demo login is not secure. Approving an order does not start a physical printer, and displaying a UPI QR does not verify payment.

A production version needs secure authentication, a backend and database, private document storage, real-time notifications, verified payment handling, and a trusted print service running on the shop computer to communicate with the printer.
