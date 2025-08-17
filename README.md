# Music Tracker

A web application for tracking music listening habits via Spotify integration with analytics on top artists and songs.

## Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui (to be added)
- **Testing**: Jest, React Testing Library
- **Package Manager**: pnpm
- **Linting**: ESLint 9

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd music-tracker
```

2. Install dependencies
```bash
pnpm install
```

3. Run the development server
```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Available Scripts

- `pnpm dev` - Start development server with Turbopack
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run ESLint
- `pnpm test` - Run tests
- `pnpm test:watch` - Run tests in watch mode
- `pnpm test:coverage` - Run tests with coverage report

## Project Structure

```
src/
├── app/          # Next.js App Router pages
├── components/   # React components
├── hooks/        # Custom React hooks
├── lib/          # Utilities and configurations
├── types/        # TypeScript type definitions
└── utils/        # Utility functions
```

## Development Roadmap

See [plan.md](../plan.md) for detailed development phases and progress tracking.

## Features (Planned)

- 🔐 Google OAuth authentication
- 🎵 Spotify integration for music data
- 📊 Analytics dashboard with top artists and songs
- 📱 Responsive design with warm color palette
- ⚡ Daily automatic data syncing

## Contributing

This project follows conventional commit format for Git commits. Please ensure tests pass before submitting pull requests.

## Phase 1 Completion ✅

- [x] Next.js project with TypeScript
- [x] pnpm package management
- [x] Tailwind CSS v4 configuration
- [x] ESLint 9 setup
- [x] Git repository initialization
- [x] Basic folder structure
- [x] Testing framework (Jest + React Testing Library)
- [x] Project documentation