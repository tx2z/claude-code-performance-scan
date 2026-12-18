# Claude Code Performance Scan

A comprehensive performance analysis plugin for [Claude Code](https://claude.ai/claude-code) that detects performance bottlenecks and optimization opportunities using specialized AI agents.

## Features

- **Algorithm Complexity Analysis** - Detects O(n^2) or worse patterns, missing memoization
- **Memory Leak Detection** - Finds memory leaks, unbounded caches, closure retention
- **Database Optimization** - Identifies N+1 queries, missing indexes, unbounded queries
- **Frontend Performance** - Analyzes render blocking, bundle sizes, Web Vitals issues
- **Network Efficiency** - Checks compression, caching, request optimization
- **Async Pattern Analysis** - Finds sequential async that could be parallel
- **Build/Bundle Analysis** - Detects large dependencies, tree shaking issues

## Requirements

- [Claude Code CLI](https://claude.ai/claude-code) installed and configured
- A project to analyze

## Install

### A. As a plugin

```
/plugin marketplace add tx2z/claude-code-performance-scan
/plugin install performance-scan@claude-code-performance-scan
```

The skill is invoked as `/performance-scan:performance-scan`. It is also in the `tx2z/claude-code-commands` marketplace as `performance-scan@claude-code-commands`.



### B. Manual copy

```
git clone https://github.com/tx2z/claude-code-performance-scan
mkdir -p /path/to/project/.claude/skills
cp -R claude-code-performance-scan/skills/performance-scan /path/to/project/.claude/skills/
```

The skill is then `/performance-scan`. Optionally add `performance-reports/` to the project's `.gitignore`.

Project layout after the manual copy:

```
your-project/
├── .claude/
│   └── skills/
│       └── performance-scan/
│           ├── SKILL.md
│           ├── agents/
│           │   ├── algorithm-complexity.md
│           │   ├── memory.md
│           │   ├── database.md
│           │   ├── frontend.md
│           │   ├── network.md
│           │   ├── async-operations.md
│           │   └── build-bundle.md
│           └── templates/
│               └── performance-report.md
├── src/
└── ...
```

## Usage

Installed as a plugin, the command is `/performance-scan:performance-scan`; with the manual copy it is `/performance-scan`. The examples below use the short form.

In Claude Code, run the skill (`/performance-scan:performance-scan` when installed as a plugin):

```
/performance-scan
```

### Scan Modes

| Command | Description |
|---------|-------------|
| `/performance-scan` | Full scan (all performance checks) |
| `/performance-scan quick` | Critical issues only (faster) |
| `/performance-scan frontend` | Frontend performance only |
| `/performance-scan backend` | Backend/API performance only |
| `/performance-scan database` | Database optimization only |
| `/performance-scan memory` | Memory analysis only |
| `/performance-scan bundle` | Build/bundle analysis only |
| `/performance-scan runtime` | Runtime performance (algorithm + async) |
| `/performance-scan network` | Network efficiency only |

## Performance Categories

### Core Analysis Agents

| ID | Name | Focus Areas |
|----|------|-------------|
| PERF01 | Algorithm Complexity | O(n^2) loops, missing memoization, inefficient data structures |
| PERF02 | Memory | Leaks, unbounded caches, closure retention, cleanup issues |
| PERF03 | Database | N+1 queries, missing indexes, query optimization |
| PERF04 | Frontend | Web Vitals, bundle size, render blocking, lazy loading |
| PERF05 | Network | Compression, caching, request batching, CDN usage |
| PERF06 | Async Operations | Promise.all, debounce/throttle, request batching |
| PERF07 | Build/Bundle | Dependencies, tree shaking, minification, source maps |

## How It Works

1. **Tech Stack Detection** - Automatically detects your frameworks, build tools, and database
2. **Agent Execution** - Spawns specialized agents for each performance domain
3. **Finding Collection** - Aggregates findings with impact scores
4. **Report Generation** - Creates a markdown report in `performance-reports/`
5. **Optimization Mode** - Optionally applies recommended optimizations

## Output

Reports are saved to `performance-reports/YYYY-MM-DD-HHmm-scan.md` with:

- Performance Score (0-100)
- Critical Bottlenecks (immediate action needed)
- Quick Wins (low effort, high impact)
- Major Optimizations (significant improvements)
- Estimated Impact (performance gain predictions)
- Benchmark Suggestions
- Monitoring Recommendations

## Supported Tech Stacks

The scanner auto-detects and adapts to:

**Frontend:**
- React, Vue, Angular, Svelte, Next.js, Nuxt.js
- Webpack, Vite, Rollup, esbuild, Parcel

**Backend:**
- Node.js, Express, NestJS, Fastify
- Python, Django, FastAPI, Flask
- PHP, Laravel, Symfony
- .NET Core, ASP.NET
- Go, Gin, Echo
- Java, Spring Boot

**Databases:**
- PostgreSQL, MySQL, MongoDB
- TypeORM, Prisma, Sequelize, Mongoose
- SQLAlchemy, Django ORM
- Entity Framework, GORM

## Customization

To customise, use the manual copy and edit `.claude/skills/performance-scan/...` in your project (a plugin install is overwritten on update).

1. **Tech stack detection** - Modify Step 1 in `skills/performance-scan/SKILL.md`
2. **Agent behavior** - Edit individual agents in `skills/performance-scan/agents/`
3. **Report format** - Modify `skills/performance-scan/templates/performance-report.md`
4. **Severity thresholds** - Adjust impact levels in agent files

## Impact Classification

| Level | Description | Action Timeline |
|-------|-------------|-----------------|
| Critical | Severe performance degradation | Immediate |
| High | Significant slowdown | This sprint |
| Medium | Noticeable impact | Within 30 days |
| Low | Minor optimization | When convenient |

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) file.

## Disclaimer

This tool performs static analysis and pattern matching. It may produce false positives and cannot guarantee detection of all performance issues. Always validate findings with actual profiling and benchmarking for production systems.

## References

- [Google Web Vitals](https://web.dev/vitals/)
- [Node.js Performance Best Practices](https://nodejs.org/en/docs/guides/dont-block-the-event-loop/)
- [React Performance Optimization](https://react.dev/learn/render-and-commit)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
