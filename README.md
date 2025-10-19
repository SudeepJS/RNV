# Resume & Cover Letter Builder

This project is a client-side web application that allows users to build resumes, generate cover letters, manage multiple versions, and preview/export their documents. It is built using **HTML, CSS, and JavaScript**, and stores all data in the browser using **LocalStorage**.

## ✅ Features

* User Registration & Login
* Admin Dashboard
* Resume Builder with animated UI
* Resume Preview & Multiple Templates
* ATS-style Resume Analysis
* PDF Export (using html2pdf.js)
* Version Management (Create, Update, Import, Export)
* AI-based Cover Letter Generator
* Profile View & Basic Stats

## ✅ Technologies Used

* HTML5
* CSS3
* JavaScript (Vanilla JS)
* LocalStorage (Client-side Database)
* html2pdf.js (PDF Export)
* tsParticles.js (Animations/UI FX)

## ✅ Project Structure

```
├── index.html              # User & Admin Login/Registration
├── main.html               # Main User Dashboard & Profile Page
├── resume-builder.html     # Resume Creation Page
├── resume-preview.html     # Resume Styling, Preview, Export & Analysis
├── versions.html           # Resume Version Manager
├── cover-letter.html       # AI Cover Letter Generator
├── admin.html              # Admin Panel for User Management
├── dashboard.html          # Legacy/Alternate Dashboard (optional)
├── architecture.md         # Detailed Project Architecture (Documentation)
└── README.md               # Project Overview & Setup Instructions
```

## ✅ How Data is Stored

All user data is stored locally using the browser’s LocalStorage:

* `users` → List of registered users
* `loggedIn` → Active user session
* `currentUserData` → Info of logged-in user
* `resumeData` → Current resume draft
* `rb_versions_v1` → Saved resume versions

No backend or database is required to run the project.

## ✅ How to Run the Project

1. Download or clone the project folder.
2. Open `index.html` in a browser (Chrome recommended).
3. Register or log in to access the dashboard.
4. Navigate through modules using the provided buttons.

No server setup is required since the entire project runs locally.

## ✅ Admin Access

Use the following default admin credentials:

```
Email: admin@site.com
Password: admin123
```

The admin can view and delete users via **admin.html**.

## ✅ Future Enhancements

* Backend Integration (Node.js / Django / Firebase)
* Export to Word format
* User profile photo upload
* Multi-language support
* Email-based authentication

## ✅ License

This project is made for educational and academic purposes. You may modify or extend it as per your needs.

---

Feel free to update this README as you add more features or deploy the project!
