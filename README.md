<p align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=200&section=header&text=REVHIRE%20P2&fontSize=45&fontColor=ffffff&animation=fadeIn&fontAlignY=35"/> </p> <p align="center"> <b>💼 Full-Stack Monolithic Job Portal Web Application</b><br> <i>Revature Training Program | Phase 2 Project | PES Mandya Batch</i> </p> <p align="center"> <a href="https://github.com/RevHire-Team"> <img src="https://img.shields.io/badge/Organization-RevHire%20Team-black?style=for-the-badge&logo=github"/> </a> <img src="https://img.shields.io/badge/Status-Active%20Development-blue?style=for-the-badge"/> <img src="https://img.shields.io/badge/Architecture-Layered%20Monolithic-orange?style=for-the-badge"/> </p>

---

# 🛍️ Welcome to RevHire P2 WebApplication
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FBoneelli%2FRevHire_WebApplication.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2FBoneelli%2FRevHire_WebApplication?ref=badge_shield)


RevHire P2 is a full-stack monolithic job portal web application developed as part of the Revature Training Program (Phase 2) by the PES Mandya Batch.

The platform connects Job Seekers and Employers, enabling structured resume creation, advanced job search, job application tracking, employer dashboards, and real-time notifications using enterprise-level development practices.

🔗 Organization: https://github.com/RevHire-Team

---

# 🚀 Tech Stack & Tools

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring%20MVC-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
  <img src="https://img.shields.io/badge/Oracle%20DB-F80000?style=for-the-badge&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/JDBC-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white"/>
  <img src="https://img.shields.io/badge/JUnit-25A162?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Mockito-FFCA28?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/JaCoCo-BB0000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white"/>
</p>

---

# 🏗️ Architecture & Design

✨ Enterprise-Level System Design:

- Layered Monolithic Architecture  
- MVC (Model-View-Controller) Design Pattern  
- Secure Authentication & Role-Based Access Control  
-  Oracle Database with PL/SQL Integration  
- Logging & Exception Handling  
- CI/CD Integration using Jenkins  
- Automated Testing & Code Quality Enforcement  
- SonarQube, PMD, Checkstyle & JaCoCo Integration  

---

# 👤 Job Seeker Functionalities

- Registration & Secure Login
- Structured Resume Builder:  
    - Objective
    - Education
    - Experience
    - Skills
    - Projects
    - Certifications
-  Resume Upload (PDF/DOCX – max 2MB)
-  Advanced Job Search with Dynamic Filters  
-  One-Click Job Application 
-  Application Status Tracking  
-  Withdraw Applications
-  Save Jobs to Favourites
-  In-App Notifications
-  Profile Management

---

# 🏢 Employer Functionalities

- Company Registration & Authentication  
- Create & Manage Job Postings
- Edit, Close, Reopen, Delete Jobs  
- View Applicant Details  
- Shortlist / Reject Applications
- Add Internal Notes
- Filter Applicants by Skills & Experience
- Employer Dashboard:
   - Total Jobs
   - Active Jobs
   - Total Applications
   - Pending Reviews

---

# 🧰 Core Modules

- Authentication & Account Management  
- Resume Management System  
- Job Posting & Application Workflow  
- Employer Dashboard & Statistics 
- Notification System  
- Role-Based Access Control
- Exception Handling & Validation

---

# 👥 Group Members 

<p align="center">

<a href="https://github.com/AmeerShaikh2MM21CS004">

[//]: # (  <img src="https://github.com/shanthankumar05.png" width="80" style="border-radius:50%;" />)
</a>
<a href="https://github.com/Ranaprathap19">

[//]: # (  <img src="https://github.com/Akshaya150803.png" width="80" style="border-radius:50%;" />)
</a>
<a href="https://github.com/AnumandlaManashwini">

[//]: # (  <img src="https://github.com/Mutluru-Prashanth.png" width="80" style="border-radius:50%;" />)
</a>
<a href="https://github.com/Dharmagithubit">

[//]: # (  <img src="https://github.com/GunashreeB02.png" width="80" style="border-radius:50%;" />)
</a>
<a href="https://github.com/Damarkeswar">

[//]: # (  <img src="https://github.com/abdulkareemmomin.png" width="80" style="border-radius:50%;" />)
</a>

</p>

<p align="center">
  <b>Ameer Shaikh</b> • 
  <b>Rana Prathap</b> • 
  <b>AnumandlaManashwini</b> • 
  <b>Dharmashri</b> • 
  <b>Damarkeswara Reddy Siripireddy</b>
</p>



---

📂 Project Structure

````
src
├── main
│    ├── java/com/RevHire
│    │     ├── controller
│    │     ├── service
│    │     ├── repository
│    │     ├── entity
│    │     ├── security
│    │     ├── dto
│    │     ├── config
│    │     └── exception
│    └── resources
│
└── test
└── java/com/RevHire
├── controller
├── service
└── repository
````

# 📂 Repository Information

- 🔗 Organization: https://github.com/RevHire-Team  
- 📦 Project: RevHire P2 (Job Portal Application)  
- 🏫 Batch: PES Mandya – Revature Java Full Stack Training Program  
- 🛠️ Architecture: Layered Monolithic (Spring Boot MVC)  

---

# 🔒 Note

> 🚧 Repo is Private and Actively under development.  
> This organization contains all repositories related to the **P2 – RevHire implementation**.


## License
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FBoneelli%2FRevHire_WebApplication.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2FBoneelli%2FRevHire_WebApplication?ref=badge_large)