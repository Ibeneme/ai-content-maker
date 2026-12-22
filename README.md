# AI Maker

Front end for an AI image tool that keeps a character's look consistent from scene to scene.

## What's inside

- Landing page with features, gallery and pricing
- Studio, storyboard and saved creations
- Sign-in, profile and subscription screens

## Tech stack

React 19, TypeScript, Vite, Redux Toolkit, Tailwind CSS, Framer Motion.

## Run it locally

You need Node.js 22.12 or later.

```bash
npm install
npm run dev
```

Open [localhost:5173](http://localhost:5173).

The app expects an API at `http://localhost:9900/api/v1`, which is not part of this repository. Change the address in `src/redux/services/axiosInstance.ts`.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Check code style |

## Project structure

```text
src/pages/home/        Landing page
src/pages/dashboard/   Studio and account screens
src/redux/             State and API calls
```
