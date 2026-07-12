# User Story to Regression Tests

A full-stack application that converts user stories into test cases using an LLM-backed backend and a React + Vite frontend.

## Project Overview

This repository contains a monorepo for a tool that takes user story details and acceptance criteria, sends them to an LLM service, and returns structured regression test cases.

- `backend/` - Express.js API written in TypeScript
- `frontend/` - React + Vite app written in TypeScript
- `package.json` - root workspace orchestrator for frontend and backend

## Features

- Submit a user story title, description, acceptance criteria, and optional additional info
- Generate categorized test cases using an LLM
- Backend request/response validation with `zod`
- Health check endpoint for service status
- CORS-enabled API for frontend integration

## Architecture

- Frontend:
  - React
  - Vite
  - TypeScript

- Backend:
  - Express
  - TypeScript
  - `node-fetch`
  - `dotenv`
  - `zod` validation

- LLM Integration:
  - Uses a custom `GroqClient` in `backend/src/llm/groqClient.ts`
  - Builds prompts in `backend/src/prompt.ts`
  - Validates generated output against the expected schema

## Getting Started

### Prerequisites

- Node.js 20+ recommended
- npm

### Install dependencies

From the project root:

```bash
npm install
```

This installs the root dev dependency (`concurrently`) and child workspace dependencies via npm workspaces.

### Environment

Create a `.env` file in the repository root with:

```env
PORT=8080
CORS_ORIGIN=http://localhost:5173
groq_API_BASE=<your-groq-api-base>
groq_API_KEY=<your-groq-api-key>
groq_MODEL=<your-groq-model>
```

## Running Locally

### Start both frontend and backend

```bash
npm run dev
```

### Backend only

```bash
cd backend
npm run dev
```

### Frontend only

```bash
cd frontend
npm run dev
```

## Build

### Backend

```bash
cd backend
npm run build
```

### Frontend

```bash
cd frontend
npm run build
```

## Type Checking

```bash
npm run typecheck
```

Or individually:

```bash
cd backend
npm run typecheck

cd frontend
npm run typecheck
```

## API

### Health Check

- `GET /api/health`

### Generate Tests

- `POST /api/generate-tests`

Request body schema:
- `storyTitle` (string)
- `acceptanceCriteria` (string)
- `description` (string)
- `additionalInfo` (string)
- `categories` (array of strings)

The backend validates input and returns generated test cases in JSON format.

## Folder Structure

- `backend/src/`
  - `server.ts` - entry point
  - `routes/generate.ts` - test generation endpoint
  - `llm/groqClient.ts` - LLM client logic
  - `prompt.ts` - prompt builder
  - `schemas.ts` - request/response validation schemas

- `frontend/src/`
  - `App.tsx` - main UI
  - `api.ts` - frontend API integration
  - `types.ts` - request/response TypeScript types

## Notes

- The frontend expects the backend API to be available at `http://localhost:8080`
- Make sure CORS origin is configured correctly in `.env`
- The backend logs environment variables during startup for debugging
