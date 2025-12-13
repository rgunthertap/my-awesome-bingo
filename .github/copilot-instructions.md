# Soc Ops - AI Coding Agent Instructions

## Project Overview
React-based social Bingo game for in-person mixers. Users find people matching prompts and mark squares to get 5 in a row. Built with React 19, TypeScript, Vite, and Tailwind CSS 4.

## Architecture Patterns

### State Management
- **Central hook**: `useBingoGame` manages all game state using React hooks
- **localStorage persistence**: Game state survives page reloads with versioned schema validation
- **State types**: `'start' | 'playing' | 'bingo'` with controlled transitions
- **Immutable updates**: Always return new objects/arrays, never mutate state

### Component Structure
```
App (state orchestrator)
├── StartScreen (game initialization)
├── GameScreen (main gameplay)
│   └── BingoBoard (5x5 grid)
│       └── BingoSquare[] (individual cells)
└── BingoModal (win celebration)
```

### Core Logic Separation
- **Pure functions**: `src/utils/bingoLogic.ts` contains all game logic
- **Domain types**: `src/types/index.ts` defines shared interfaces
- **Data layer**: `src/data/questions.ts` contains prompt content

## Development Workflows

### Running & Building
- `npm run dev` - Start development server (Vite)
- `npm run build` - TypeScript compilation + Vite build
- `npm run test` - Vitest unit tests
- `npm run lint` - ESLint validation

### Testing Strategy
- **Pure function focus**: Test `bingoLogic.ts` functions extensively
- **Deterministic testing**: Mock `Math.random` for consistent board generation
- **Setup**: Global test config in `src/test/setup.ts`

### Deployment
- **Auto-deploy**: GitHub Actions deploys to GitHub Pages on `main` push
- **Base path**: Dynamic based on `VITE_REPO_NAME` environment variable

## Project Conventions

### TypeScript Patterns
- **Strict types**: All game entities have explicit interfaces
- **Props interfaces**: Each component defines its own `Props` interface
- **Hook return types**: Hooks return objects with state and actions separated

### Component Patterns
- **Props destructuring**: Always destructure props in function signature
- **Event handlers**: Use `on` prefix (e.g., `onSquareClick`, `onReset`)
- **Conditional rendering**: Use `&&` for simple conditions, ternary for alternatives

### Styling Approach
- **Tailwind CSS 4**: Use `@theme` for custom properties in `index.css`
- **Responsive design**: Mobile-first with `max-w-md` containers
- **Custom colors**: Defined theme variables for game states (marked, bingo, etc.)
- **Touch-friendly**: Large tap targets, no hover states on mobile

### File Organization
- **Co-location**: Related types/interfaces near their usage
- **Single responsibility**: Each file has one primary export
- **Import structure**: Types imported with `type` keyword

## Key Implementation Details

### Board Generation
- **5x5 grid**: 25 squares with center (index 12) as free space
- **Question randomization**: Fisher-Yates shuffle for fair distribution
- **ID system**: Sequential IDs 0-24 for grid positions

### Bingo Detection
- **Winning patterns**: Rows, columns, and both diagonals
- **Real-time checking**: After each square toggle
- **Visual feedback**: Winning squares highlighted with distinct styling

### State Persistence
- **Validation**: Strict schema validation before loading saved state
- **Error handling**: Graceful fallback to fresh state on corruption
- **Version management**: Schema versioning for future migrations

When modifying this codebase, maintain the separation between pure logic and React components, ensure all state changes go through the hook, and add tests for new game logic in `bingoLogic.test.ts`.