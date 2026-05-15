# Fullstack Swarm Agents - Testing Framework

## Overview

This document defines test scenarios for validating the Coordinator and specialist agent dispatch mechanisms. Tests cover orchestration, communication, quality gates, and error handling.

---

## Test Categories

### 1. Coordinator Orchestration Tests

#### Test 1.1: Simple CRUD Feature Request
**Scenario:** User requests "Add product CRUD"

**Expected Flow:**
1. Coordinator receives request
2. Coordinator brainstorms design (if needed)
3. Coordinator creates implementation plan
4. Coordinator dispatches Backend + Frontend + Testing (parallel)
5. All specialists complete tasks
6. Coordinator verifies integration
7. Coordinator reports success

**Verification:**
- [ ] Coordinator creates plan document
- [ ] All 3 specialists receive dispatch
- [ ] Specialists execute in parallel (timing < sequential)
- [ ] Integration verification passes
- [ ] Final report includes all deliverables

**Success Criteria:** Feature ready to merge, all tests passing

---

#### Test 1.2: Complex Feature with Brainstorming
**Scenario:** User requests "Add real-time notifications with WebSocket support"

**Expected Flow:**
1. Coordinator detects complexity
2. Coordinator invokes brainstorming skill
3. Coordinator generates design document
4. Coordinator creates detailed plan
5. Coordinator dispatches specialists
6. Specialists implement based on design
7. Coordinator verifies against design

**Verification:**
- [ ] Brainstorming output includes architecture
- [ ] Plan references design decisions
- [ ] Specialists follow design constraints
- [ ] Implementation matches design

**Success Criteria:** Feature implements design, all tests passing

---

#### Test 1.3: Bug Fix Request
**Scenario:** User reports "Users can delete other users' data"

**Expected Flow:**
1. Coordinator analyzes issue
2. Coordinator identifies authorization problem
3. Coordinator dispatches Backend Specialist
4. Backend Specialist fixes authorization
5. Testing Specialist creates regression test
6. Coordinator verifies fix
7. Coordinator reports bug fixed

**Verification:**
- [ ] Issue analyzed correctly
- [ ] Correct specialist dispatched
- [ ] Authorization policy fixed
- [ ] Regression test created
- [ ] Bug no longer reproducible

**Success Criteria:** Bug fixed, regression test passing

---

#### Test 1.4: Performance Optimization Request
**Scenario:** User reports "Dashboard loads in 15 seconds with 1000 users"

**Expected Flow:**
1. Coordinator analyzes performance issue
2. Coordinator dispatches Backend + Frontend (parallel)
3. Backend identifies N+1 queries, implements caching
4. Frontend optimizes rendering, adds pagination
5. Coordinator benchmarks before/after
6. Coordinator reports performance improvement

**Verification:**
- [ ] Bottleneck identified
- [ ] Optimization implemented
- [ ] Performance metrics captured
- [ ] Load time improved significantly

**Success Criteria:** Dashboard loads in < 3 seconds, metrics documented

---

### 2. Specialist Dispatch Tests

#### Test 2.1: Backend Specialist Dispatch
**Scenario:** Coordinator dispatches Backend Specialist for "Create Product model with inventory tracking"

**Expected Deliverables:**
- [ ] Product model with relationships
- [ ] Migration for products table
- [ ] ProductController with CRUD actions
- [ ] API endpoints (GET, POST, PUT, DELETE)
- [ ] Authorization policies
- [ ] API contract documentation
- [ ] PHPUnit tests (80%+ coverage)

**Verification:**
- [ ] Model follows Laravel conventions
- [ ] Migration is reversible
- [ ] Controller uses form requests
- [ ] API endpoints match contract
- [ ] Authorization enforced
- [ ] Tests passing, coverage >= 80%

**Success Criteria:** All deliverables complete, tests passing

---

#### Test 2.2: Frontend Specialist Dispatch
**Scenario:** Coordinator dispatches Frontend Specialist for "Create Product management UI"

**Expected Deliverables:**
- [ ] ProductList component with table
- [ ] ProductForm component (create/edit)
- [ ] ProductDetail component
- [ ] Tailwind styling
- [ ] shadcn/ui components used
- [ ] Inertia integration
- [ ] React Testing Library tests (80%+ coverage)

**Verification:**
- [ ] Components render correctly
- [ ] Form validation works
- [ ] API integration correct
- [ ] Styling responsive
- [ ] Tests passing, coverage >= 80%

