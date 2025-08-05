# SuperClaude Tutorial Project Overview

## Project Purpose
This is a Next.js project bootstrapped with create-next-app, designed as a tutorial project for SuperClaude integration. It serves as a starter template for building modern web applications with React and Next.js.

## Tech Stack
- **Framework**: Next.js 15.4.5 (with Turbopack for development)
- **Language**: TypeScript 5.x
- **UI Library**: React 19.1.0 and React DOM 19.1.0
- **Styling**: Tailwind CSS v4 with PostCSS
- **Linting**: ESLint 9.x with Next.js configuration
- **Font**: Geist font family (auto-optimized by Next.js)

## Project Structure
```
tutorial-superclaude/
├── src/
│   └── app/
│       ├── globals.css     # Global styles
│       ├── page.tsx        # Main page component
│       ├── layout.tsx      # Root layout with fonts
│       └── favicon.ico     # App icon
├── public/                 # Static assets
├── .devcontainer/         # Dev container configuration
├── .serena/               # Serena project configuration
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── eslint.config.mjs      # ESLint configuration
├── postcss.config.mjs     # PostCSS configuration
├── next.config.ts         # Next.js configuration
└── README.md              # Project documentation
```

## Key Features
- App Router (Next.js 13+ app directory)
- TypeScript with strict mode enabled
- Tailwind CSS v4 for styling
- ESLint with Next.js Core Web Vitals rules
- Hot module replacement with Turbopack
- Path aliases configured (@/* for ./src/*)