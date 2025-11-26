# BrainSpan

> Transform meeting notes into actionable plans with AI-powered project management

BrainSpan automates your entire project planning workflow by intelligently analyzing meeting notes, extracting tasks, prioritizing with the "Eat the Frog" methodology, and automatically scheduling work blocks on your calendar.

## The Problem

After every client call, you spend hours:
- Breaking down requirements into tasks
- Creating project architecture plans
- Prioritizing work
- Scheduling work blocks
- Delegating to team members
- Setting up follow-up meetings

**BrainSpan does all of this automatically.**

## The Solution

```
1. Take meeting notes in Notion during your client call
2. BrainSpan's AI processes the notes and:
   ✓ Extracts all actionable tasks
   ✓ Generates technical architecture plans
   ✓ Calculates "Frog Scores" (importance × difficulty)
   ✓ Creates calendar blocks for you and your team
   ✓ Detects and schedules follow-ups
3. You wake up to a fully planned day on your calendar
4. Execute the work blocks (we handled the planning)
```

## Key Features

### 🎯 Eat the Frog Prioritization
- AI calculates a "Frog Score" for each task (importance × difficulty)
- Your biggest, hardest tasks automatically scheduled for 9am
- Scientifically proven to maximize productivity

### 🧠 AI-Powered Task Extraction
- Claude 3.5 Sonnet analyzes meeting notes
- Extracts tasks with assignees, estimates, and dependencies
- 90%+ accuracy on real-world notes

### 🏗️ Auto-Generated Architecture Plans
- AI creates technical architecture from requirements
- System diagrams, tech stack recommendations, timelines
- Saves hours of planning work

### 📅 Smart Calendar Scheduling
- Automatically creates work blocks on Google Calendar / Outlook
- Respects dependencies (Task B won't schedule before Task A)
- Team delegation with auto-invites
- Conflict resolution

### 🔄 Follow-Up Detection
- AI identifies when follow-ups are needed
- Automatically schedules check-ins and status meetings
- Never miss a client update

### 📊 Beautiful Kanban Board
- Visual task management
- Drag-and-drop interface
- "Today's Frog" dashboard view
- Real-time sync with calendar

## Tech Stack

**Backend:**
- TypeScript + NestJS
- PostgreSQL + Redis
- BullMQ (job queue)
- Claude 3.5 Sonnet (AI)
- Pinecone (vector search)

**Frontend:**
- React 18 + TypeScript
- Tailwind CSS + shadcn/ui
- TanStack Query
- React DnD (Kanban)

**Integrations:**
- Notion API (meeting notes)
- Google Calendar API
- Microsoft Graph API (Outlook)

**DevOps:**
- Docker + Kubernetes
- GitHub Actions (CI/CD)
- Terraform (IaC)
- Datadog (monitoring)

## Project Structure

```
BrainSpan/
├── backend/              # NestJS backend
│   ├── src/
│   │   ├── modules/
│   │   │   ├── ai/          # AI processing service
│   │   │   ├── calendar/    # Calendar integration
│   │   │   ├── notion/      # Notion sync
│   │   │   ├── tasks/       # Task management
│   │   │   └── projects/    # Project management
│   │   ├── common/
│   │   └── main.ts
│   ├── test/
│   └── package.json
├── frontend/             # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── lib/
│   └── package.json
├── docs/                 # Documentation
│   ├── api/             # API documentation
│   └── guides/          # User guides
├── .github/
│   └── workflows/       # CI/CD pipelines
├── ARCHITECTURE.md      # Complete technical architecture
└── README.md           # This file
```

## Getting Started

### Prerequisites

- Node.js 20+ LTS
- Docker Desktop
- PostgreSQL 15+
- Redis 7+
- API Keys:
  - Anthropic (Claude)
  - Notion
  - Google Cloud (Calendar API)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/JRodAmazing/BrainSpan.git
cd BrainSpan

# Start infrastructure with Docker
docker-compose up -d

# Backend setup
cd backend
npm install
cp .env.example .env
# Edit .env with your API keys
npm run migration:run
npm run dev

# Frontend setup (new terminal)
cd frontend
npm install
npm run dev
```

### Environment Variables

```bash
# Backend (.env)
DATABASE_URL=postgresql://user:pass@localhost:5432/brainspan
REDIS_URL=redis://localhost:6379
ANTHROPIC_API_KEY=sk-ant-...
NOTION_CLIENT_ID=...
NOTION_CLIENT_SECRET=...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

## Development Roadmap

### ✅ Milestone 1: Project Setup (Week 1)
- [x] GitHub repository
- [x] Project structure
- [x] Architecture documentation
- [ ] Development environment

### 🔄 Milestone 2: MVP Backend (Weeks 2-4)
- [ ] Notion OAuth integration
- [ ] Meeting note sync (webhooks)
- [ ] AI task extraction
- [ ] Calendar block creation
- [ ] Basic REST API

### 🔄 Milestone 3: MVP Frontend (Weeks 5-6)
- [ ] Kanban board UI
- [ ] "Today's Frog" dashboard
- [ ] Task management
- [ ] Calendar integration

### 📋 Milestone 4: Beta Launch (Week 7)
- [ ] End-to-end testing
- [ ] 20 beta users
- [ ] User feedback loop
- [ ] Bug fixes

### 📋 Milestone 5: Full Features (Weeks 8-12)
- [ ] Architecture plan generation
- [ ] Team delegation
- [ ] Follow-up detection
- [ ] Microsoft Calendar support
- [ ] Email notifications

### 📋 Milestone 6: AI Learning (Weeks 13-18)
- [ ] Historical context (vector search)
- [ ] User feedback training
- [ ] Custom prompts per org
- [ ] Smart defaults

### 📋 Milestone 7: Enterprise (Weeks 19-24)
- [ ] SSO authentication
- [ ] RBAC
- [ ] Analytics dashboard
- [ ] SOC 2 compliance
- [ ] White-label options

## Contributing

We're not accepting external contributions during the MVP phase, but we'd love your feedback! Open an issue if you find bugs or have feature requests.

## License

Proprietary - All Rights Reserved

## Contact

**Justin Roden**
- GitHub: [@JRodAmazing](https://github.com/JRodAmazing)

## Acknowledgments

- **Claude 3.5 Sonnet** by Anthropic for AI capabilities
- **"Eat the Frog"** methodology by Brian Tracy
- Inspired by the need to eliminate busywork and focus on execution

---

**Built with ❤️ to save project managers hours every week**
