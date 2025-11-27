# Ranker

**Make decisions with friends via ranked voting!**

A real-time collaborative voting application that allows groups to create polls, submit nominations, and determine results using ranked-choice voting. Built with modern web technologies and WebSocket communication for instant updates.

## Architecture Overview

This is a monorepo project with three main workspaces:

```
ranker/
├── client/          # React frontend application
├── server/          # NestJS backend API and WebSocket server
├── shared/          # Shared TypeScript types between client and server
└── docker-compose.yml
```

### Technology Stack

#### Client
- **React 17** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Valtio** - Proxy-based state management
- **Socket.IO Client** - Real-time WebSocket communication
- **Tailwind CSS** - Utility-first styling
- **Storybook** - Component development and documentation
- **Jest + Testing Library** - Testing framework

#### Server
- **NestJS** - Progressive Node.js framework
- **TypeScript** - Type safety
- **Socket.IO** - WebSocket server
- **Redis (RedisJSON)** - In-memory data store for poll state
- **JWT** - Authentication and authorization
- **class-validator** - DTO validation
- **Jest** - Testing framework

#### Shared
- Common TypeScript type definitions used across client and server

## How It Works

### Application Flow

1. **Create or Join Poll**
   - Admin creates a poll with a topic and votes-per-voter limit
   - Participants join using a poll ID
   - JWT tokens authenticate and track users

2. **Waiting Room**
   - Participants see who has joined
   - Admin can start the poll when ready
   - Real-time updates via WebSockets

3. **Nominations**
   - Participants submit nominations (e.g., restaurant choices)
   - All nominations are visible to everyone
   - Admin can remove inappropriate nominations

4. **Voting**
   - Participants rank their preferred nominations
   - Drag-and-drop interface for ranking
   - Each voter can select up to the configured limit

5. **Results**
   - Ranked-choice voting algorithm calculates winners
   - Results displayed with scores
   - Admin can close the poll

### Key Features

- **Real-time Synchronization**: All poll updates propagate instantly via WebSockets
- **Persistent State**: Redis stores complete poll state with JSON support
- **Token-based Auth**: JWT tokens identify users and prevent unauthorized actions
- **Admin Controls**: Poll creator has special permissions to manage poll lifecycle
- **Ranked Voting Algorithm**: Implements weighted scoring based on rank positions

### Data Flow

1. **HTTP REST API** (`/polls`): Initial poll creation and joining
2. **WebSocket Gateway**: All subsequent operations (nominations, voting, results)
3. **Redis Repository**: Single source of truth for poll state
4. **Shared Types**: Type-safe communication between client and server

## Prerequisites

- **Node.js** (v14+)
- **npm** (v7+ for workspaces support)
- **Docker** and **Docker Compose** (for Redis)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd ranker
```

2. Install dependencies for all workspaces:
```bash
npm install
```

This will install dependencies for the root project, client, server, and shared workspaces.

## Running the Application

### Option 1: Run Everything with One Command

Start Redis, server, and client simultaneously:

```bash
npm run start
```

This command:
- Starts Redis in Docker container (port 6379)
- Waits for Redis to be ready
- Starts NestJS server in watch mode (port 8080)
- Starts Vite dev server (port 8080 for client)

### Option 2: Run Services Individually

#### Start Redis:
```bash
npm run docker:compose
```

#### Start Server (in separate terminal):
```bash
npm run server:dev
```

The server will be available at `http://localhost:8080`

#### Start Client (in separate terminal):
```bash
npm run client:dev
```

The client will be available at `http://localhost:8080` (or check terminal for actual port)

### Stopping Services

Stop all Docker containers:
```bash
npm run stop
```

## Development

### Running Storybook

View and develop UI components in isolation:

```bash
npm run storybook
```

Storybook will be available at `http://localhost:6006`

### Running Tests

#### Client tests:
```bash
npm run test --workspace=client
```

With coverage:
```bash
npm run test:cover --workspace=client
```

#### Server tests:
```bash
npm run test --workspace=server
```

With coverage:
```bash
npm run test:cov --workspace=server
```

### Linting

#### Client:
```bash
npm run lint --workspace=client
```

#### Server:
```bash
npm run lint --workspace=server
```

### Building for Production

#### Build client:
```bash
npm run build --workspace=client
```

#### Build server:
```bash
npm run build --workspace=server
```

## Project Structure

### Client (`/client`)

```
client/src/
├── pages/              # Page components (Welcome, Create, Join, WaitingRoom, Voting, Results)
├── components/         # Reusable components
│   ├── ui/            # UI primitives (buttons, loaders, modals, etc.)
│   ├── NominationForm.tsx
│   ├── ParticipantList.tsx
│   └── ResultsList.tsx
├── stories/           # Storybook stories
├── api.ts             # HTTP API calls
├── socket-io.ts       # WebSocket connection setup
├── state.ts           # Valtio state management
├── Pages.tsx          # Main routing component
└── App.tsx            # Application entry point
```

### Server (`/server`)

```
server/src/
├── polls/
│   ├── polls.controller.ts    # HTTP REST endpoints
│   ├── polls.gateway.ts        # WebSocket event handlers
│   ├── polls.service.ts        # Business logic
│   ├── polls.repository.ts     # Redis data access
│   ├── getResults.ts           # Voting algorithm
│   ├── types.ts                # Internal types
│   ├── dtos.ts                 # Data transfer objects
│   ├── controller-auth.guard.ts # HTTP auth guard
│   └── gateway-admin.guard.ts   # WebSocket admin guard
├── exceptions/         # Custom WebSocket exception filters
├── socket-io-adapter.ts # Socket.IO adapter with CORS
├── redis.module.ts     # Redis connection module
├── modules.config.ts   # Environment configuration
└── main.ts            # Application bootstrap
```

### Shared (`/shared`)

```
shared/
├── poll-types.ts      # Poll, Nomination, Rankings types
└── index.ts           # Exports
```

## Configuration

### Environment Variables

Server configuration is managed through environment variables. Create a `.env` file in the `server/` directory:

```env
PORT=8080
CLIENT_PORT=8080
REDIS_HOST=localhost
REDIS_PORT=6379
POLL_DURATION=7200
JWT_SECRET=your-secret-key-here
```

### Redis

The project uses **RedisJSON** module for native JSON support. This is configured in `docker-compose.yml` with the `redislabs/rejson:2.0.0` image.

## API Overview

### HTTP Endpoints

- `POST /polls` - Create a new poll (returns poll data and access token)
- `POST /polls/join` - Join existing poll (returns poll data and access token)
- `POST /polls/rejoin` - Rejoin poll with existing token

### WebSocket Events

#### Client → Server
- `remove_participant` - Admin removes a participant
- `nominate` - Submit a nomination
- `remove_nomination` - Admin removes a nomination
- `start_vote` - Admin starts voting phase
- `submit_rankings` - Submit vote rankings
- `close_poll` - Admin closes poll and calculates results
- `cancel_poll` - Admin cancels poll

#### Server → Client
- `poll_updated` - Broadcast poll state changes to all clients

## Contributing

1. Follow the existing code style
2. Write tests for new features
3. Update Storybook stories for UI components
4. Ensure all lints pass before committing

## License

ISC

## Credits

Original project by Jacob Goodwin

