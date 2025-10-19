# Project Setup Guide

This guide explains how to run and use the Resume & Cover Letter Builder project. Since it is a fully client-side application, no server or database setup is required.

## ✅ 1. Requirements
You only need the following:
- A web browser (Chrome, Edge, Brave, Firefox, etc.)
- The project folder with all HTML, CSS, and JS files

No installation of Node.js, Python, or any backend is required.

## ✅ 2. Folder Structure
Make sure the project files are placed together like this:
```
├── index.html
├── main.html
├── resume-builder.html
├── resume-preview.html
├── versions.html
├── cover-letter.html
├── admin.html
├── dashboard.html
├── architecture.md
├── README.md
├── SUMMARY.md
└── SETUP.md
```

## ✅ 3. How to Run the Project
You can run the project in two simple ways:

### ✅ Option 1: Open Directly
1. Go to the project folder
2. Double-click on `index.html`
3. It will open in your default browser

### ✅ Option 2: Use Live Server (Optional)
If you use VS Code or similar tools:
1. Open the folder in VS Code
2. Right-click on `index.html`
3. Click **“Open with Live Server”**

## ✅ 4. Login & Registration
### ✅ Normal User
1. Open `index.html`
2. Register using name, email, and password
3. Login using the same credentials
4. You will be redirected to `main.html`

### ✅ Admin Login
Use the default admin credentials:
```
Email: admin@site.com
Password: admin123
```
This opens `admin.html` for managing users.

## ✅ 5. LocalStorage Usage
The project uses browser LocalStorage to store:
- Users
- Login session
- Resume data
- Saved versions

To clear all data:
- Open browser **Developer Tools → Application → LocalStorage → Clear**

## ✅ 6. Navigation Flow
```
index.html → main.html →
  ├─ resume-builder.html
  ├─ resume-preview.html
  ├─ cover-letter.html
  └─ versions.html
Admin: index.html → admin.html
```

## ✅ 7. Export & Import
- Resume and cover letters can be exported as PDF (html2pdf.js)
- JSON files can be imported/exported using `versions.html`

## ✅ 8. Troubleshooting
| Issue | Solution |
|-------|----------|
| Page not loading | Open in a browser, not editor |
| Resume not showing | Ensure you're logged in and saved resume data |
| Admin not accessible | Use correct admin credentials |
| Data missing | Check LocalStorage or clear and restart |
| PDF not downloading | Allow popups and file permissions |

## ✅ 9. No Server Needed
You do **not** need:
- XAMPP / WAMP
- Node.js
- PHP / Python / Django
- Database setup

Everything works **offline and locally**.

## ✅ 10. Ready for College Submission ✅
You can include:
- SUMMARY.md
- README.md
- architecture.md
- SETUP.md
in your college report or viva documentation.

If you want installation screenshots, deployment steps, or a video walkthrough, just ask!