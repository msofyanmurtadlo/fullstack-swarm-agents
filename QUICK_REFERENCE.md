# Fullstack Swarm Agents - Quick Reference

## Agent Invocation Commands

### Main Coordinator
```bash
@agent fullstack-coordinator "Your request here"
```

### Backend Specialist
```bash
@agent backend-specialist "Your backend task here"
```

### Frontend Specialist
```bash
@agent frontend-specialist "Your frontend task here"
```

### Testing Specialist
```bash
@agent testing-specialist "Your testing task here"
```

---

## Common Request Patterns

### Feature Requests
```bash
@agent fullstack-coordinator "Add [feature name]
- [requirement 1]
- [requirement 2]
- [requirement 3]"
```

### Bug Reports
```bash
@agent fullstack-coordinator "Bug: [description]
- Steps to reproduce
- Expected behavior
- Actual behavior"
```

### Performance Issues
```bash
@agent fullstack-coordinator "Performance: [description]
- Current metric
- Target metric
- Affected users/pages"
```

### Code Review
```bash
@agent fullstack-coordinator "Review [feature/PR]
- Check code quality
- Verify tests
- Validate performance"
```

---

## Agent Capabilities Quick Lookup

| Agent | Best For | Time | Tools |
|-------|----------|------|-------|
| Coordinator | Orchestration, planning, routing | 5-30 min | brainstorming, planning, dispatch |
| Backend | Models, APIs, migrations, auth | 5-15 min | Laravel, PHPUnit, Boost MCP |
| Frontend | Components, forms, styling, UI | 5-15 min | React, Inertia, Tailwind, shadcn |
| Testing | Tests, coverage, verification | 5-10 min | PHPUnit, React Testing Library |

---

## Request Type → Agent Routing

| Request Type | Primary Agent | Secondary Agents | Time |
|---|---|---|---|
| New CRUD feature | Coordinator | Backend + Frontend + Testing | 10-15 min |
| API endpoint | Backend | Testing | 5-10 min |
| UI component | Frontend | Testing | 5-10 min |
| Bug fix | Coordinator | Backend or Frontend | 5-15 min |
| Performance issue | Coordinator | Backend + Frontend | 10-20 min |
| Test coverage | Testing | Backend or Frontend | 5-10 min |
| Code review | Coordinator | All specialists | 10-20 min |
| Authorization issue | Backend | Testing | 5-10 min |
| UI/UX improvement | Frontend | Testing | 5-10 min |

---

## API Contract Template

When Backend creates an API, it follows this format:

```json
{
  "endpoint": "METHOD /api/resource",
  "authentication": "Bearer token",
  "parameters": [
    {
      "name": "param_name",
      "type": "string|integer|boolean",
      "required": true|false,
      "description": "What this does"
    }
  ],
  "response": {
    "status": 200,
    "format": {
      "data": [],
      "pagination": {}
    }
  }
}
```

---

## Form Contract Template

When Frontend creates a form, it follows this format:

```json
{
  "form": "FormName",
  "fields": [
    {
      "name": "field_name",
      "type": "text|number|email|select|checkbox",
      "required": true|false,
      "validation": "validation rules"
    }
  ]
}
```

---

## Quality Gate Checklist

Before marking work complete, verify:

- [ ] Tests passing (PHPUnit + React Testing Library)
- [ ] Coverage >= 80%
- [ ] Code formatted (Pint + Prettier)
- [ ] No linting errors
- [ ] Authorization verified
- [ ] Performance acceptable
- [ ] API/Form contracts match
- [ ] Commit message clear

---

## Troubleshooting Quick Fixes

### Tests Failing
```bash
# Backend tests
php artisan test

# Frontend tests
npm run test

# With coverage
php artisan test --coverage
npm run test:coverage
```

**Fix:** Check error message, dispatch Testing Specialist

---

### Code Quality Issues
```bash
# Format backend code
php artisan pint

# Format frontend code
npm run format

# Check for issues
php artisan pint --test
npm run lint
```

**Fix:** Run formatters, commit changes

---

### API Integration Issues
```bash
# Check API response
curl -H "Authorization: Bearer TOKEN" http://localhost:8000/api/resource

# Check frontend integration
npm run dev
# Open browser console for errors
```

**Fix:** Verify API contract matches implementation

---

### Performance Issues
```bash
# Backend profiling
php artisan tinker
# Use Laravel Debugbar

# Frontend profiling
# Open Chrome DevTools → Performance tab
# Record and analyze
```

**Fix:** Dispatch Backend or Frontend Specialist

---

### Authorization Issues
```bash
# Check policy
php artisan tinker
$user->can('action', $model)

# Check middleware
grep -r "middleware" app/Http/Controllers
```

**Fix:** Dispatch Backend Specialist to audit policies

---

### Database Issues
```bash
# Check migrations
php artisan migrate:status

# Rollback if needed
php artisan migrate:rollback

# Fresh start
php artisan migrate:fresh --seed
```

**Fix:** Dispatch Backend Specialist to fix migration

---

## Performance Baselines

| Task Type | Expected Time | Parallel Speedup |
|---|---|---|
| Simple CRUD | 5-10 min | 2-3x faster |
| Complex feature | 15-30 min | 2-3x faster |
| Bug fix | 5-15 min | 1.5-2x faster |
| Performance opt | 10-20 min | 2-3x faster |

---

## File Locations Reference