**Success Criteria:** All components complete, tests passing

---

#### Test 2.3: Testing Specialist Dispatch
**Scenario:** Coordinator dispatches Testing Specialist for "Verify Product feature coverage"

**Expected Deliverables:**
- [ ] PHPUnit tests for Product model
- [ ] PHPUnit tests for ProductController
- [ ] PHPUnit tests for authorization
- [ ] React tests for ProductList
- [ ] React tests for ProductForm
- [ ] Coverage report (80%+)

**Verification:**
- [ ] All critical paths tested
- [ ] Edge cases covered
- [ ] Authorization tested
- [ ] UI interactions tested
- [ ] Coverage >= 80%

**Success Criteria:** Coverage report shows 80%+, all tests passing

---

### 3. Agent Communication Tests

#### Test 3.1: API Contract Communication
**Scenario:** Backend creates API, Frontend consumes it

**Expected Flow:**
1. Backend Specialist outputs API contract
2. Frontend Specialist receives contract
3. Frontend implements integration
4. Frontend tests against contract
5. Integration verified

**Verification:**
- [ ] API contract is valid JSON
- [ ] All required fields documented
- [ ] Response format matches contract
- [ ] Frontend integration works
- [ ] Tests pass

**Success Criteria:** Frontend successfully consumes API

---

#### Test 3.2: Form Contract Communication
**Scenario:** Frontend creates form, Backend validates it

**Expected Flow:**
1. Frontend Specialist outputs form contract
2. Backend Specialist receives contract
3. Backend implements validation
4. Backend tests validation
5. Integration verified

**Verification:**
- [ ] Form contract is valid JSON
- [ ] All fields documented
- [ ] Validation rules match contract
- [ ] Backend rejects invalid data
- [ ] Tests pass

**Success Criteria:** Backend validation matches form contract

---

#### Test 3.3: Error Handling Communication
**Scenario:** Backend returns error, Frontend handles it

**Expected Flow:**
1. Backend returns error response
2. Frontend receives error
3. Frontend displays user-friendly message
4. User can retry or navigate away

**Verification:**
- [ ] Error response format consistent
- [ ] Frontend displays error message
- [ ] User can recover from error
- [ ] No console errors

**Success Criteria:** Error handled gracefully

---

### 4. Quality Gate Tests

#### Test 4.1: Code Quality Gate
**Scenario:** Coordinator runs quality gate before marking feature complete

**Checks:**
- [ ] Code follows CLAUDE.md guidelines
- [ ] Code formatted with Pint (backend) + Prettier (frontend)
- [ ] No linting errors
- [ ] No security issues

**Verification:**
- [ ] Pint passes: `php artisan pint --test`
- [ ] Prettier passes: `npm run format:check`
- [ ] No security warnings

**Success Criteria:** All code quality checks pass

---

#### Test 4.2: Test Coverage Gate
**Scenario:** Coordinator verifies test coverage >= 80%

**Checks:**
- [ ] Backend coverage >= 80%
- [ ] Frontend coverage >= 80%
- [ ] Critical paths covered
- [ ] Edge cases covered

**Verification:**
- [ ] Coverage report shows >= 80%
- [ ] No uncovered critical code
- [ ] All tests passing

**Success Criteria:** Coverage >= 80%, all tests passing

---

#### Test 4.3: Integration Gate
**Scenario:** Coordinator verifies Backend and Frontend integration

**Checks:**
- [ ] API contract matches implementation
- [ ] Form contract matches implementation
- [ ] End-to-end flow works
- [ ] No data mismatches

**Verification:**
- [ ] E2E test passes
- [ ] Data flows correctly
- [ ] No console errors
- [ ] Performance acceptable

**Success Criteria:** Integration verified, E2E test passing

---

#### Test 4.4: Security Gate
**Scenario:** Coordinator verifies authorization and validation

**Checks:**
- [ ] Authorization policies enforced
- [ ] Input validation present
- [ ] SQL injection prevented
- [ ] XSS prevention in place

**Verification:**
- [ ] Unauthorized access blocked
- [ ] Invalid input rejected
- [ ] Security tests passing
- [ ] No vulnerabilities found

**Success Criteria:** Security checks pass

---

### 5. Error Handling Tests

#### Test 5.1: Specialist Failure Handling
**Scenario:** Backend Specialist fails to complete task

