# Project Directory Structure

The following is the complete folder and file structure of the **Resume & Cover Letter Builder** project:

```
📁 Project Root/
│
├── index.html               # Login & Registration Page
├── main.html                # Main Dashboard & Profile
├── resume-builder.html      # Resume Creation Page
├── resume-preview.html      # Resume Preview, Styling & Export
├── versions.html            # Resume Version Management
├── cover-letter.html        # Cover Letter Generator
├── admin.html               # Admin Dashboard (User Management)
├── dashboard.html           # Legacy User Dashboard (Optional)
│
├── README.md                # Project Overview & Usage Guide
├── SUMMARY.md               # Project Summary
├── architecture.md          # Detailed Architecture Explanation
├── SETUP.md                 # Setup and Running Instructions
├── DIRECTORY_STRUCTURE.md   # File Layout Description
│
└── (Optional assets if added)
    ├── /css                 # Stylesheets (if externalized)
    ├── /js                  # JavaScript files (if separated)
    ├── /images              # Images/Icons (if any)
    └── /assets              # Additional resources (if used)
```

## Notes:
- All HTML files contain inline styling and script logic.
- The project does **not** use any backend or external database.
- LocalStorage is used to store all user-related data.
- External libraries like `html2pdf.js` and `tsParticles.js` are loaded via CDN.

If you later organize the code into folders such as `/css`, `/js`, or `/images`, this document can be updated accordingly.

