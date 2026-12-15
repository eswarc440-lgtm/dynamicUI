# Generative UI Studio

Generative UI Studio is an AI-powered interface-generation project concept. Its repository metadata describes an engine that turns natural-language prompts into interactive interfaces, data dashboards, charts, workflows and reactive forms.

The application source is currently located in the Generative-UI-studio-main directory.

## Technology

- React 19
- TypeScript
- Vite
- Express
- Google GenAI SDK
- Recharts
- Motion
- Docker
- AWS CodeBuild and CodeDeploy configuration

## Run locally

Prerequisites: Node.js and npm.

~~~bash
cd Generative-UI-studio-main
npm install
npm run dev
~~~

Check the package scripts and .env.example for the exact runtime configuration.

## Build

~~~bash
npm run build
~~~

## Deployment files

- Dockerfile
- buildspec.yml
- appspec.yml
- aws/
- scripts/

Review the deployment configuration and environment variables before deploying. Keep Gemini API keys and other credentials server-side; never commit secrets.

## Architecture

See [ARCHITECTURE.md](Generative-UI-studio-main/ARCHITECTURE.md) for the application architecture.

## Project status

An evolving generative-interface project. Validate generated components for accessibility, security, correctness and responsive behaviour before using them in production.