**Expected Flow:**
1. Backend Specialist encounters error
2. Backend Specialist reports error to Coordinator
3. Coordinator analyzes error
4. Coordinator dispatches Backend Specialist again
5. Backend Specialist fixes issue
6. Task completes

**Verification:**
- [ ] Error reported clearly
- [ ] Coordinator receives error
- [ ] Retry mechanism works
- [ ] Task eventually completes

**Success Criteria:** Error handled, task completed

---

#### Test 5.2: Dispatch Timeout Handling
**Scenario:** Specialist takes too long to complete

**Expected Flow:**
1. Specialist starts task
2. Task exceeds timeout threshold
3. Coordinator detects timeout
4. Coordinator reports timeout
5. User can retry or cancel

**Verification:**
- [ ] Timeout detected
- [ ] Coordinator notified
- [ ] User informed
- [ ] Can retry

**Success Criteria:** Timeout handled gracefully

---

#### Test 5.3: Integration Failure Handling
**Scenario:** Backend and Frontend don't integrate

**Expected Flow:**
1. Integration test fails
2. Coordinator detects failure
3. Coordinator analyzes mismatch
4. Coordinator dispatches specialists to fix
5. Integration verified again

**Verification:**
- [ ] Failure detected
- [ ] Root cause identified
- [ ] Specialists fix issue
- [ ] Integration passes

**Success Criteria:** Integration fixed, tests passing

---

### 6. Performance Tests

#### Test 6.1: Parallel Execution Performance
**Scenario:** Coordinator dispatches 3 specialists in parallel

**Expected Behavior:**
- Total time < sequential time
- All specialists complete
- No resource conflicts

**Verification:**
- [ ] Parallel execution faster than sequential
- [ ] All tasks complete
- [ ] No race conditions
- [ ] Resource usage acceptable

**Success Criteria:** Parallel execution 2-3x faster than sequential

---

#### Test 6.2: Large Feature Performance
**Scenario:** Coordinator handles complex feature with many components

**Expected Behavior:**
- Coordinator completes in reasonable time
- All specialists complete
- No memory issues
- No timeout issues

**Verification:**
- [ ] Coordinator completes in < 30 minutes
- [ ] All specialists complete
- [ ] Memory usage acceptable
- [ ] No timeouts

**Success Criteria:** Large feature completed in reasonable time

---

## Test Execution

### Running Tests

```bash
# Run all coordinator tests
@agent fullstack-coordinator "Run test suite for coordinator"

# Run specific test category
@agent fullstack-coordinator "Run Test 1.1: Simple CRUD Feature Request"

# Run specialist tests
@agent backend-specialist "Run backend tests"
@agent frontend-specialist "Run frontend tests"
@agent testing-specialist "Run testing framework tests"
```

### Test Results Format

Each test should produce:

```json
{
  "test_id": "1.1",
  "test_name": "Simple CRUD Feature Request",
  "status": "PASSED|FAILED|SKIPPED",
  "duration_seconds": 300,
  "checks": [
    {
      "name": "Coordinator creates plan",
      "status": "PASSED"
    }
  ],
  "notes": "Feature ready to merge",
  "timestamp": "2026-05-15T15:30:00Z"
}
```

---

## Test Coverage Matrix

| Test Category | Count | Priority | Status |
|---|---|---|---|
| Coordinator Orchestration | 4 | High | Pending |
| Specialist Dispatch | 3 | High | Pending |
| Agent Communication | 3 | High | Pending |
| Quality Gates | 4 | High | Pending |
| Error Handling | 3 | Medium | Pending |
| Performance | 2 | Medium | Pending |
| **Total** | **19** | | |

---

## Success Criteria

All tests must pass before marking swarm agents as production-ready:

- [ ] All 19 tests passing
- [ ] No critical failures
- [ ] Performance acceptable
- [ ] Error handling robust
- [ ] Integration verified
- [ ] Quality gates enforced

---

## Continuous Testing

After initial validation, run tests:

- **Weekly:** Full test suite
- **Per feature:** Relevant test categories
- **Per bug fix:** Regression tests
- **Per optimization:** Performance tests

---

## Notes

- Tests are designed to be run by the Coordinator agent
- Each test produces a report for verification
- Tests validate both individual agents and swarm behavior
- Performance tests establish baseline metrics
- Error handling tests ensure robustness
