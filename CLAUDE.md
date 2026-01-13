# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Japanese-language tutorial for building "TaskFlow", a task management application using React (frontend) and Ruby on Rails API (backend). The repository contains lesson materials only - no application source code.

## Structure

- `README.md` - Tutorial introduction and lesson index
- `lessons/` - 12 lesson files (lesson-01.md through lesson-12.md) covering the full development lifecycle

## Tutorial Content

The lessons guide users through building two separate projects:
- `taskflow-api/` - Rails 7.1+ API backend with PostgreSQL and JWT authentication
- `taskflow-frontend/` - React 18+ frontend with Vite, React Router v6, Axios, and TailwindCSS

### Lesson Topics
1. Development environment setup (Ruby, Rails, Node.js, PostgreSQL)
2. Rails API mode basics
3. React project creation with Vite
4. Connecting Rails API and React (CORS configuration)
5. Backend JWT authentication
6. Frontend authentication UI
7. Project CRUD operations
8. Task functionality with model relationships
9. UI improvements and validation
10. State management optimization
11. Testing with RSpec and Jest
12. Deployment to Render.com (API) and Vercel (frontend)

## Working with This Repository

When editing lesson content:
- All lessons are written in Japanese
- Follow the established lesson format: learning objectives, prerequisites, step-by-step instructions, troubleshooting section, summary, and navigation to next lesson
- Code examples should be complete and runnable
- Include verification steps after major setup operations
