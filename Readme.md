AI Voice Agents Challenge - Starter Repository
Welcome to the AI Voice Agents Challenge by murf.ai!

About the Challenge
We just launched Murf Falcon – the consistently fastest TTS API, and you're going to be among the first to test it out in ways never thought before!

Build 10 AI Voice Agents over the course of 10 Days along with help from our devs and the community champs, and win rewards!

How It Works
One task to be provided everyday along with a GitHub repo for reference
Build a voice agent with specific personas and skills
Post on GitHub and share with the world on LinkedIn!
Repository Structure
This is a monorepo that contains both the backend and frontend for building voice agent applications. It's designed to be your starting point for each day's challenge task.

falcon-tdova-nov25-livekit/
├── backend/          # LiveKit Agents backend with Murf Falcon TTS
├── frontend/         # React/Next.js frontend for voice interaction
├── start_app.sh      # Convenience script to start all services
└── README.md         # This file
Backend
The backend is based on LiveKit's agent-starter-python with modifications to integrate Murf Falcon TTS for ultra-fast, high-quality voice synthesis.

Features:

Complete voice AI agent framework using LiveKit Agents
Murf Falcon TTS integration for fastest text-to-speech
LiveKit Turn Detector for contextually-aware speaker detection
Background voice cancellation
Integrated metrics and logging
Complete test suite with evaluation framework
Production-ready Dockerfile

→ Backend Documentation
LiveKit Agents Starter - Python (with Murf Falcon TTS)
🎙️ This is part of the AI Voice Agents Challenge by murf.ai

This backend is configured to use Murf Falcon - the consistently fastest TTS API - for ultra-fast voice synthesis. See the main README for complete setup instructions and challenge details.

A complete starter project for building voice AI apps with LiveKit Agents for Python and LiveKit Cloud.

Based on: livekit-examples/agent-starter-python

The starter project includes:

A simple voice AI assistant, ready for extension and customization
A voice AI pipeline with models from OpenAI, Cartesia, and AssemblyAI served through LiveKit Cloud
Easily integrate your preferred LLM, STT, and TTS instead, or swap to a realtime model like the OpenAI Realtime API
Eval suite based on the LiveKit Agents testing & evaluation framework
LiveKit Turn Detector for contextually-aware speaker detection, with multilingual support
Background voice cancellation
Integrated metrics and logging
A Dockerfile ready for production deployment
This starter app is compatible with any custom web/mobile frontend or SIP-based telephony.

Coding agents and MCP
This project is designed to work with coding agents like Cursor and Claude Code.

To get the most out of these tools, install the LiveKit Docs MCP server.

For Cursor, use this link:

Install MCP Server

For Claude Code, run this command:

claude mcp add --transport http livekit-docs https://docs.livekit.io/mcp
For Codex CLI, use this command to install the server:

codex mcp add --url https://docs.livekit.io/mcp livekit-docs
For Gemini CLI, use this command to install the server:

gemini mcp add --transport http livekit-docs https://docs.livekit.io/mcp
The project includes a complete AGENTS.md file for these assistants. You can modify this file your needs. To learn more about this file, see https://agents.md.

Dev Setup
Clone the repository and install dependencies to a virtual environment:

cd agent-starter-python
uv sync
Sign up for LiveKit Cloud then set up the environment by copying .env.example to .env.local and filling in the required keys:

LIVEKIT_URL
LIVEKIT_API_KEY
LIVEKIT_API_SECRET
You can load the LiveKit environment automatically using the LiveKit CLI:

lk cloud auth
lk app env -w -d .env.local
Run the agent
Before your first run, you must download certain models such as Silero VAD and the LiveKit turn detector:

uv run python src/agent.py download-files
Next, run this command to speak to your agent directly in your terminal:

uv run python src/agent.py console
To run the agent for use with a frontend or telephony, use the dev command:

uv run python src/agent.py dev
In production, use the start command:

uv run python src/agent.py start
Frontend & Telephony
Get started quickly with our pre-built frontend starter apps, or add telephony support:

