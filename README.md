# AlgoVerse

<p align="center">
  <img src="./docs/readme-hero.svg" width="100%" alt="AlgoVerse — Full-stack TypeScript application" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp; <a href="#technology-stack">Technology Stack</a> &nbsp;·&nbsp; <a href="#project-structure">Project Structure</a> &nbsp;·&nbsp; <a href="#getting-started">Getting Started</a>
</p>

**A full-stack TypeScript application.**

## Overview

AlgoVerse separates its web client and API server into independently developed modules. The product requirements are maintained in the repository.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Client | React, TypeScript, Vite |
| Interface | Tailwind CSS, Framer Motion, Lucide |
| Server | Node.js, Express, TypeScript |
| Persistence | MongoDB via Mongoose |

## Project Structure

- `client/` — frontend application
- `server/` — backend API
- [Product requirements](AlgoVerse_PRD_v1.docx)

## Getting Started

Clone the repository, then install dependencies and start each module in separate terminals.

```bash
cd server
npm install
npm run dev
```

```bash
cd client
npm install
npm run dev
```

Configure the backend environment and MongoDB connection as required by the server configuration. Keep credentials out of version control.

## Status

Development project; see the product requirements for intended scope.
