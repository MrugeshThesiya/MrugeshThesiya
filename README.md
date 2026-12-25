# Hi, I'm Mrugesh 👋

Full-stack engineer who takes ownership, builds end to end, and picks up new tools quickly. Looking for a hands-on engineering intern / early builder role in Bangalore. Available immediately for internship, full-time from June 2027.

I took PDEU's management portal from a first requirements conversation to production, where it serves **450+ students and 40+ faculty**. I also shipped **Vajra**, an open-source security layer that confines AI coding agents to one project folder.

## Projects

**[Vajra](https://github.com/codekalakaars/vajra)** — Security Layer for AI Coding Agents ([vajra.sh](https://vajra.sh)) · *Open source, Apache 2.0* · June 2026 – Present
`Rust` `TypeScript` `napi-rs` `pnpm` `Turborepo`

- Built an open-source sandbox that confines CLI coding agents such as Claude Code, Codex, and OpenCode to one project folder on Linux, so they can work on code without reaching SSH keys, cloud credentials, or other projects.
- Wrote the native core in Rust and exposed it to Node through napi-rs. Isolation is kernel-enforced and layered: a bubblewrap filesystem view, Landlock file rules, a seccomp syscall filter, and a private network that reaches only allowlisted hosts.
- Made the defaults safe: project files are read-only, detected secrets are hidden, and environment variables are filtered. It refuses to start rather than run a weaker sandbox.

**PDEU Management Portal** — [portal.pdpu.ac.in](https://portal.pdpu.ac.in) · *In production* · May 2024 – Nov 2026
`TypeScript` `React` `Node.js` `Express` `Appwrite` `LDAP` `Docker` `pnpm` `Turborepo`

- Owned the portal end to end, from requirements to deployment and support. One product covers industrial training and minor, major, and comprehensive projects for **450+ students and 40+ faculty**.
- Replaced manual submission and tracking with a single workflow: team and mentor allocation, deadline-based submissions, evaluation and grading, training applications, document uploads, and status reports.
- Worked directly with faculty, administrators, and students through requirements, demos, and feedback rounds; triaged their bug reports and feature requests and shipped the fixes.
- Integrated campus LDAP sign-in with university IT and built role-based access for SuperAdmin, faculty, and mentors.
- Rebuilt the original Next.js app on React and Node.js in a pnpm and Turborepo monorepo, with self-hosted Appwrite for auth, database, and storage. Containerized with Docker and deployed on the university's own server.

**Open Elective Choice Filling System** — PDEU · May 2026 – Nov 2026
`Go` `React` `PostgreSQL` `REST APIs` `Docker`

- Designed and built a Go backend and React frontend that collect open elective choices and support allocation for **1,500+ students** across a PDEU school, department by department.
- Built the REST API with request validation, so students can only pick electives offered to their department, with no duplicate or conflicting choices.
- Handled concurrent submissions from 1,500+ live students using PostgreSQL's built-in locking, so choices are never lost or overwritten during filling windows.
- Built coordinator controls to configure electives, seat limits, and filling windows per department, and to export choices for allocation. Secured the API with authentication and role checks, and containerized it with Docker.

## Experience

**Web Development Committee, PDEU** — Gandhinagar, India · *Committee Lead* · July 2024 – Nov 2026

- Led a team of 4-5 student developers who built and maintained the PDEU Management Portal in production, under faculty mentorship.
- Taught a weekly engineering session to **60+ students** on AI coding agents, context engineering, and learning with AI, plus backend architecture, authentication, databases, and infrastructure.

**Pandit Deendayal Energy University (PDEU)** — Hybrid · *Tech Intern* · May 2024 – July 2024

- Scoped requirements with faculty stakeholders and built v1 of the PDEU project submission portal in Next.js and Appwrite, laying the groundwork for the production portal above.

## Skills

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, Rust, Go, Java |
| Web | React.js, Next.js, Node.js, Express.js, Astro, Tailwind CSS, REST APIs |
| Data and Auth | PostgreSQL, Appwrite (self-hosted), MySQL, LDAP, role-based access control |
| Infrastructure | Docker, Nginx, PM2, Git, pnpm, Turborepo, Linux servers, AWS, DigitalOcean |
| AI-Assisted Development | Claude Code, Codex, OpenCode, context engineering, agent security (Landlock, seccomp) |

## Education

**B.Tech. Computer Science and Engineering** — Pandit Deendayal Energy University (PDEU), Gandhinagar, India
CGPA: 9.44/10 · July 2023 – June 2027 (expected)

## Resume

[LaTeX source](resume/mrugesh_resume.tex) · [PDF](resume/mrugesh_resume.pdf)

## Get in Touch

[![Email](https://img.shields.io/badge/email-thesiyamrugesh@gmail.com-2b2b2b?style=flat-square&logo=gmail&logoColor=white)](mailto:thesiyamrugesh@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mrugeshthesiya-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mrugeshthesiya/)
[![X](https://img.shields.io/badge/X-MrugeshThesiya-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/MrugeshThesiya)
[![GitHub](https://img.shields.io/badge/GitHub-MrugeshThesiya-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MrugeshThesiya)
[![Portfolio](https://img.shields.io/badge/Portfolio-mrugesh.pages.dev-24292e?style=flat-square&logo=googlechrome&logoColor=white)](https://mrugesh.pages.dev/)