Platform	Link	Description
Web	livekit-examples/agent-starter-react	Web voice AI assistant with React & Next.js
iOS/macOS	livekit-examples/agent-starter-swift	Native iOS, macOS, and visionOS voice AI assistant
Flutter	livekit-examples/agent-starter-flutter	Cross-platform voice AI assistant app
React Native	livekit-examples/voice-assistant-react-native	Native mobile app with React Native & Expo
Android	livekit-examples/agent-starter-android	Native Android app with Kotlin & Jetpack Compose
Web Embed	livekit-examples/agent-starter-embed	Voice AI widget for any website
Telephony	📚 Documentation	Add inbound or outbound calling to your agent
For advanced customization, see the complete frontend guide.

Tests and evals
This project includes a complete suite of evals, based on the LiveKit Agents testing & evaluation framework. To run them, use pytest.

uv run pytest
Using this template repo for your own project
Once you've started your own project based on this repo, you should:

Check in your uv.lock: This file is currently untracked for the template, but you should commit it to your repository for reproducible builds and proper configuration management. (The same applies to livekit.toml, if you run your agents in LiveKit Cloud)

Remove the git tracking test: Delete the "Check files not tracked in git" step from .github/workflows/tests.yml since you'll now want this file to be tracked. These are just there for development purposes in the template repo itself.

Add your own repository secrets: You must add secrets for LIVEKIT_URL, LIVEKIT_API_KEY, and LIVEKIT_API_SECRET so that the tests can run in CI.

Deploying to production
This project is production-ready and includes a working Dockerfile. To deploy it to LiveKit Cloud or another environment, see the deploying to production guide.

Self-hosted LiveKit
You can also self-host LiveKit instead of using LiveKit Cloud. See the self-hosting guide for more information. If you choose to self-host, you'll need to also use model plugins instead of LiveKit Inference and will need to remove the LiveKit Cloud noise cancellation plugin.

Frontend
The frontend is based on LiveKit's agent-starter-react, providing a modern, beautiful UI for interacting with your voice agents.

Features:

Real-time voice interaction with LiveKit Agents
Camera video streaming support
Screen sharing capabilities
Audio visualization and level monitoring
Light/dark theme switching
Highly customizable branding and UI

→ Frontend Documentation
Agent Starter for React
🎙️ This is part of the AI Voice Agents Challenge by murf.ai

This frontend is designed to work with the Murf Falcon-powered backend for ultra-fast voice interactions. See the main README for complete setup instructions and challenge details.

This is a starter template for LiveKit Agents that provides a simple voice interface using the LiveKit JavaScript SDK. It supports voice, transcriptions, and virtual avatars.

Based on: livekit-examples/agent-starter-react

Also available for: Android • Flutter • Swift • React Native

App screenshot
Features:
Real-time voice interaction with LiveKit Agents
Camera video streaming support
Screen sharing capabilities
Audio visualization and level monitoring
Virtual avatar integration
Light/dark theme switching with system preference detection
Customizable branding, colors, and UI text via configuration
This template is built with Next.js and is free for you to use or modify as you see fit.

Project structure
agent-starter-react/
├── app/
│   ├── (app)/
│   ├── api/
│   ├── components/
│   ├── fonts/
│   ├── globals.css
│   └── layout.tsx
├── components/
│   ├── livekit/
│   ├── ui/
│   ├── app.tsx
│   ├── session-view.tsx
│   └── welcome.tsx
├── hooks/
├── lib/
├── public/
└── package.json
Getting started
Tip

If you'd like to try this application without modification, you can deploy an instance in just a few clicks with LiveKit Cloud Sandbox.

Open on LiveKit

Run the following command to automatically clone this template.

lk app create --template agent-starter-react
Then run the app with:

pnpm install
pnpm dev
And open http://localhost:3000 in your browser.

You'll also need an agent to speak with. Try our starter agent for Python, Node.js, or create your own from scratch.

Configuration
This starter is designed to be flexible so you can adapt it to your specific agent use case. You can easily configure it to work with different types of inputs and outputs:

