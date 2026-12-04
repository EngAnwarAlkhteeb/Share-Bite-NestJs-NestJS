# ShareBite | NestJS Monorepo

**An alternative modular architecture for the ShareBite surplus-food distribution platform.**

## Overview

ShareBite explores digital food redistribution in Indonesia. This version organizes the project around a NestJS API, Next.js frontend and administration interface, using Turborepo to coordinate development and build tasks.

## Architecture

| Component | Technology or role |
| --- | --- |
| Backend | NestJS, TypeScript |
| Frontend | Next.js |
| Admin | Administration interface |
| Tooling | Turborepo, npm workspaces |

The root package declares an `apps/*` workspace pattern. Check the actual application directories and workspace configuration before running tasks.

## Local development

```bash
git clone https://github.com/EngAnwarAlkhteeb/Share-Bite-NestJs-NestJS.git
cd Share-Bite-NestJs-NestJS
npm install
npm run dev
```

Root scripts also provide:

```bash
npm run build
npm run lint
```

These are declared package scripts; successful execution has not been verified. Configure application-specific environment variables locally.

## Related repositories

- [ShareBite](https://github.com/EngAnwarAlkhteeb/Share-Bite): original full-stack project and contributor information.
- [ShareBite Backend](https://github.com/EngAnwarAlkhteeb/ShareBite-Backend): standalone Express API.

## Maintenance notes

The existing documentation identifies committed `node_modules/` as a cleanup issue. Dependencies should be installed from package manifests rather than tracked in version control. Workspace layout and reproducible builds also need verification.

No production-readiness or deployment claims are made.
