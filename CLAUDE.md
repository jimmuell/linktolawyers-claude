# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` - Start development server at http://localhost:3000
- `npm run build` - Build for production
- `npm run lint` - Run ESLint

## Architecture

This is a Next.js 16 project using the App Router pattern with:

- **React 19** with TypeScript
- **Tailwind CSS v4** (configured via `@tailwindcss/postcss`)
- **Path alias**: `@/*` maps to `./src/*`

All page routes live in `src/app/`. The root layout (`layout.tsx`) applies Geist fonts globally.
