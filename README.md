# AlgoVerse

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
