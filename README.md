# JB³ Launcher — AnalogLaunchpad

**An experimental interactive launcher and portfolio interface.**

## Overview

The repository's `metadata.json` names the project **AnalogLaunchpad** and describes a visual, cyberpunk-style portfolio launchpad. The source uses React, TypeScript and Vite, with Tailwind CSS and Motion in its dependencies.

This repository is a development build, not evidence of a released or hosted launcher.

## Technology

- React 19, TypeScript and Vite
- Tailwind CSS 4, Motion and Lucide icons
- Express and Google GenAI dependencies (specific runtime integrations require verification)

## Local development

Requires Node.js and npm.

```bash
npm install
npm run dev
```

The development script requests port **3000** and binds to `0.0.0.0`. Use an appropriate firewall and trusted development network; the binding is not localhost-only.

Other available commands:

```bash
npm run build
npm run lint
npm run preview
```

Review `.env.example` for configuration names. Do not commit credentials or secrets.

## Project status

**Development / prototype.** Features and integrations should be tested before being described as production-ready.

## JB³ portfolio

An independent JB³ interface experiment. Inclusion in the OS³ runtime architecture has not been verified.

[JB³ project portfolio](https://github.com/JB3Ai/JB3Ai)
