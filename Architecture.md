# Project Architecture Explanation

This project is a web-based Resume & Cover Letter Builder that uses HTML, CSS, and JavaScript with LocalStorage for data persistence. Below is a detailed breakdown of the architecture and each file's role, written as if authored by the student.

## 1. index.html – Authentication Page

This is the entry point of the project where users can log in, register, or access the admin login. User information such as name, email, and password is stored in LocalStorage. Successful login redirects the user to the main dashboard. Admin login is handled separately using predefined credentials.

## 2. main.html – User Dashboard and Profile

After logging in, the user is taken to main.html, which acts as a central dashboard. It displays user information (name, email, resume count) and includes navigation to other modules like resume building, preview, cover letter generation, and version management. User details are fetched from LocalStorage based on the logged-in user.

## 3. resume-builder.html – Resume Creation Module

This page allows users to input personal information, education, experience, skills, and job description. The interface includes animated backgrounds using tsParticles and CSS effects. All entered data is saved into LocalStorage under 'resumeData'. This file is responsible for collecting and preparing the data used in preview and cover letter generation.

## 4. resume-preview.html – Resume Preview and Analysis

This module fetches data from LocalStorage and displays it in different resume templates. Users can choose from Elegant, Modern, Classic, or Creative layouts. The page also supports resume analysis, ATS check, and PDF export using html2pdf.js. It includes visual animations and navigation options to other parts of the app.

## 5. versions.html – Resume Version Management

This page allows users to save multiple versions of their resumes. Users can create, update, delete, import, and export JSON versions. Saved versions are stored in LocalStorage using the key 'rb_versions_v1'. Selecting a version loads it back into the resume builder.

## 6. cover-letter.html – Cover Letter Generator

The cover letter page generates a customized cover letter based on the user’s resume data. The user can select a tone (formal, confident, or neutral), and the system generates the content dynamically. It also offers options to copy the letter or download it as a PDF.

## 7. admin.html – Admin Dashboard

This module is dedicated to admin users. It displays the list of registered users, their email addresses, and how many resumes they have created. Admins can delete users directly from LocalStorage. Unauthorized access is blocked by checking 'adminLoggedIn' in LocalStorage.

## 8. dashboard.html – Legacy User Dashboard

This is an older version of the dashboard. It contains links for resume building and analysis and a simple profile alert popup. While still present in the project, it can be considered optional or outdated as main.html replaces it.

## Data Storage (LocalStorage Usage)

The project does not use any backend or external database. All data is saved on the client side:

* 'users'          → list of registered users
* 'loggedIn'       → currently logged user email
* 'currentUserData' → active user details
* 'resumeData'     → draft or generated resume
* 'rb_versions_v1' → saved resume versions

## Technologies Used

* HTML5 for page structure
* CSS3 for layout and styling
* JavaScript for interactivity and data handling
* LocalStorage for persistence
* html2pdf.js for PDF export
* tsParticles.js for visual effects

## Navigation Flow

1. index.html → Login/Register → main.html
2. From main.html:

   * resume-builder.html
   * resume-preview.html
   * cover-letter.html
   * versions.html

Admin Flow: index.html → admin credentials → admin.html

## Conclusion

This project is completely client-side with modular HTML pages. Each page performs a specific function, and LocalStorage handles all data management. The architecture ensures easy navigation, clear data flow, and a smooth user experience without requiring a backend server.
