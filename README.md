<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="assets/header.svg" width="100%" alt="Banner: Backend Engineer, Node.js, Express, MongoDB, PostgreSQL, Gaza, Palestine" />

# Mohammed Ferwana

**I build secure, multi-tenant REST APIs, backed by automated tests.**

</div>

<!-- ===================== EXPERIENCE ===================== -->
## Experience

| Where | Role | Highlights |
| :--- | :--- | :--- |
| **SAIOS Technology** | Backend Engineer | Aug 2022 to present. Built the whole backend of [SAIOS Academy](https://academy.saios.space), a live Arabic learning platform. Team lead on other company projects. |
| **Sawn** | Co-founder, Team Lead and Backend Engineer | Jun 2026 to present. 70 API endpoints, live in production. |
| **TAQAT** (TeamLine) | Software Engineer Intern | Apr to Jul 2026. Team leader and only backend developer. |
| **Clinic Management System** | Team Lead | Led a team of 5 on a single-clinic MVP in 22 days. Node.js, Express, PostgreSQL and React. |
| **IEEEXtreme 20.0** | Competitor | 24-hour global programming contest, October 2026. |
| **Al-Azhar University, Gaza** | Computer Systems Engineering | 2022 to 2027 (expected). |

<!-- ===================== PROJECTS ===================== -->
## Featured work

### Sawn

**Motor insurance claims SaaS** for insurance companies, with a web dashboard and a Flutter field app. I am the co-founder, team lead and only backend engineer.

<div align="center">
  <img src="assets/claim-lifecycle.svg" width="100%" alt="Sawn claim lifecycle state machine with 10 states" />
</div>

- Multi-tenant REST API on **Node.js, Express 5 and MongoDB**, with JWT auth for three roles: Admin, Claims Officer and Field Adjuster.
- **10-state claim lifecycle** with role-guarded transitions and a full audit timeline.
- **1248 automated tests across 63 suites** (full run, 11 Nov 2026). Deployed on Render and Vercel. 4th place at Startup MVP Bootcamp.

<a href="https://insurflow-dashboard.vercel.app/"><img src="https://img.shields.io/badge/Open%20the%20live%20site-0E7490?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0E7490" alt="Open the Sawn live site" /></a>
<a href="https://github.com/InsurFlow-Team/insurflow-backend"><img src="https://img.shields.io/badge/Sawn%20backend%20source-7C3AED?style=for-the-badge&logo=github&logoColor=white&labelColor=7C3AED" alt="Open the Sawn backend repository on GitHub" /></a>

### TalentVault

**Candidate profile system built for Simera.** Team lead and backend lead of a team of five.

- Reads a CV and a LinkedIn file with an LLM, and resolves conflicts with fixed rules. Node.js, Express and PostgreSQL.
- 96.3% of fields extracted correctly on the test dataset. 830 automated tests with Jest.

<a href="https://github.com/ferwanadev/simera-project-p3"><img src="https://img.shields.io/badge/TalentVault%20source-7C3AED?style=for-the-badge&logo=github&logoColor=white&labelColor=7C3AED" alt="Open the TalentVault repository on GitHub" /></a>

### TeamLine

**Kanban workspace for Arabic-speaking teams.** Team leader and only backend developer in a team of five.

- REST API on **Node.js, Express and MongoDB**: 52 endpoints in 8 modules, with JWT access and refresh tokens and workspace roles.
- Real-time task updates, version-guarded task moves, time tracking, and CSV and PDF reports.

<a href="https://team-line-frontend-eight.vercel.app/"><img src="https://img.shields.io/badge/Open%20the%20live%20app-0E7490?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0E7490" alt="Open the TeamLine live app" /></a>
<a href="https://github.com/Team-line/TeamLine-Backend"><img src="https://img.shields.io/badge/TeamLine%20backend%20source-7C3AED?style=for-the-badge&logo=github&logoColor=white&labelColor=7C3AED" alt="Open the TeamLine backend repository on GitHub" /></a>

<!-- ===================== STACK ===================== -->
## Tech stack

<table>
  <tr>
    <td align="center" width="170"><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" alt="Node.js, Express" /></td>
  </tr>
  <tr>
    <td align="center"><b>Databases</b></td>
    <td><img src="https://skillicons.dev/icons?i=mongodb,postgres,sequelize&theme=dark" alt="MongoDB, PostgreSQL, Sequelize" /></td>
  </tr>
  <tr>
    <td align="center"><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=js,ts&theme=dark" alt="JavaScript, TypeScript" /></td>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td><img src="https://skillicons.dev/icons?i=html,css&theme=dark" alt="HTML, CSS" /></td>
  </tr>
  <tr>
    <td align="center"><b>DevOps and testing</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,githubactions,jest,linux,bash&theme=dark" alt="Docker, GitHub Actions, Jest, Linux, Bash" /></td>
  </tr>
  <tr>
    <td align="center"><b>Tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=git,github,postman,vscode,firebase,vercel&theme=dark" alt="Git, GitHub, Postman, VS Code, Firebase, Vercel" /></td>
  </tr>
</table>

![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Joi](https://img.shields.io/badge/Joi-7C3AED?style=flat-square)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)

**AI-assisted development.** Every change is reviewed and tested before it reaches `main`.

<!-- ===================== HOW I BUILD ===================== -->
## How I build APIs

- **Layered modules.** Each feature has its own route, validator, controller, service, repository and model.
- **Multi-tenant by default.** `organizationId` comes from the JWT. Cross-tenant access returns `404`, so IDs leak nothing.
- **Race-safe state changes.** One atomic `findOneAndUpdate` checks tenant, expected status and owner in the same query.

<details>
<summary><b>Client and private work</b>: PCED CMS · Learning Platform API</summary>
<br/>

| Project | What I built | Stack |
| :--- | :--- | :--- |
| **PCED CMS** | Backend for the bilingual (Arabic and English) website of the Palestinian Center for Environmental Development | Node.js, Express, MongoDB, ES Modules |
| **Learning Platform API** | REST API for a learning platform, built on a layered architecture with dependency injection | Node.js, Express |

</details>

<!-- ===================== FOOTER ===================== -->
<div align="center">

**Open to remote backend roles and freelance work.**

[Portfolio](https://ferwanadev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/mohammed-ferwana/) · [mohammedferwana2@gmail.com](mailto:mohammedferwana2@gmail.com)

<sub>Also on [Baaeed](https://baaeed.com/u/ferwanadev), [dev.to](https://dev.to/ferwanadev), [Hashnode](https://hashnode.com/@ferwanadev) and [Stack Overflow](https://stackoverflow.com/users/28443669/mohammed-ferwana).</sub>

</div>
