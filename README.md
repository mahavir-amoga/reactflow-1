# reactflow-1

A React application built with Vite and TypeScript, featuring @xyflow/react (React Flow) for creating interactive node-based diagrams.

## Features

- ⚡️ **Vite** - Lightning fast build tool
- ⚛️ **React 19** - Latest React version with TypeScript
- 🌊 **@xyflow/react** - Powerful library for building node-based editors and diagrams
- 🎨 **ESLint** - Code linting with TypeScript support

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm

### Installation

```bash
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to see the application.

### Build

Build the project for production:

```bash
npm run build
```

### Lint

Check code for linting errors:

```bash
npm run lint
```

### Preview

Preview the production build:

```bash
npm run preview
```

## Project Structure

```
reactflow-1/
├── src/
│   ├── App.tsx          # Main React Flow component
│   ├── App.css          # App styles
│   ├── main.tsx         # Application entry point
│   └── index.css        # Global styles
├── public/              # Static assets
├── index.html           # HTML template
├── package.json         # Project dependencies
├── tsconfig.json        # TypeScript configuration
└── vite.config.ts       # Vite configuration
```

## Technologies Used

- [Vite](https://vite.dev/) - Frontend build tool
- [React](https://react.dev/) - JavaScript library for building user interfaces
- [TypeScript](https://www.typescriptlang.org/) - Typed superset of JavaScript
- [@xyflow/react](https://reactflow.dev/) - Library for building node-based UIs
