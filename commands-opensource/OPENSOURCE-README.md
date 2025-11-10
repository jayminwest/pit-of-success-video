# Open-Source Claude Code Commands Directory

This is a **sanitized copy** of the `.claude/commands/` directory from the KotaDB project, shared as a reference implementation for the "Pit of Success" approach to LLM-assisted development.

## What This Is

This directory contains **62 markdown files** organized into a comprehensive slash command system for Claude Code. It demonstrates:

- **Multi-layered documentation** (app, automation, testing, workflows)
- **Conditional documentation loading** (smart context injection based on work area)
- **Integration with MCP servers** (KotaDB, Playwright, Supabase)
- **Comprehensive testing philosophy** (anti-mocking, migration sync validation)
- **Real-world CI/CD patterns** (GitHub Actions, Vercel deployments)
- **Automated developer workflows** (3-phase ADW system with atomic agents)

## What Was Redacted

For security and privacy, the following changes were made from the original:

1. **API Keys**: Example Supabase and Kota API keys replaced with placeholders
2. **User Paths**: Absolute file paths generalized to use `~` notation
3. **Internal Projects**: References to unrelated internal project names removed
4. **Homeserver Commands**: Private automation commands removed
5. **Safety Comments**: Added clarifications for local development credentials

**Everything else is preserved exactly as used in production.**

## How to Use This

1. Copy this directory to your own project as `.claude/commands/`
2. Customize the content to match your project structure and workflows
3. Reference the patterns and organization as a starting point
4. Adapt the slash commands to your team's needs

## Key Features

### Organized by Domain
```
app/          - Application-specific commands (dev setup, schema planning)
automation/   - Automated workflow helpers (branch naming, plan finding)
ci/           - CI/CD investigation and configuration
docs/         - Architecture, database, testing, and workflow documentation
git/          - Git operations (commits, PRs)
issues/       - Issue management (classification, prioritization)
tasks/        - Task tracking and phase management
testing/      - Testing standards and guidelines
tools/        - Development tool setup (bun, dependencies)
validation/   - Implementation validation helpers
workflows/    - High-level workflows (plan, implement, review, build)
worktree/     - Git worktree management
```

### Conditional Documentation

The `docs/conditional_docs.md` pattern allows Claude to load relevant documentation based on the current work context, reducing token usage and improving relevance.

### Integration Examples

- **Supabase MCP**: Database migrations, SQL execution, advisory checks
- **Playwright MCP**: Browser automation for testing
- **KotaDB MCP**: Code search and dependency analysis (self-dogfooding!)

### Testing Philosophy

The `testing/` directory demonstrates an **anti-mocking** approach where all tests use real database connections for production parity. See `docs/anti-mock.md` for details.

### Automation Workflows

The `workflows/` directory shows a 3-phase ADW (Automated Developer Workflow) system:
1. **Plan Phase**: Requirements gathering and implementation planning
2. **Implementation Phase**: Atomic task execution with validation
3. **Review Phase**: Quality assurance and PR preparation

## Verification

This `.claude/commands/` structure is **production-proven** and powers:
- Automated issue-to-PR workflows
- CI failure investigation and fixes
- Database migration management
- End-to-end testing with browser automation
- Multi-repository dependency analysis

## License

This directory structure and documentation is provided as-is for reference purposes. Adapt freely for your own projects.

## Questions?

This was shared as part of a "Pit of Success" video on LLM-assisted development. The structure is designed to guide Claude Code toward correct, consistent, and well-tested implementations.

For the philosophy behind this approach, see:
- `docs/anti-mock.md` - Testing without mocks
- `workflows/adw-architecture.md` - Automated developer workflow design
- `docs/prompt-code-alignment.md` - Keeping documentation and code in sync

---

**Note**: This is a reference implementation. Your project's needs will differ. Use this as inspiration, not a rigid template.
