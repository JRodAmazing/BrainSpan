# Contributing to BrainSpan

Thank you for your interest in contributing to BrainSpan! This document provides guidelines for development workflow, code standards, and best practices.

## Development Workflow

### 1. Branch Strategy

We use **Git Flow** for branch management:

- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Urgent production fixes

### 2. Branch Naming Convention

```
feature/task-extraction-service
bugfix/calendar-sync-timeout
hotfix/notion-webhook-crash
```

### 3. Commit Message Format

Use **Conventional Commits**:

```
type(scope): subject

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(ai): implement task extraction with Claude 3.5 Sonnet
fix(calendar): resolve timezone offset issue in block scheduling
docs(readme): update installation instructions
```

### 4. Pull Request Process

1. Create a feature branch from `develop`
2. Make your changes with descriptive commits
3. Write/update tests
4. Ensure all tests pass: `npm test`
5. Lint your code: `npm run lint`
6. Push your branch to GitHub
7. Create a Pull Request to `develop`
8. Request review from at least one team member
9. Address review feedback
10. Merge after approval

## Code Standards

### TypeScript

- Use **TypeScript strict mode**
- Prefer `interface` over `type` for object shapes
- Use `const` over `let` when possible
- Avoid `any` - use proper types or `unknown`

**Example:**
```typescript
// Good
interface Task {
  id: string;
  title: string;
  frogScore: number;
}

// Avoid
type Task = {
  id: any;
  title: any;
  frogScore: any;
};
```

### Naming Conventions

- **Files**: kebab-case (`task-extraction.service.ts`)
- **Classes**: PascalCase (`TaskExtractionService`)
- **Functions/Variables**: camelCase (`calculateFrogScore`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_FROG_SCORE`)
- **Interfaces**: PascalCase with 'I' prefix optional (`Task` or `ITask`)

### Code Formatting

- Use **Prettier** for consistent formatting
- Run `npm run format` before committing
- 2-space indentation
- Single quotes for strings
- Trailing commas in multi-line objects/arrays

### Testing

- Write unit tests for all business logic
- Aim for >80% code coverage
- Use descriptive test names

**Example:**
```typescript
describe('calculateFrogScore', () => {
  it('should return high score for important and difficult tasks', () => {
    const task = { importance: 10, difficulty: 10, urgency: 5 };
    expect(calculateFrogScore(task)).toBe(102.5);
  });

  it('should return low score for unimportant easy tasks', () => {
    const task = { importance: 1, difficulty: 1, urgency: 1 };
    expect(calculateFrogScore(task)).toBe(1.5);
  });
});
```

## Architecture Patterns

### Backend (NestJS)

- Use **dependency injection** for all services
- Separate concerns: Controllers → Services → Repositories
- Use **DTOs** for request/response validation
- Implement **guards** for authentication/authorization

**Directory Structure:**
```
src/
├── modules/
│   ├── tasks/
│   │   ├── tasks.controller.ts
│   │   ├── tasks.service.ts
│   │   ├── tasks.module.ts
│   │   ├── entities/
│   │   │   └── task.entity.ts
│   │   └── dto/
│   │       ├── create-task.dto.ts
│   │       └── update-task.dto.ts
│   └── ai/
│       ├── ai.service.ts
│       └── ai.module.ts
```

### Frontend (React)

- Use **functional components** with hooks
- Extract reusable logic into **custom hooks**
- Use **TanStack Query** for server state
- Use **Zustand** for client-side state
- Follow **shadcn/ui** component patterns

**Directory Structure:**
```
src/
├── components/
│   ├── ui/          # shadcn components
│   ├── kanban/
│   └── calendar/
├── hooks/
│   ├── useTask.ts
│   └── useFrogScore.ts
├── lib/
│   ├── api.ts
│   └── utils.ts
└── pages/
    ├── Dashboard.tsx
    └── KanbanBoard.tsx
```

## Environment Setup

### Required Tools

- Node.js 20+ LTS
- Docker Desktop
- PostgreSQL 15+
- Redis 7+
- Git

### API Keys (Development)

Obtain test API keys from:
- Anthropic (Claude): https://console.anthropic.com
- Notion: https://www.notion.so/my-integrations
- Google Cloud: https://console.cloud.google.com

Store in `.env` (never commit this file!)

## Database Migrations

### Creating a Migration

```bash
cd backend
npm run migration:generate -- src/database/migrations/AddTaskDependencies
```

### Running Migrations

```bash
npm run migration:run
```

### Reverting Migrations

```bash
npm run migration:revert
```

## Testing Strategy

### Unit Tests

- Test individual functions/methods
- Mock external dependencies
- Fast execution (<1s per test)

```bash
npm test
```

### Integration Tests

- Test API endpoints end-to-end
- Use test database
- Slower execution

```bash
npm run test:e2e
```

### Test Coverage

```bash
npm run test:cov
```

**Minimum Coverage:**
- Statements: 80%
- Branches: 75%
- Functions: 80%
- Lines: 80%

## Documentation

### Code Comments

- Use JSDoc for public APIs
- Explain **why**, not **what**
- Keep comments up-to-date

**Example:**
```typescript
/**
 * Calculates the "Frog Score" for a task based on Eat the Frog methodology.
 * Higher scores indicate tasks that should be tackled first thing in the morning.
 *
 * @param task - The task to score
 * @returns Frog score (0-100+)
 */
export function calculateFrogScore(task: Task): number {
  // Formula: (Importance × Difficulty) + (Urgency × 0.5)
  return (task.importance * task.difficulty) + (task.urgency * 0.5);
}
```

### API Documentation

- Document all endpoints with **Swagger/OpenAPI**
- Include request/response examples
- Document error codes

## Performance Guidelines

### Backend

- Use **database indexes** for frequently queried fields
- Implement **caching** with Redis for expensive operations
- Use **queue workers** (BullMQ) for long-running tasks
- Set **timeouts** on external API calls

### Frontend

- Use **React.memo** for expensive components
- Implement **virtualization** for long lists
- Lazy load routes with **React.lazy**
- Optimize images (WebP, lazy loading)

## Security Best Practices

- **Never commit secrets** (API keys, passwords)
- **Validate all inputs** with Zod/class-validator
- **Sanitize user content** before rendering
- Use **parameterized queries** (TypeORM does this)
- Implement **rate limiting** on API endpoints
- Use **HTTPS** in production

## Questions?

If you have questions about contributing, please:
1. Check the [ARCHITECTURE.md](./ARCHITECTURE.md) document
2. Search existing GitHub issues
3. Open a new issue with the `question` label

## License

By contributing to BrainSpan, you agree that your contributions will be licensed under the project's license.