```
.claude/agents/fullstack-swarm/
├── README.md                          # Overview
├── USAGE.md                           # Detailed usage guide
├── QUICK_REFERENCE.md                 # This file
├── TESTING_FRAMEWORK.md               # Test scenarios
├── IMPLEMENTATION_CHECKLIST.md        # Progress tracking
├── config.json                        # Agent configuration
│
├── coordinator/
│   └── prompt.md                      # Coordinator instructions
│
├── backend-specialist/
│   ├── prompt.md                      # Backend instructions
│   ├── context1-laravel-conventions.md
│   ├── context2-api-design.md
│   ├── context3-authorization.md
│   ├── context4-testing.md
│   └── context5-performance.md
│
├── frontend-specialist/
│   ├── prompt.md                      # Frontend instructions
│   ├── context1-react-patterns.md
│   ├── context2-inertia-integration.md
│   ├── context3-tailwind-shadcn.md
│   ├── context4-testing.md
│   └── context5-performance.md
│
└── testing-specialist/
    ├── prompt.md                      # Testing instructions
    ├── context1-phpunit-patterns.md
    ├── context2-react-testing-library.md
    ├── context3-coverage-strategy.md
    └── context4-e2e-testing.md
```

---

## Common Errors & Solutions

### "Agent not found"
**Cause:** Agent name misspelled or not configured  
**Solution:** Check agent name in config.json, verify spelling

### "Tests failing after changes"
**Cause:** Code changes broke existing tests  
**Solution:** Run `php artisan test` or `npm run test`, fix failures

### "API response doesn't match contract"
**Cause:** Backend changed response format  
**Solution:** Update API contract, verify Frontend integration

### "Authorization denied"
**Cause:** User lacks required permission  
**Solution:** Check authorization policy, verify user role

### "Performance degradation"
**Cause:** N+1 queries or inefficient rendering  
**Solution:** Dispatch Backend or Frontend Specialist for optimization

### "Merge conflicts"
**Cause:** Multiple agents modified same file  
**Solution:** Resolve conflicts manually, re-run tests

### "Coverage below 80%"
**Cause:** New code not tested  
**Solution:** Dispatch Testing Specialist to add tests

### "Timeout during dispatch"
**Cause:** Task taking too long  
**Solution:** Break into smaller tasks, retry

---

## Best Practices Checklist

- [ ] Use Coordinator for complex features
- [ ] Be specific in requests (more detail = better results)
- [ ] Review specialist output before merging
- [ ] Run tests before committing
- [ ] Keep commits atomic and focused
- [ ] Write clear commit messages
- [ ] Follow CLAUDE.md guidelines
- [ ] Test locally before merging
- [ ] Document API contracts
- [ ] Monitor performance metrics

---

## Keyboard Shortcuts (Claude Code)

| Shortcut | Action |
|----------|--------|
| `Ctrl+Enter` | Submit message |
| `Ctrl+K` | Open command palette |
| `Ctrl+/` | Toggle sidebar |
| `Ctrl+Shift+P` | Run command |
| `@` | Mention agent |
| `/` | Invoke skill |

---

## Useful Commands

### Git
```bash
# View recent commits
git log --oneline -10

# Create feature branch
git checkout -b feature/name

# Push to remote
git push -u origin feature/name

# Create pull request
gh pr create --title "Title" --body "Description"
```

### Laravel
```bash
# Run tests
php artisan test

# Run with coverage
php artisan test --coverage

# Format code
php artisan pint

# Create migration
php artisan make:migration create_table_name

# Create model
php artisan make:model ModelName -m
```

### React/Frontend
```bash
# Run dev server
npm run dev

# Run tests
npm run test

# Format code
npm run format

# Build for production
npm run build
```

---

## Support & Resources

- **Documentation:** See USAGE.md for detailed guide
- **Testing:** See TESTING_FRAMEWORK.md for test scenarios
- **Progress:** See IMPLEMENTATION_CHECKLIST.md for status
- **Configuration:** See config.json for agent setup
- **Context Files:** See each agent's context*.md files

---

## Quick Decision Tree

```
Need to add a feature?
├─ Simple (1 component/endpoint)?
│  └─ Dispatch Backend or Frontend directly
├─ Complex (multiple components/endpoints)?
│  └─ Use Coordinator (brainstorm + plan + dispatch)
└─ Unsure?
   └─ Use Coordinator

Found a bug?
├─ Authorization issue?
│  └─ Dispatch Backend Specialist
├─ UI issue?
│  └─ Dispatch Frontend Specialist
├─ Test failure?
│  └─ Dispatch Testing Specialist
└─ Unsure?
   └─ Use Coordinator to analyze

Performance problem?
├─ Slow API?
│  └─ Dispatch Backend Specialist
├─ Slow UI?
│  └─ Dispatch Frontend Specialist
├─ Both?
│  └─ Use Coordinator (dispatch both in parallel)
└─ Unsure?
   └─ Use Coordinator to diagnose

Need tests?
├─ Backend tests?
│  └─ Dispatch Testing Specialist
├─ Frontend tests?
│  └─ Dispatch Testing Specialist
├─ Both?
│  └─ Use Coordinator (dispatch Testing Specialist)
└─ Coverage report?
   └─ Dispatch Testing Specialist
```

---

## Tips for Best Results

1. **Be specific** - More detail = better results
2. **Use Coordinator for complex work** - Brainstorm + plan before code
3. **Trust the specialists** - Each is expert in their domain
4. **Review output** - Quality gate catches issues early
5. **Commit frequently** - Each task produces a commit
6. **Test first** - TDD approach for quality
7. **Follow standards** - CLAUDE.md is the source of truth
8. **Monitor performance** - Track metrics over time
9. **Document decisions** - Keep ADRs updated
10. **Iterate and improve** - Learn from each task

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-05-15 | Initial release |

---

## Contact & Feedback

For questions or feedback about the swarm agents:
- Check USAGE.md for detailed documentation
- Review TESTING_FRAMEWORK.md for test scenarios
- See IMPLEMENTATION_CHECKLIST.md for progress
- Consult agent prompts for specific capabilities
