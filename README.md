# Firelands — Releases

This repository hosts the release artifacts and auto-update feed for **Firelands**, a desktop sales and distribution management system built for a pharmaceutical distributor.

The application source code lives in a private repository (client project). This repo only contains:

- Windows installers (NSIS) published under [Releases](https://github.com/Jbaldmont/firelands-releases/releases)
- The update manifest consumed by [electron-updater](https://www.electron.build/auto-update), so installed clients detect and download new versions automatically

## About the app

- **Frontend:** Angular 20 (standalone components, signals) + PrimeNG 20 + Tailwind CSS v4
- **Shell:** Electron, with a local SQLite database (TypeORM + better-sqlite3)
- **Distribution:** offline-first single-user desktop app for Windows, auto-updated through this feed

More about me and my projects: [github.com/Jbaldmont](https://github.com/Jbaldmont)
