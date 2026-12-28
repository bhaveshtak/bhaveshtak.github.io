# Cloud Portfolio Builder 🚀

A multi-user **Portfolio & Resume Builder** web application built with **HTML, CSS, JavaScript**, and **Firebase (Authentication + Firestore)**. Users can sign up, create and manage their own live resume profiles, showcase projects and achievements, export to PDF, and share a public resume link.

🔗 **Live Demo:** [https://bhaveshtak.github.io](https://bhaveshtak.github.io)

---

## ✨ Features

- **User Authentication:** Secure Email/Password Sign Up and Login powered by Firebase Auth.
- **Personal Profile Dashboard:** Edit full name, role/tagline, college & year, skills, summary, GitHub/LinkedIn links, and achievements.
- **Project Showcase:** Add or remove multiple projects with descriptions and live/GitHub links.
- **Shareable Public Resume:** Generate and copy a unique public link (`?uid=<USER_ID>`) that anyone can view without logging in.
- **Dark / Light Mode:** Built-in theme toggle saved in local storage.
- **Print / Export to PDF:** Clean print-friendly layout to download resumes directly as a PDF.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend / Database:** Firebase Authentication & Cloud Firestore
- **Hosting:** GitHub Pages / AWS S3 (Static Website Hosting)

---

## ⚙️ Setup & Deployment Guide

1. **Clone this repository:**
   ```bash
   git clone https://github.com/bhaveshtak/bhaveshtak.github.io.git
   cd bhaveshtak.github.io
   ```

2. **Configure Firebase:**
   - Create a project on the [Firebase Console](https://console.firebase.google.com/).
   - Enable **Authentication → Email/Password**.
   - Create a **Cloud Firestore** database.
   - Register a Web App and copy your `firebaseConfig` object.
   - Paste your config keys inside `index.html`.

3. **Set Firestore Security Rules:**
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /profiles/{userId} {
         allow read: if true;
         allow write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

4. **Deploy:**
   - Push changes to your GitHub repository to host on **GitHub Pages**, or upload `index.html` to an **AWS S3** bucket with Static Website Hosting enabled.
   - Add your live domain under **Firebase Console → Authentication → Settings → Authorized domains**.

---

## 👤 Author

**Bhavesh Tak**  
1st-Year B.Tech Student, Poornima Institute of Engineering and Technology, Jaipur  
Aspiring Cloud Computing & DevOps Engineer  

- **GitHub:** [@bhaveshtak](https://github.com/bhaveshtak)
- **LinkedIn:** [Bhavesh Tak](https://www.linkedin.com/in/bhavesh-tak-81859a42b)
