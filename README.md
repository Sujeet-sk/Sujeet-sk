<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Sujeet%20Kumar&fontSize=52&fontColor=ffffff&animation=twinkling&fontAlignY=30&fontAlign=50&desc=Engineering%20Mindset%20%7C%20Software%20Craft&descSize=20&descAlignY=55" alt="header"/>

<p align="center">
<img src="https://readme-typing-svg.demolab.com?font=Roboto&weight=600&size=24&pause=1000&color=FF6EC7&center=true&vCenter=true&width=650&lines=Secure+by+Design.+Tested+by+Default;Java+%26+Software+Development;Where+Algorithms+Meet+Real+Applications;Building+CodeJAE+%F0%9F%9A%A7;Creator+of+RefyCV" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sujeet-kumar13/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:sujeet.13kr@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://leetcode.com/u/Sujeet_sk/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
  <a href="https://www.geeksforgeeks.org/profile/sujeetsk">
    <img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks"/>
  </a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 👋 About Me

I'm Sujeet, a B.E. graduate in Electronics & Communication Engineering (2026) and a fresher looking for my first opportunity in software development. My focus is Java backend development, and I build real projects to prove my skills rather than just listing them.

I'm the creator of RefyCV, an AI-powered resume intelligence platform, and currently building CodeJAE, an online code judge and coding practice platform.

I'm looking for a team where I can contribute, learn from experienced engineers and keep growing as a developer.

## 🧰 What I Bring

- ☕ Java backend development: solid Java, OOP and SQL fundamentals, applied to Spring Boot REST APIs and full-stack applications
- 🧠 Problem solving: 270+ DSA problems solved across LeetCode and GeeksforGeeks, with attention to time and space complexity
- 🔐 Security-aware design: JWT authentication and Docker-sandboxed execution of untrusted code in CodeJAE
- 🤖 AI integration: Google Gemini API integration for intelligent resume refinement in RefyCV
- 🚀 Deployment experience: deploying React applications and Dockerized Spring Boot services on Render
- ✅ Testing mindset: JUnit 5 tests for edge cases such as Java vs. JavaScript skill matching
- 🔧 Git and GitHub: version control, repository documentation and application deployment
- 🤝 Teamwork and leadership: led a team of four on an embedded systems project
- 🎓 Strong academics: CGPA 8.46/10 and GATE 2025 qualified

## 🎯 Roles I'm Looking For

| | |
|---|---|
| 💼 **Roles** | Java Backend Developer · Software Engineer (Fresher / Trainee) |
| 🧑‍🎓 **Also open to** | Internships and project collaborations |
| 🧭 **Stack focus** | Java · Spring Boot · React · MySQL · Docker |

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 🎯 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚖️ CodeJAE — Online Judge &amp; Learning Platform &nbsp;🚧 <em>In Progress</em></h3>
      <p><em>Java · Spring Boot · Docker · Redis · MySQL · JWT · React</em></p>
      <p>My flagship project: a full-stack online judge and technical learning platform. Submissions are compiled, tested against hidden test cases and graded into verdicts (Accepted, Wrong Answer, Compilation Error, Runtime Error, Time Limit Exceeded), with a System Error status for internal failures. They are queued in Redis, picked up by a background worker and run in a locked-down Docker container (no network, CPU/memory/process limits, dropped capabilities, non-root user), with execution environments for Java, C, C++ and Python. Spring Security and JWT protect the API, and the React front end uses the Monaco Editor. The platform also includes chapter-based learning modules, a visual dry-run feature for understanding program execution, DSA and interview preparation sections, and contest and quiz interfaces, which are still being refined.
      <br><b>Currently building:</b> the problem library, learning content, contests and quizzes, and the path to production deployment.
      <br><a href="https://github.com/Sujeet-sk/CodeJAE">→ View Repository</a> <em>(private during development)</em></p>
    </td>
    <td width="50%" valign="top">
      <h3>
        <img src="https://raw.githubusercontent.com/Sujeet-sk/RefyCV/main/frontend/public/refycv.svg" width="24" alt="RefyCV Logo"/>
        RefyCV — AI Resume Intelligence Platform
      </h3>
      <img src="https://img.shields.io/badge/Deployment-Live-059669?style=flat-square" alt="Live"/>
      <p><em>Java 21 · Spring Boot · React · Gemini AI · IndexedDB · Docker · Render</em></p>
      <p>A full-stack AI-powered resume intelligence platform that helps job seekers analyze, create and manage professional resumes. It matches a resume against a job description, separates matched and missing technical skills with a deterministic score (a measure of skill alignment, not an ATS prediction), and uses Google Gemini for tailored improvement suggestions. Resumes can be imported from PDF, DOCX or TXT, built from 15 customizable templates with live preview and exported as PDF. An account-free workspace stores multiple company-specific resumes in the browser (IndexedDB), with search, duplicate, and JSON backup export and import. Built with a stateless Spring Boot REST API and a React frontend, with the Gemini API key kept on the backend. The frontend is deployed as a Render static site and the backend as a Docker-based Render web service.
      <br><br><a href="https://refycv-frontend.onrender.com">→ Live Application</a> &nbsp;|&nbsp; <a href="https://github.com/Sujeet-sk/RefyCV">→ View Repository</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>👥 Employee Management System</h3>
      <p><em>Java · JDBC · MySQL · HikariCP · JUnit · Maven</em></p>
      <p>A console-based application on a layered architecture (model / DAO / service / UI), backed by MySQL through a pooled JDBC connection (HikariCP). It supports employee CRUD, department search, transactional department reassignment and SQL aggregation reports covering per-department headcount, average, minimum and maximum salary, and total payroll. It uses parameterized queries, input validation and duplicate-email handling, with nine passing JUnit 5 tests.
      <br><a href="https://github.com/Sujeet-sk/employee-management-system">→ View Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>📚 DSA Repository</h3>
      <p><em>Java · Problem Solving</em></p>
      <p>A growing collection of 270+ Data Structures & Algorithms solutions across LeetCode and GeeksforGeeks, organized by topic with a focus on time and space complexity analysis.
      <br><a href="https://github.com/Sujeet-sk/Data-Structures-and-Algorithms">→ View Repository</a></p>
    </td>
  </tr>
