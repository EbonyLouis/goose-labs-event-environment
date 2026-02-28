# Goose Labs Event Environment

A portable developer onboarding environment built for the Goose open-source Developer Relations team.

Goose Labs enables developers to start using Goose immediately at conferences and events without local setup. The system provides a self-serve, hands-on environment that allows DevRel teams to run consistent demos even without a technical advocate present.

Originally used at developer conferences and booths, Goose Labs allowed attendees to jump in and start building with Goose in minutes.

## Purpose

Developer events often require complex setup and constant technical support. Goose Labs was designed to solve this problem by creating a portable developer environment that:

- Enables instant hands-on Goose usage at events
- Allows developers to start building without installation
- Provides consistent demo environments across conferences
- Reduces DevRel setup overhead
- Supports self-serve booth experiences

## Prerequisites

- Node.js installed
- Goose AI installed and running (`goose web` should be running on port 8080)
- Git

## Setup

## Setup

1. Clone this repository:

```bash
git clone https://github.com/EbonyLouis/goose-labs-event-environment.git
cd goose-labs-event-environment
```

2. Install dependencies:
```
npm install
```

3. Start the Goose Labs environment:

```
./start-Lab.sh
```

## How It Works

The Goose Labs environment provides a split-screen developer experience designed for fast onboarding and hands-on experimentation.

### Environment Components

- Goose Web interface for prompting and building
- Live code preview
- Session-based developer environments

### Lab Sessions

When a new Lab session is started:

- A unique session ID is generated
- Project files are created in `Labs/{sessionId}/`
- The preview updates automatically
- Each developer gets an isolated environment

### File Structure

- `goose-launcher.html` – Main interface
- `session-writer.js` – Session management server
- `start-Lab.sh` – Environment startup script
- `Labs/` – Session-specific project directories

# Features

- Split-screen Goose + preview environment
- Real-time code preview
- Automatic session management
- Isolated developer sessions
- HTML, CSS, and JavaScript support
- Optional webcam support for interactive Labs
- Dark and light theme toggle