# Chewatabingo - Bingo Game Application

## Overview

Chewatabingo is a real-time multiplayer bingo game web application designed to run as a Telegram Mini App. Players can select different stake amounts (10, 20, or 50 ETB), choose bingo cards, and compete in timed bingo games. The application features a selection phase where players choose their cards, followed by a live game phase where numbers are called and players mark their cards, with the first player to complete a bingo pattern winning.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Problem**: Need for a responsive, mobile-first interface that works within Telegram WebApp constraints with multiple game phases.

**Solution**: Single-page application (SPA) with three screen states managed through JavaScript DOM manipulation:
- Landing screen for stake selection
- Card selection screen with countdown timer
- Game screen with real-time number calling and card marking
- Winner announcement overlay

**Design Pattern**: State machine pattern with screen transitions controlled by `switchScreen()` function, synchronized with server-side game phases via WebSocket.

**Key Decisions**:
- No framework dependencies - vanilla JavaScript for lightweight delivery
- Mobile-optimized layout using flexbox with viewport height units (dvh) to prevent scrolling
- CSS custom properties for consistent theming
- Touch-optimized UI elements for mobile interaction
- WebSocket connection for real-time synchronization with server

**Rationale**: Minimizes bundle size and initialization time, critical for Telegram Mini Apps with potential network constraints.

### Backend Architecture

**Problem**: Need real-time, bidirectional communication between server and multiple clients for game state synchronization.

**Solution**: Node.js with Express serving static files and WebSocket server handling real-time game logic.

**Core Components**:
1. **HTTP Server** (Express) - Serves static HTML, CSS, JS files
2. **WebSocket Server** (ws library) - Manages real-time game state and player connections
3. **Game State Manager** - Centralized state object managing game phases, timers, and player data

**Game State Machine**:
- `selection` phase (45 seconds) - Players choose cards
- `game` phase (30 seconds) - Numbers called at regular intervals
- `winner` display (5 seconds) - Show winner before reset

**State Synchronization**: Server broadcasts state updates to all connected clients, ensuring consistent game view across players.

**Pros**: 
- Real-time updates with low latency
- Simple architecture easy to reason about
- Scales well for moderate player counts

**Cons**:
- Stateful server (game state in memory)
- No persistence layer (game resets on server restart)

### Data Model

**Bingo Cards**: Pre-generated static card configurations stored in `cards.js` as a JavaScript object with 49+ card layouts. Each card is a 5x5 grid with center cell as free space (value 0).

**Player State**: Managed in server-side Map structure with:
- Unique player ID
- Username (from Telegram user data)
- Selected card ID
- Confirmation status
- Marked cells tracking

**Game Numbers**: Master list of 1-75 generated per game, with called numbers tracked separately.

**Rationale**: Static card generation ensures fairness and prevents client-side manipulation. In-memory storage appropriate for short game sessions.

### Client-Server Communication Protocol

**WebSocket Message Types**:
- `set_username` - Client identification
- `select_card` - Card selection during selection phase
- `confirm_card` - Lock in card choice
- `mark_cell` - Mark number on player's card
- `check_bingo` - Claim bingo win
- State broadcasts from server (game_state, number_called, winner_declared)

**Connection Management**: Auto-reconnect logic with exponential backoff (max 10 attempts) to handle network interruptions.

### Integration Points

**Telegram WebApp API**:
- `window.Telegram.WebApp` integration for mini app functionality
- `expand()` for full-screen experience
- User data extraction (`initDataUnsafe.user`) for username/identification
- Fallback to "Guest" for non-Telegram environments

**Rationale**: Dual-mode operation allows testing outside Telegram while providing enhanced features within the platform.

## External Dependencies

### NPM Packages
- **express** (^5.2.1) - HTTP server framework for serving static files
- **ws** (^8.18.3) - WebSocket library for real-time bidirectional communication
- **serve** (^14.2.5) - Static file serving utility (development/deployment)

### Browser APIs
- **WebSocket API** - Real-time client-server communication
- **Telegram WebApp API** - Integration with Telegram platform features

### Hosting Requirements
- Node.js runtime environment
- WebSocket support (both HTTP and HTTPS/WSS protocols)
- Static file serving capability

**Note**: No database currently configured. Application stores all state in memory, which resets on server restart. This is suitable for short-lived game sessions but may need persistence layer (e.g., PostgreSQL with Drizzle ORM) for features like player statistics, wallet balances, or game history.