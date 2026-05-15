# Fullstack Swarm Agents - Usage Guide

## Quick Start

### Invoking the Main Coordinator

In Claude Code, invoke the Main Coordinator agent:

```bash
@agent fullstack-coordinator "Add user role management CRUD"
```

The Coordinator will:
1. Understand your request
2. Brainstorm design (if complex)
3. Create implementation plan
4. Dispatch specialized agents (parallel)
5. Verify integration
6. Report when ready to merge

### Request Examples

#### "Add product inventory management with low-stock alerts"
```
@agent fullstack-coordinator "Add product inventory management 
- CRUD for products
- Track inventory levels
- Alert when stock falls below minimum
- Show inventory dashboard"
```

**What happens:**
1. Coordinator brainstorms: Model design, API spec, UI mockup
2. Coordinator creates: Implementation plan
3. Coordinator dispatches:
   - Backend Specialist: Model, migrations, controller, API
   - Frontend Specialist: Forms, tables, dashboard UI
   - Testing Specialist: Tests for all features
4. Coordinator verifies: Integration, tests, coverage
5. Coordinator reports: Feature ready, all tests passing

---

#### "Users can delete data they shouldn't access"
```
@agent fullstack-coordinator "Bug: Users can delete other users' data"
```

**What happens:**
1. Coordinator analyzes: Authorization issue
2. Coordinator dispatches: Backend Specialist
3. Backend Specialist: Checks policy, fixes authorization
4. Testing Specialist: Creates regression test
5. Coordinator verifies: Bug fixed, test passing
6. Coordinator reports: Bug fixed

---

#### "Dashboard takes 10+ seconds to load"
```
@agent fullstack-coordinator "Performance: Dashboard loads slowly with 1000+ users"
```

**What happens:**
1. Coordinator activates: Debugging tools
2. Coordinator dispatches: Backend + Frontend (parallel)
3. Backend: N+1 detection, query optimization, caching
4. Frontend: Render optimization, lazy loading, pagination
5. Coordinator verifies: Performance improvement
6. Coordinator reports: Performance metrics

---

## Agent Communication

### Backend → Frontend API Contract

When Backend Specialist creates an API endpoint, it outputs:

```json
{
  "endpoint": "GET /api/products",
  "authentication": "Bearer token (Sanctum)",
  "parameters": [
    {
      "name": "page",
      "type": "integer",
      "required": false,
      "description": "Page number for pagination"
    },
    {
      "name": "search",
      "type": "string",
      "required": false,
      "description": "Search by product name or SKU"
    }
  ],
  "response": {
    "status": 200,
    "format": {
      "data": [
        {
          "id": "integer",
          "name": "string",
          "sku": "string",
          "quantity": "integer",
          "price": "float"
        }
      ],
      "pagination": {
        "current_page": "integer",
        "total": "integer",
        "per_page": "integer"
      }
    }
  }
}
```

Frontend Specialist consumes this contract and implements the integration.

### Frontend → Backend Form Contract

When Frontend Specialist creates a form, it outputs:

```json
{
  "form": "ProductForm",
  "fields": [
    {
      "name": "name",
      "type": "text",
      "required": true,
      "validation": "string, max 255"
    },
    {
      "name": "sku",
      "type": "text",
      "required": true,
      "validation": "string, unique in products table"
    },
    {
      "name": "price",
      "type": "number",
      "required": true,
      "validation": "numeric, min 0, max 999999.99"
    }
  ]
}
```

Backend Specialist uses this to implement validation and form requests.

---

## Quality Gate Checklist

The Coordinator runs this checklist before marking work as done:

- [ ] Code follows project CLAUDE.md guidelines
- [ ] All tests passing (PHPUnit + React Testing Library)
- [ ] Code coverage >= 80%
- [ ] Backend and Frontend APIs match
- [ ] Security checks passed (authorization, validation)
- [ ] Performance acceptable (queries optimized, components memoized)
- [ ] Code formatted with Pint (backend) + Prettier (frontend)
- [ ] Commit messages clear and descriptive
- [ ] Ready to merge

---

## Troubleshooting

### "Tests are failing"
1. Check error message
2. Dispatch Testing Specialist to fix
3. Verify fix with test re-run
4. Commit fix

### "Frontend doesn't match API response"
1. Check API contract format
2. Verify Frontend Specialist used context7 for Inertia patterns
3. Align response format with what Frontend expects
4. Test integration

### "Code coverage is low"
1. Run coverage report: `php artisan test --coverage`
2. Identify uncovered code
3. Dispatch Testing Specialist to add tests
4. Verify coverage improves
5. Commit tests

### "Authorization issues"
1. Review authorization policy
2. Dispatch Backend Specialist to audit
3. Add/fix policy logic
4. Create regression tests
5. Verify with Testing Specialist
6. Commit fix

---

## Agent Capabilities Summary

| Agent | Specialization | Ruflo Type | Use For |
|-------|---|---|---|
| Main Coordinator | Orchestration | Claude Code | Routing, planning, quality gate |
| Backend | Laravel + API | Managed | Models, migrations, controllers, API |
| Frontend | React + Inertia | WASM | Components, forms, styling, UI |
| Testing | Tests + Coverage | WASM | PHPUnit, React tests, coverage |

---

## Performance Expectations

- **Simple CRUD feature**: 5-10 minutes (parallel execution)
- **Complex feature**: 15-30 minutes (design + plan + parallel execution)
- **Bug fix**: 5-15 minutes (analyze + fix + test)
- **Performance optimization**: 10-20 minutes (analyze + optimize + benchmark)

---

## Tips & Best Practices

1. **Be specific in requests** - More detail = better results
2. **Use Coordinator for complex features** - Brainstorm + plan before code
3. **Trust the specialists** - Each agent is expert in their domain
4. **Review results** - Quality gate catches issues early
5. **Commit frequently** - Each task produces a commit
6. **Tests first** - TDD approach for quality
7. **Follow standards** - CLAUDE.md is the source of truth

---

## Next Steps

1. Save these prompts in `.claude/agents/fullstack-swarm/`
2. Configure your Claude Code settings to recognize the agents
3. Start using the Coordinator for your first feature
4. Iterate and improve based on results
5. Add more specialized agents as needed (DevOps, Documentation, Security)