Example: App configuration (app-config.ts)
export const APP_CONFIG_DEFAULTS: AppConfig = {
  companyName: 'LiveKit',
  pageTitle: 'LiveKit Voice Agent',
  pageDescription: 'A voice agent built with LiveKit',

  supportsChatInput: true,
  supportsVideoInput: true,
  supportsScreenShare: true,
  isPreConnectBufferEnabled: true,

  logo: '/lk-logo.svg',
  accent: '#002cf2',
  logoDark: '/lk-logo-dark.svg',
  accentDark: '#1fd5f9',
  startButtonText: 'Start call',

  // for LiveKit Cloud Sandbox
  sandboxId: undefined,
  agentName: undefined,
};
You can update these values in app-config.ts to customize branding, features, and UI text for your deployment.

Note

The sandboxId and agentName are for the LiveKit Cloud Sandbox environment. They are not used for local development.

Environment Variables
You'll also need to configure your LiveKit credentials in .env.local (copy .env.example if you don't have one):

LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
LIVEKIT_URL=https://your-livekit-server-url
These are required for the voice agent functionality to work with your LiveKit project.


Quick Start
Prerequisites
Make sure you have the following installed:

Python 3.9+ with uv package manager
Node.js 18+ with pnpm
LiveKit CLI (optional but recommended)
LiveKit Server for local development
1. Clone the Repository
git clone <your-repo-url>
cd falcon-tdova-nov25-livekit
2. Backend Setup
cd backend

# Install dependencies
uv sync

# Copy environment file and configure
cp .env.example .env.local

# Edit .env.local with your credentials:
# - LIVEKIT_URL
# - LIVEKIT_API_KEY
# - LIVEKIT_API_SECRET
# - MURF_API_KEY (for Falcon TTS)
# - GOOGLE_API_KEY (for Gemini LLM)
# - DEEPGRAM_API_KEY (for Deepgram STT)

# Download required models
uv run python src/agent.py download-files
For LiveKit Cloud users, you can automatically populate credentials:

lk cloud auth
lk app env -w -d .env.local
3. Frontend Setup
cd frontend

# Install dependencies
pnpm install

# Copy environment file and configure
cp .env.example .env.local

# Edit .env.local with the same LiveKit credentials
4. Run the Application
Install livekit server
brew install livekit
You have two options:

Option A: Use the convenience script (runs everything)
# From the root directory
chmod +x start_app.sh
./start_app.sh
This will start:

LiveKit Server (in dev mode)
Backend agent (listening for connections)
Frontend app (at http://localhost:3000)
Option B: Run services individually
# Terminal 1 - LiveKit Server
livekit-server --dev

# Terminal 2 - Backend Agent
cd backend
uv run python src/agent.py dev

# Terminal 3 - Frontend
cd frontend
pnpm dev
Then open http://localhost:3000 in your browser!

Daily Challenge Tasks
Each day, you'll receive a new task that builds upon your voice agent. The tasks will help you:

Implement different personas and conversation styles
Add custom tools and capabilities
Integrate with external APIs
Build domain-specific agents (customer service, tutoring, etc.)
Optimize performance and user experience
Stay tuned for daily task announcements!

Documentation & Resources
Murf Falcon TTS Documentation
LiveKit Agents Documentation
Original Backend Template
Original Frontend Template
Testing
The backend includes a comprehensive test suite:

cd backend
uv run pytest
Learn more about testing voice agents in the LiveKit testing documentation.

Contributing & Community
This is a challenge repository, but we encourage collaboration and knowledge sharing!

Share your solutions and learnings on GitHub
Post about your progress on LinkedIn
Join the LiveKit Community Slack
Connect with other challenge participants
License
This project is based on MIT-licensed templates from LiveKit and includes integration with Murf Falcon. See individual LICENSE files in backend and frontend directories for details.

Have Fun!
Remember, the goal is to learn, experiment, and build amazing voice AI agents. Don't hesitate to be creative and push the boundaries of what's possible with Murf Falcon and LiveKit!

Good luck with the challenge!

Built for the AI Voice Agents Challenge by murf.ai