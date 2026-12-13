<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:290044,50:500071,100:8A2A78&height=200&section=header&text=CodeMissions&fontSize=60&fontColor=EEE3B0&fontAlignY=38&desc=Learn%20Python%20one%20mission%20at%20a%20time&descAlignY=60&descSize=20&animation=fadeIn" width="100%" alt="CodeMissions"/>

**A gamified Android app that teaches Python through coding missions.**
Players write real code on their phone, which is graded in a **secure Docker sandbox**. They earn XP, unlock levels and climb the leaderboard.

<p>
  <img src="https://img.shields.io/badge/Android-Java-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/ASP.NET_Core-.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Docker-Sandbox-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
</p>
<p>
  <img src="https://img.shields.io/badge/auth-JWT_%2B_BCrypt-8A2A78?style=flat-square" alt="JWT + BCrypt"/>
  <img src="https://img.shields.io/badge/UI-Material_3_Dark-500071?style=flat-square&logo=materialdesign&logoColor=white" alt="Material 3"/>
  <img src="https://img.shields.io/badge/release-v1.0.0-290044?style=flat-square" alt="v1.0.0"/>
  <img src="https://img.shields.io/badge/app_language-French-8A2A78?style=flat-square" alt="French UI"/>
</p>

[Features](#-features) · [Screenshots](#-screenshots) · [Architecture](#%EF%B8%8F-architecture) · [Sandbox security](#-sandbox-security) · [API](#-api) · [Run it](#-getting-started)

</div>

---

## 💡 The idea

Most beginners quit programming because exercises feel like homework and error messages feel like insults. CodeMissions turns practice into a game. Missions are laid out on a **roadmap**, every success gives **XP**, and when code fails, the app **highlights the exact line** and explains the error in plain French, with up to **3 progressive hints**.

The hard part is running untrusted code from strangers on a server. Every submission runs in a **throwaway Docker container** with no network, a read-only disk and strict memory, CPU and process limits. That's proven by a suite of **attack tests** (fork bomb, memory bomb, infinite loop, network and file access…).

<table align="center">
<tr>
<td align="center"><b>3</b><br/>platforms<br/><sub>Android · API · Sandbox</sub></td>
<td align="center"><b>4</b><br/>verdicts<br/><sub>passed · failed · error · timeout</sub></td>
<td align="center"><b>9</b><br/>sandbox tests<br/><sub>incl. 6 attack scenarios</sub></td>
<td align="center"><b>7</b><br/>badges<br/><sub>to unlock</sub></td>
<td align="center"><b>20+</b><br/>REST endpoints<br/><sub>player + admin</sub></td>
</tr>
</table>

---

## 📸 Screenshots

<!-- Put phone screenshots in docs/screenshots/ with these names, then delete this comment. -->
<p align="center">
  <img src="docs/screenshots/roadmap.png" width="200" alt="Roadmap"/>
  <img src="docs/screenshots/editor.png" width="200" alt="Code editor"/>
  <img src="docs/screenshots/result.png" width="200" alt="Result popup"/>
  <img src="docs/screenshots/leaderboard.png" width="200" alt="Leaderboard"/>
</p>
<p align="center">
  <img src="docs/screenshots/profile.png" width="200" alt="Profile and badges"/>
  <img src="docs/screenshots/admin-dashboard.png" width="200" alt="Admin dashboard"/>
  <img src="docs/screenshots/admin-mission.png" width="200" alt="Mission editor"/>
</p>

<!-- Optional: a short GIF of solving a mission is the single most convincing thing you can add -->
<!-- <p align="center"><img src="docs/screenshots/demo.gif" width="260" alt="Demo"/></p> -->

---

## ✨ Features

<table>
<tr>
<th width="50%">🎮 Player</th>
<th width="50%">🛡️ Admin (teacher)</th>
</tr>
<tr>
<td valign="top">

- **Roadmap** of missions grouped by level: *Débutant → Intermédiaire → Avancé*. A level unlocks when the previous one is complete
- **Mobile code editor** with line numbers, Python syntax colors, auto-indent and a symbol bar for `( ) : [ ] " =` on a phone keyboard
- **Tester:** runs only the visible tests; nothing is saved
- **Soumettre:** runs every test, including hidden ones, and awards XP
- **Faulty line highlighted** and the error explained in French
- **3 progressive hints** per mission
- Animated **success / failure popup** with XP gain
- **Leaderboard** with a top-3 podium
- **Profile** with level, stats and **7 badges**
- Sign-up, login and **password reset by e-mail code**

</td>
<td valign="top">

- **Dashboard** with platform statistics
- **Create, edit and delete missions**: statement, starter code, difficulty, XP, hint
- Manage **visible and hidden test cases** per mission
- **User management**: change role, reset progress, delete account
- All levels unlocked; admins earn no XP and are not ranked
- Same app, same login: the interface adapts to the role in the JWT

</td>
</tr>
</table>

### 🏆 Gamification rules

| Rule | Detail |
|---|---|
| XP per mission | 50–150 XP depending on difficulty, **awarded only the first time** |
| Player level | `level = XP / 100 + 1` |
| Progression | Each level stays locked until every mission of the previous one is solved |

| Badge | How to unlock |
|---|---|
| 🥇 **Premier pas** | Solve your first mission |
| `01` **print()** | Finish the Débutant level |
| `def` **def** | Finish the Intermédiaire level |
| `O(n)` **Algo** | Finish the Avancé level |
| ⭐ **Niveau 3** | Reach player level 3 |
| 🏅 **Top 3** | Enter the top 3 of the leaderboard |
| 🐍 **Pythonista** | Solve every mission |

---

## 🏗️ Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#500071','primaryTextColor':'#EEE3B0','primaryBorderColor':'#8A2A78','lineColor':'#8A2A78','secondaryColor':'#EEE3B0','tertiaryColor':'#F7F1D6','actorBkg':'#500071','actorTextColor':'#EEE3B0','actorBorder':'#290044','signalColor':'#8A2A78','signalTextColor':'#8A2A78','labelBoxBkgColor':'#EEE3B0','labelTextColor':'#290044','loopTextColor':'#290044','noteBkgColor':'#EEE3B0','attributeBackgroundColorOdd':'#3D0057','attributeBackgroundColorEven':'#500071','textColor':'#290044','edgeLabelBackground':'#290044','rowOdd':'#3D0057','rowEven':'#500071','fontFamily':'Trebuchet MS'}}}%%
flowchart LR
    A["📱 Android app<br/>Java · Material 3 · Volley"] -- "HTTPS / JSON<br/>JWT bearer" --> B["⚙️ ASP.NET Core API<br/>.NET 10 · EF Core"]
    B -- "EF Core" --> C[("🐘 PostgreSQL<br/>users · missions<br/>tests · submissions")]
    B -- "runner.py" --> D["🐳 Docker sandbox<br/>py-grader image"]
    B -- "SMTP" --> E["✉️ E-mail<br/>reset codes"]
```

<details>
<summary><b>How a submission is graded (step by step)</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#500071','primaryTextColor':'#EEE3B0','primaryBorderColor':'#8A2A78','lineColor':'#8A2A78','secondaryColor':'#EEE3B0','tertiaryColor':'#F7F1D6','actorBkg':'#500071','actorTextColor':'#EEE3B0','actorBorder':'#290044','signalColor':'#8A2A78','signalTextColor':'#8A2A78','labelBoxBkgColor':'#EEE3B0','labelTextColor':'#290044','loopTextColor':'#290044','noteBkgColor':'#EEE3B0','attributeBackgroundColorOdd':'#3D0057','attributeBackgroundColorEven':'#500071','textColor':'#290044','edgeLabelBackground':'#290044','rowOdd':'#3D0057','rowEven':'#500071','fontFamily':'Trebuchet MS'}}}%%
sequenceDiagram
    autonumber
    participant App as 📱 Android app
    participant API as ⚙️ API
    participant DB as 🐘 PostgreSQL
    participant SB as 🐳 Sandbox
    App->>API: POST /api/missions/{id}/submit (code + JWT)
    API->>DB: load the mission's tests (visible + hidden)
    API->>SB: runner.py --code-file --tests
    loop each test case, up to 4 in parallel
        SB->>SB: fresh container, run code, compare output
    end
    SB-->>API: verdict, error line, output, time
    API->>DB: save submission, add XP if first success
    API-->>App: JSON result
    App->>App: highlight faulty line, show popup
```

</details>

---

## 🔒 Sandbox security

Running strangers' code is the riskiest part of the project. Each test case runs in its **own disposable container** built from a minimal, **non-root** image (`python:3.11-slim`, uid 10001):

| Docker setting | What it blocks | Proven by |
|---|---|---|
| `--network none` | Downloading malware, attacking other machines | `attack_network.py` → *erreur* |
| `--read-only` + 8 MB `noexec` `/tmp` | Writing or replacing files on the system | `attack_file.py` → *erreur* |
| `--memory=128m` (no swap) | Eating all the server's RAM | `memory_bomb.py` → *erreur* |
| `--pids-limit=64` | Fork bombs that freeze the machine | `fork_bomb.py` → *erreur* |
| `--cpus=0.5` + 5 s timeout | Infinite loops hogging the CPU | `infinite.py` → *temps dépassé* |
| 64 KB output cap | Flooding the API with gigabytes of output | `flood.py` → *erreur* |
| `--cap-drop=ALL` + `no-new-privileges` | Privilege escalation | — |
| `--rm` | Leftover state between runs | — |

Also, **hidden tests never leave the server**, so players can't hard-code answers. If Docker itself fails, the runner exits with a distinct code and the API answers *503 Service Unavailable* instead of recording a wrong verdict.

Run the whole suite with `sandbox\tests\run_all.bat`.

---

## 🧰 Tech stack

| Layer | Technologies |
|---|---|
| **Mobile** | Java, Android SDK (min 24), Material 3, Volley, custom `CodeEditText`, JetBrains Mono and Rubik fonts |
| **API** | ASP.NET Core (.NET 10), Entity Framework Core, Npgsql, JWT Bearer, BCrypt, Scalar (OpenAPI docs) |
| **Database** | PostgreSQL |
| **Sandbox** | Docker, Python 3.11, `runner.py` with parallel test execution |
| **Tooling** | Git flow (feature branches → `dev` → release), Windows demo scripts |


---

## 📡 API

Interactive docs are available at **`/scalar/v1`** while the API runs.

<details>
<summary><b>Player endpoints</b></summary>

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/register` | public | Create an account |
| `POST` | `/api/auth/login` | public | Get a JWT |
| `POST` | `/api/auth/forgot-password` | public | E-mail a 6-digit reset code |
| `POST` | `/api/auth/reset-password` | public | Set a new password with the code |
| `GET` | `/api/me` | player | Current user, XP, level, role |
| `GET` | `/api/missions` | player | Missions with completion status |
| `GET` | `/api/missions/{id}` | player | Statement, examples, starter code, hint |
| `POST` | `/api/missions/{id}/test` | player | Run visible tests only (nothing saved) |
| `POST` | `/api/missions/{id}/submit` | player | Run all tests, save, award XP |
| `GET` | `/api/leaderboard` | player | Ranking |

</details>

<details>
<summary><b>Admin endpoints</b> (role re-checked in the database on every call)</summary>

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/admin/stats` | Dashboard statistics |
| `GET` `POST` | `/api/admin/missions` | List / create missions |
| `PUT` `DELETE` | `/api/admin/missions/{id}` | Edit / delete a mission |
| `GET` `POST` | `/api/admin/missions/{id}/tests` | List / add test cases |
| `DELETE` | `/api/admin/tests/{id}` | Delete a test case |
| `GET` | `/api/admin/users` | List users |
| `PUT` | `/api/admin/users/{id}/role` | Change a user's role |
| `POST` | `/api/admin/users/{id}/reset-progress` | Reset XP and submissions |
| `DELETE` | `/api/admin/users/{id}` | Delete a user |

</details>

### Account security
- Passwords hashed with **BCrypt**
- **JWT** carries the role (`joueur` / `admin`); admin routes re-check the role in the database
- Password reset: 6-digit code, **valid 10 minutes, 5 attempts, one new code per 30 s**, and a generic reply so attackers can't discover which e-mails exist

---

## 🚀 Getting started

**Requirements:** Docker Desktop · PostgreSQL · .NET 10 SDK · Android Studio

```bash
git clone https://github.com/alaahmidi154/codemissions.git
cd codemissions
```

<details open>
<summary><b>1. Database</b></summary>

Create a database named `codequest`, then run `database/schema_seed_pg.sql`. It creates the tables and 6 sample missions with their tests and hints. If the database already existed, run `database/add_indice.sql` instead.

</details>

<details open>
<summary><b>2. Sandbox</b></summary>

```bash
docker build -t py-grader sandbox
```

</details>

<details open>
<summary><b>3. API</b></summary>

```bash
cd api/CodeQuest.Api
cp appsettings.Example.json appsettings.json   # fill in DB connection, JWT key, SMTP. Never commit it.
dotnet run --urls http://0.0.0.0:5007
```

</details>

<details open>
<summary><b>4. Android app</b></summary>

Open `android/` in Android Studio and press ▶ Run. The app calls `http://localhost:5007/api` by default.

- **Phone or emulator connected by USB/adb:** run `adb reverse tcp:5007 tcp:5007` so `localhost` reaches your PC.
- **Real phone on the same Wi-Fi:** tap **serveur** at the bottom of the login screen and enter your PC's IPv4 address (e.g. `192.168.1.20`).

</details>

**Make yourself admin:** register in the app, then run
`UPDATE "Utilisateur" SET "Role"='admin' WHERE "Email"='you@example.com';` and log in again.

> **⚡ One-click demo (Windows):** start Docker Desktop and double-click `scripts\start-demo.bat`. The first time, run `scripts\open-firewall.bat` as administrator. See [`docs/DEMO.md`](docs/DEMO.md).

<details>
<summary><b>🧪 Try it: example mission to create as admin</b></summary>

**Carré d'un nombre** · Débutant · 40 XP

| Input | Expected | Visibility |
|---|---|---|
| `5` | `25` | visible |
| `0` | `0` | hidden |
| `-3` | `9` | hidden |

</details>

---

## 📁 Project structure

```
codemissions/
├── android/          # Android app (Java): screens, code editor, API client
├── api/              # ASP.NET Core API: controllers, EF Core models, sandbox + e-mail services
├── database/         # PostgreSQL schema and seed missions
├── sandbox/          # Dockerfile, runner.py and the attack test suite
├── scripts/          # One-click Windows demo + firewall rule
└── docs/             # Demo guide, UML, screenshots
```

## 🌿 Git workflow

Features are built on `feat/*` branches and merged into `dev` through pull requests. `main` holds the stable version, and releases are tagged (`v1.0.0`). Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`).

## 🗺️ Roadmap
<!-- Suggestions: keep only what you actually plan to do -->

- [ ] More missions and a lesson card before each level
- [ ] Daily streaks and weekly leaderboard
- [ ] Cloud deployment of the API and sandbox
- [ ] English version of the app

---

<div align="center">

**Made by Alaa Hmidi**

<a href="https://www.linkedin.com/in/alaa-hmidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://github.com/alaahmidi154"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>


</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8A2A78,50:500071,100:290044&height=110&section=footer" width="100%" alt=""/>
