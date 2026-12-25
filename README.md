# Hi, I'm Gabriel

I'm a junior full-stack developer in Sweden, working mostly in TypeScript, React and Node.js. I came to programming from retail and sales, taught myself the basics, and completed the full-stack bootcamp at [Boolean UK](https://boolean.co.uk/).

I'm a bit all over the place, in a slightly ADHD-ish way: if something interests me, I start building it, so I usually have several projects going at once. Right now that ranges from real-time web apps to a drum plugin in C++.

**I'm looking for my first job as a developer.** [Email me](mailto:gabrielrosen.dev@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/gabriel-rosengren-678152211/).

## Featured project: Party Sheets

[![The Dungeon Master's party board, with a live card for each player](https://raw.githubusercontent.com/Gabriel-Rosengren/party-sheets/main/docs/screenshots/dm-party-board.jpg)](https://github.com/Gabriel-Rosengren/party-sheets)

[**Party Sheets**](https://github.com/Gabriel-Rosengren/party-sheets) is a D&D app where players edit their own character sheets and the Dungeon Master sees every change live.

- **No lost edits:** if two people change the same sheet at once, their edits are merged field by field.
- **Private by default:** the server only ever sends players their own sheet, over both REST and WebSockets.
- **Tested end to end:** unit, integration and Playwright tests run in GitHub Actions.

It's built with TypeScript, React, Express, Socket.IO, Prisma and PostgreSQL, as a pair-programming project with Claude Code. The [build log](https://github.com/Gabriel-Rosengren/party-sheets/blob/main/docs/DEVLOG.md) covers the decisions, the dead ends and the fixes.

## Also on the go

- [**vst-sample-picker**](https://github.com/Gabriel-Rosengren/vst-sample-picker) is a drum plugin for Ableton Live and FL Studio, and my way into low-level C++ and audio. It's at an early stage and doesn't make sound yet.
- [**dnd-app**](https://github.com/Gabriel-Rosengren/dnd-app) is a real-time character sheet manager with its own WebSocket sync layer, which I started for my own campaigns.

## What I work with

- **Frontend:** TypeScript, React, Vite, Tailwind CSS, HTML, CSS
- **Backend:** Node.js, Express, WebSockets, PostgreSQL, Prisma
- **Testing and tools:** Vitest, Playwright, Docker, GitHub Actions, Git
