# Building & Running the Project

This guide explains how to set up the development environment, run the local development server, and build the project for production using **Bun**.

---

## Prerequisites

Make sure you have [Bun](https://bun.sh/) installed on your machine. You can verify your installation by running:

```bash
bun --version
```

## 1. Installation

Clone the repository and install the project dependencies using Bun:

```bash
bun install
```

## 2. Running the Development Server

To start the local development server, run:

```bash
bun run dev
```

This will launch the application locally, typically at:

`http://localhost:5173`

Open that URL in your browser to view the dashboard.

## 3. Building for Production

To create an optimized production build of your application, run:

```bash
bun run build
```

The output files will be generated in the `build` directory, ready for deployment.

## 4. Previewing the Production Build

You can test the production build locally before deploying by running:

```bash
bun run preview
```