</table>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 🛠️ Tech Stack

<table>
  <tr>
    <td width="22%"><b>☕ Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
      <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL"/>
    </td>
  </tr>
  <tr>
    <td><b>⚙️ Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
      <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security"/>
      <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
      <img src="https://img.shields.io/badge/JDBC-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="JDBC"/>
      <img src="https://img.shields.io/badge/REST%20API-005571?style=for-the-badge" alt="REST API"/>
    </td>
  </tr>
  <tr>
    <td><b>🎨 Frontend</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
      <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
      <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
      <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
    </td>
  </tr>
  <tr>
    <td><b>🗄️ Databases &amp; Storage</b></td>
    <td>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
      <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
      <img src="https://img.shields.io/badge/IndexedDB-475569?style=for-the-badge" alt="IndexedDB"/>
    </td>
  </tr>
  <tr>
    <td><b>🤖 AI Integration</b></td>
    <td>
      <img src="https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
    </td>
  </tr>
  <tr>
    <td><b>🧪 Dev, Testing &amp; DevOps</b></td>
    <td>
      <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
      <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
      <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
      <img src="https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5"/>
      <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman"/>
      <img src="https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white" alt="Render"/>
    </td>
  </tr>
  <tr>
    <td><b>🧠 Fundamentals</b></td>
    <td>
      <img src="https://img.shields.io/badge/Data%20Structures%20%26%20Algorithms-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="Data Structures and Algorithms"/>
      <img src="https://img.shields.io/badge/OOP-ED8B00?style=for-the-badge" alt="OOP"/>
      <img src="https://img.shields.io/badge/DBMS-4479A1?style=for-the-badge" alt="DBMS"/>
    </td>
  </tr>
  <tr>
    <td><b>💻 Editors &amp; IDEs</b></td>
    <td>
      <img src="https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
      <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code"/>
    </td>
  </tr>
</table>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 🎓 Education

B.E. in Electronics & Communication Engineering — Chandigarh University, Mohali · Aug 2022 – May 2026 · CGPA 8.46/10

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 🎖️ Achievements

- 🏅 GATE 2025 qualified in Electronics & Communication Engineering
- 🥈 2nd Prize in Academics at Chandigarh University for outstanding performance
- 📜 Certificate of Appreciation as Class Representative (2024–25)

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 📊 GitHub Analytics

<div align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=Sujeet-sk&theme=radical&hide_border=true&v=2" alt="GitHub Streak"/>
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Sujeet-sk&layout=compact&hide_border=true&theme=radical&langs_count=8" alt="Top Languages"/>
</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=3&section=header" alt="divider"/>

## 🤝 Let's Connect

<p align="center">
  Fresher with hands-on Java, Spring Boot and full-stack application development experience. If you're hiring for a <b>Java backend / software engineer</b> role, or want to collaborate on a project, I'd love to hear from you.
</p>

<p align="center">
  <a href="mailto:sujeet.13kr@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/sujeet-kumar13/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://leetcode.com/u/Sujeet_sk/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/>
  </a>
  <a href="https://www.geeksforgeeks.org/profile/sujeetsk">
    <img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white"/>
  </a>
</p>

<p align="center">
  <em>"Dream in code. Build in reality." 🚀</em>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Roboto&weight=500&size=20&pause=1000&color=00FFCC&center=true&vCenter=true&width=450&lines=Thanks+for+visiting!;Let's+build+something+together." alt="Footer Typing SVG"/>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" alt="footer"/>
