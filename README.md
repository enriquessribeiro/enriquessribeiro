<p align="center">
  <img src="./assets/marinheiro-matrix.gif" width="100%" alt="Enrique Ribeiro — Welcome to my profile on GitHub. A sailor lights a cigarette on a dune while green code rains over the sea." />
</p>

### `>_ About Me`

Hi! I'm **Enrique**, a Computer Engineering student at **IFPB** and IT Intern at **Colégio Panorama**, where I build automations, analyze data and maintain internal systems. I'm interested in software development, data and building useful applications — and I keep improving through real, practical projects.

### `>_ Tech Stack`

| | |
|---|---|
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=for-the-badge&logo=typescript&logoColor=00FF41) ![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=00FF41) ![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=00FF41) |
| **Frontend** | ![React](https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=00FF41) ![Vite](https://img.shields.io/badge/Vite-000000?style=for-the-badge&logo=vite&logoColor=00FF41) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-000000?style=for-the-badge&logo=tailwindcss&logoColor=00FF41) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=00FF41) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=nodedotjs&logoColor=00FF41) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=00FF41) ![Prisma](https://img.shields.io/badge/Prisma-000000?style=for-the-badge&logo=prisma&logoColor=00FF41) ![Zod](https://img.shields.io/badge/Zod-000000?style=for-the-badge&logo=zod&logoColor=00FF41) ![FastAPI](https://img.shields.io/badge/FastAPI-000000?style=for-the-badge&logo=fastapi&logoColor=00FF41) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000000?style=for-the-badge&logo=postgresql&logoColor=00FF41) ![SQLite](https://img.shields.io/badge/SQLite-000000?style=for-the-badge&logo=sqlite&logoColor=00FF41) ![Supabase](https://img.shields.io/badge/Supabase-000000?style=for-the-badge&logo=supabase&logoColor=00FF41) ![Pandas](https://img.shields.io/badge/Pandas-000000?style=for-the-badge&logo=pandas&logoColor=00FF41) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-000000?style=for-the-badge&logo=docker&logoColor=00FF41) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=00FF41) ![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=00FF41) ![Git](https://img.shields.io/badge/Git-000000?style=for-the-badge&logo=git&logoColor=00FF41) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-000000?style=for-the-badge&logo=githubactions&logoColor=00FF41) ![Playwright](https://img.shields.io/badge/Playwright-000000?style=for-the-badge&logo=playwright&logoColor=00FF41) |

### `>_ Featured Projects`

#### [`> SPHEREx Viewer`](https://enriquessribeiro.github.io/spherex-viewer/)

<a href="https://enriquessribeiro.github.io/spherex-viewer/"><img src="./assets/spherex-viewer.jpg" width="100%" alt="SPHEREx Viewer: a movie of the changing infrared sky" /></a>

Built for the **NASA Space Apps Challenge 2026** (challenge *Planet X and SPHEREx*): a website that turns real images from NASA's SPHEREx telescope into a short movie of the sky, epoch by epoch, so anyone can see what moved or changed brightness. It is the same method Clyde Tombaugh used to find Pluto in 1930, with today's data.

- **Science pipeline:** queries NASA's IRSA archive, subtracts zodiacal light, drops bad pixels, aligns hundreds of exposures on one grid and stacks them per epoch
- **In the browser:** Play, Blink, Difference (in units of noise) and Sum modes, 6 infrared detectors, false color, a 0.75–5 µm spectrum per target and an all-sky map with Gaia DR3 and AllWISE overlays
- **Validated:** the five challenge targets pass 16 automated science tests against SIMBAD and Gaia (Barnard's Star motion measured to 0.02 px)
- **Ops:** updates itself every 3 days with GitHub Actions and publishes only if the science tests pass; on-demand API for any coordinate; English and Portuguese; 192 automated tests

`Python` `Astropy` `FastAPI` `TypeScript` `Vite` `Aladin Lite` `GitHub Actions` `Render`

[Live demo](https://enriquessribeiro.github.io/spherex-viewer/) · [Repository](https://github.com/enriquessribeiro/spherex-viewer)

#### [`> Car Battles`](https://car-battles.vercel.app)

<a href="https://car-battles.vercel.app"><img src="./assets/car-battles.jpg" width="100%" alt="Car Battles: two real cars, one vote. Who wins?" /></a>

Study project: a voting platform where two real cars face off for 4 days and the score is only revealed after you vote. Built end to end and shipped to production, with a fighting-game style 3D "VS" intro, procedurally generated cars and the voting rules enforced in the database.

- **3D:** React Three Fiber scene with cars generated in code from real public dimensions
- **Backend in the database:** Supabase/Postgres with RLS, RPC functions, triggers and pg_cron (one vote per person, hidden score until you vote, scheduling rules)
- **Auth & security:** passwordless login (Google or magic link), captcha, CSP, Vercel firewall, secret scanning, LGPD privacy page
- **Quality & ops:** unit, database and Playwright end-to-end tests in CI, automatic deploy, error tracking (Rollbar), uptime checks (Checkly), hourly watchdog, daily anti-fraud report and encrypted daily backups

`React` `TypeScript` `Three.js` `Tailwind` `Supabase` `PostgreSQL` `Vercel` `GitHub Actions` `Playwright`

[Live demo](https://car-battles.vercel.app)

<table>
<tr>
<td valign="top" width="50%">

#### [`> Nanami`](https://github.com/enriquessribeiro/nanami-site)

Full-stack store with a product catalog, WhatsApp checkout and its own admin dashboard with authentication and image uploads. Includes automated API tests and Docker + Caddy deployment.

`React` `Vite` `Tailwind` `Express` `SQLite` `Docker`

</td>
<td valign="top" width="50%">

#### [`> NaveHub`](https://navehubfe.vercel.app)

Study platform for students with practice questions, essay writing and a performance dashboard. Separate frontend and backend.

`React` `TypeScript` `Supabase` `Express` `Prisma` `PostgreSQL`

[Live demo](https://navehubfe.vercel.app) · [Frontend](https://github.com/enriquessribeiro/navehub_fe) · [Backend](https://github.com/enriquessribeiro/navehub_backend)

</td>
</tr>
<tr>
<td valign="top" width="50%">

#### [`> Quiz-Matematica`](https://github.com/enriquessribeiro/Quiz-Matematica)

Terminal math quiz that loads questions from a CSV file, shuffles them without repetition and validates user input.

`Python` `Pandas`

</td>
<td valign="top" width="50%">

#### `> Coming soon`

A data dashboard: CSV import, data cleaning, an API for metrics and charts with filters — built with public or synthetic data.

`Python` `React` `PostgreSQL`

</td>
</tr>
</table>

<table>
<tr>
<td valign="top" width="55%">

### `>_ What I'm Working On`

- [x] Building full-stack applications
- [x] Exploring data & analytics
- [ ] Learning more about systems design

</td>
<td valign="top" width="45%">

### `>_ Interests`

📊 Data<br>
💻 Software Development<br>
🎮 Games<br>
🤖 Technology & AI

</td>
</tr>
</table>

### `>_ Contact`

[![GitHub](https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=00FF41)](https://github.com/enriquessribeiro)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzAwRkY0MSIgZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMiAwaDIwYTIgMiAwIDAgMSAyIDJ2MjBhMiAyIDAgMCAxLTIgMkgyYTIgMiAwIDAgMS0yLTJWMmEyIDIgMCAwIDEgMi0yek0zLjYgOXYxMS40aDMuNlY5ek01LjQgMy4zYTIuMSAyLjEgMCAxIDAgMCA0LjIgMi4xIDIuMSAwIDAgMCAwLTQuMnpNOS40IDl2MTEuNEgxM3YtNS42YzAtMS41LjMtMi45IDIuMS0yLjlzMS44IDEuNyAxLjggM3Y1LjVoMy41di02LjNjMC0zLjEtLjctNS40LTQuMy01LjQtMS43IDAtMi44LjktMy4zIDEuOFY5eiIvPjwvc3ZnPg%3D%3D)](https://www.linkedin.com/in/enriquessribeiro)

<p align="center">
  <img src="./assets/farol-matrix.gif" width="100%" alt="There is no spoon. A lighthouse sweeps its beam through the falling green code." />
</p>
