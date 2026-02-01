# ZeroQuant - Trading Platform

## Overview
ZeroQuant is a quantitative trading platform with a Rust backend and SolidJS frontend. It supports trading strategies, backtesting, ML training, and portfolio management.

## Project Structure
- `/crates/` - Rust backend workspace with multiple crates:
  - `trader-api` - REST API server
  - `trader-core` - Core trading logic
  - `trader-exchange` - Exchange integrations
  - `trader-strategy` - Trading strategies
  - `trader-risk` - Risk management
  - `trader-execution` - Order execution
  - `trader-data` - Data handling
  - `trader-analytics` - Analytics
  - `trader-cli` - Command line interface
  - `trader-notification` - Notifications (Telegram)
- `/frontend/` - SolidJS frontend with Vite
- `/config/` - Configuration files
- `/migrations/` - Database migrations
- `/scripts/` - Python ML scripts

## Tech Stack
- **Backend**: Rust (Axum web framework, SQLx for PostgreSQL, Redis)
- **Frontend**: SolidJS, Vite, TailwindCSS, TypeScript
- **Database**: PostgreSQL, Redis

## Running the Project
- Frontend runs on port 5000 via the "Frontend" workflow
- Backend Rust API runs on port 3000 (requires `cargo run` in trader-api crate)

## Deployment
- Static deployment configured for frontend
- Build: `cd frontend && npm run build`
- Public directory: `frontend/dist`
