# Project Summary

This is a fully client-side **Resume and Cover Letter Builder** built using **HTML, CSS, and JavaScript**, with all user data stored in the browser using **LocalStorage**. The system provides tools for creating, editing, previewing, and exporting resumes, as well as generating cover letters.

## ✅ Key Features
- User Registration & Login
- Resume Builder with input sections
- Cover Letter Generator (tone-based)
- Resume Preview with multiple templates
- PDF Export using html2pdf.js
- Version Management (Save, Update, Import, Export)
- Profile View & Basic Stats
- Admin Dashboard for managing users

## ✅ Technology Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Storage:** LocalStorage (no backend or server)
- **Libraries Used:**
  - html2pdf.js for PDF generation
  - tsParticles.js for animations

## ✅ File Overview
```
index.html              → Authentication (Login & Register)
main.html               → Dashboard & Profile
resume-builder.html     → Resume creation
resume-preview.html     → Templates, PDF export, analysis
versions.html           → Manage saved resumes
cover-letter.html       → Generate cover letters\admin.html              → Admin panel\dashboard.html          → Legacy user dashboard
architecture.md         → Detailed architecture documentation
README.md               → Project overview and structure
SUMMARY.md              → Project summary
```

## ✅ Data Storage
All data is saved using **LocalStorage**:
- `users` → Registered users
- `loggedIn` → Active session
- `resumeData` → Current resume
- `rb_versions_v1` → Saved versions

## ✅ Navigation Flow
1. `index.html` → Login/Register → `main.html`
2. From Dashboard:
   - Resume Builder
   - Preview & Analysis
   - Cover Letter
   - Versions
3. Admin Login → `admin.html`

## ✅ Purpose
This project is designed for academic and practical use, demonstrating how a complete resume management system can be built entirely on the **client side** without any backend.

It showcases modular architecture, clean UI, and local persistence, making it easy to use, modify, and extend.