<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg">
  <img src="./docs/assets/banner-dark.svg" alt="Pit Lane, the MIC Development Department portal" width="100%">
</picture>

<br>

![Next.js](https://img.shields.io/badge/Next.js-16-0B0B0D?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-0B0B0D?style=flat-square&logo=react&logoColor=FF1801)
![TypeScript](https://img.shields.io/badge/TypeScript-5-0B0B0D?style=flat-square&logo=typescript&logoColor=FF1801)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%209-0B0B0D?style=flat-square&logo=mongodb&logoColor=FF1801)
[![License: MIT](https://img.shields.io/badge/License-MIT-FF1801?style=flat-square)](./LICENSE)

**The internal portal of the Microsoft Innovation Club's Development Department.**<br>
Members form teams, ship projects through review and climb the leaderboard. Admins run it all from Race Control.

[Features](#features) &nbsp;·&nbsp; [Demo](#demo) &nbsp;·&nbsp; [Project lifecycle](#project-lifecycle) &nbsp;·&nbsp; [Architecture](#architecture) &nbsp;·&nbsp; [Stack](#tech-stack) &nbsp;·&nbsp; [Get started](#getting-started) &nbsp;·&nbsp; [Usage](#usage) &nbsp;·&nbsp; [Contributing](#contributing)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="features"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-features-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-features-light.svg">
  <img src="./docs/assets/header-features-dark.svg" alt="Features" width="100%">
</picture>
</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/features-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/features-light.svg">
  <img src="./docs/assets/features-dark.svg" alt="Feature cards: team formation, project tracking, leaderboard, member directory, project showcase and the Race Control admin panel" width="100%">
</picture>

<details>
<summary><b>Full feature list</b></summary>
<br>

| Area | What it does |
| --- | --- |
| Sign-in | Google sign-in, limited to verified `@vitstudent.ac.in` addresses in production |
| Member dashboard | Rank, points, gap to the next driver, team and project status, department counts and your recent activity |
| Teams | 5 to 6 members with 1 to 2 seniors, teammate lookup by email, deadline countdown |
| Projects | Team leaders claim from the pool, add GitHub and live links, release a project while it is still `submitted`, and resubmit after changes |
| Showcase | Projects that are approved, in progress or completed, filterable by status and tech |
| Directory and profiles | Search and role filter, profiles with batch, hobbies, tech stack and links |
| Leaderboard | Member standings, paginated |
| Race Control | User roles and bulk actions, team rosters, project review, points, formation deadline and an admin activity log |

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="demo"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-demo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-demo-light.svg">
  <img src="./docs/assets/header-demo-dark.svg" alt="Demo" width="100%">
</picture>
</h2>

<div align="center">

<img src="./docs/assets/lights-out.gif" alt="Five start lights come on, go out, and reveal the sign-in page" width="100%">

<sub><b>Lights out.</b> The intro that plays once per browser session.</sub>

<br><br>

<table>
<tr>
<td width="76%" align="center"><img src="./docs/assets/sign-in.jpg" alt="Sign-in page on desktop" width="100%"><br><sub>Sign-in, desktop</sub></td>
<td width="24%" align="center"><img src="./docs/assets/sign-in-mobile.jpg" alt="Sign-in page on mobile" width="100%"><br><sub>Sign-in, mobile</sub></td>
</tr>
</table>

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="project-lifecycle"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-flow-light.svg">
  <img src="./docs/assets/header-flow-dark.svg" alt="Project lifecycle" width="100%">
</picture>
</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/lifecycle-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/lifecycle-light.svg">
  <img src="./docs/assets/lifecycle-dark.svg" alt="Submitted, under review, approved, in progress, completed. Changes requested returns to under review when the team resubmits." width="100%">
</picture>

Admins can set any status. A note is required when requesting changes, and the team's reply is kept next to it in the project's feedback thread.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="architecture"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-arch-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-arch-light.svg">
  <img src="./docs/assets/header-arch-dark.svg" alt="Architecture" width="100%">
</picture>
</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/architecture-light.svg">
  <img src="./docs/assets/architecture-dark.svg" alt="Browser to proxy and Auth.js, then Next.js pages, data layer, server actions, Mongoose and MongoDB" width="100%">
</picture>

<details>
<summary><b>Project structure</b></summary>
<br>

```text
src/
├── app/              # routes: / (sign-in), /dashboard/*, /admin/*, /api/auth
├── components/       # admin, dashboard, f1 (themed UI), list, ui (shadcn)
├── lib/
│   ├── actions/      # server actions (writes)
│   ├── data/         # server-only queries (reads)
│   ├── dal.ts        # requireUser / requireAdmin
│   └── validation.ts # input limits and parsers
├── models/           # Mongoose schemas
├── auth.ts           # Auth.js configuration
└── proxy.ts          # redirects signed-out visitors
```

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="tech-stack"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-stack-light.svg">
  <img src="./docs/assets/header-stack-dark.svg" alt="Tech stack" width="100%">
</picture>
</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/stack-light.svg">
  <img src="./docs/assets/stack-dark.svg" alt="Next.js, React, TypeScript, Tailwind CSS, shadcn/ui, Base UI, Framer Motion, Lucide, MongoDB, Mongoose, Auth.js and Sonner" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="getting-started"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-start-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-start-light.svg">
  <img src="./docs/assets/header-start-dark.svg" alt="Getting started" width="100%">
</picture>
</h2>

**You need:** Node.js 20.19 or newer, npm, a MongoDB database and a Google OAuth client.

**1. Clone and install**

```bash
git clone https://github.com/MIC-Development-Org/dev-internal-site.git
cd dev-internal-site
npm ci
```

**2. Configure the environment**

```bash
cp .env.example .env.local
```

| Variable | Value |
| --- | --- |
| `MONGODB_URI` | Connection string of your MongoDB database |
| `GOOGLE_CLIENT_ID` | OAuth client ID from Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | OAuth client secret |
| `NEXTAUTH_SECRET` | Output of `openssl rand -base64 32` |
| `NEXTAUTH_URL` | `http://localhost:3000` for local development |

In the Google OAuth client, add this authorised redirect URI:

```text
http://localhost:3000/api/auth/callback/google
```

**3. Run**

```bash
npm run dev
```

Open <http://localhost:3000>.

**4. Make yourself an admin**

Admin access comes only from the `admins` collection, separate from a member's role. Add your address (in lowercase) with `mongosh` or your database UI:

```js
db.admins.insertOne({ email: "you@vitstudent.ac.in", note: "Admin" })
```

Then open `/admin`.

> [!WARNING]
> The domain restriction is switched off when `NODE_ENV` is `development` (so under `npm run dev`) or when `ALLOW_ANY_EMAIL=true`. Don't set that variable in production. Teammates added to a team still need a `@vitstudent.ac.in` address.

> [!NOTE]
> To use another email domain, change `ALLOWED_EMAIL_DOMAIN` in [`src/auth.ts`](./src/auth.ts) and the sign-in text in [`src/app/page.tsx`](./src/app/page.tsx).

| Script | Does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="usage"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-usage-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-usage-light.svg">
  <img src="./docs/assets/header-usage-dark.svg" alt="Usage" width="100%">
</picture>
</h2>

<table>
<tr>
<td width="50%" valign="top">

### Members

1. Sign in with your VIT student email.
2. Fill in your **profile**.
3. Under **My Team**, create a team before the deadline.
4. The leader claims a project under **My Project** and links the repository.
5. Follow review feedback and resubmit if asked.
6. Watch the **Leaderboard**.

</td>
<td width="50%" valign="top">

### Admins

1. In **Settings**, open formation and set the deadline.
2. In **User Management**, mark seniors. New accounts start as `fresher`, and each team needs a senior.
3. In **Project Management**, add projects to the pool.
4. Review submissions and set their status.
5. Award points in **Leaderboard Config**.
6. Check changes in the **Activity Log**.

</td>
</tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<a name="contributing"></a>

<h2>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/header-contrib-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/header-contrib-light.svg">
  <img src="./docs/assets/header-contrib-dark.svg" alt="Contributing" width="100%">
</picture>
</h2>

1. Branch from `main`: `git checkout -b feat/short-name`
2. Make your change. This project uses Next.js 16, so check the guides in `node_modules/next/dist/docs/` before relying on older APIs (see [`AGENTS.md`](./AGENTS.md)).
3. Check it: `npm run lint` and `npm run build`
4. Commit in the style of the history, for example `feat(project): …` or `refactor(ui): …`
5. Open a pull request describing the change, with screenshots for UI work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/divider-light.svg">
  <img src="./docs/assets/divider-dark.svg" alt="" width="100%">
</picture>

<div align="center">

<img src="./docs/assets/logo.svg" alt="MIC logo" width="140">

<sub>Built for the MIC Development Department &nbsp;·&nbsp; Released under the <a href="./LICENSE">MIT License</a></sub>

</div>
