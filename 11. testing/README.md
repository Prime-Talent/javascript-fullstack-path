# Testing

## Overview

Testing is essential for building reliable, maintainable software. This module covers automated testing from unit tests to end-to-end testing, preparing you for professional development practices.

**Why Testing?**
- ✅ **Catch bugs early** - Before they reach production
- ✅ **Confidence in refactoring** - Change code without fear
- ✅ **Documentation** - Tests describe how code should work
- ✅ **Better design** - Testable code is well-designed code
- ✅ **Job requirement** - Industry standard practice

---

## Module Contents

1. **Testing Fundamentals** - Core concepts, testing pyramid, TDD
2. **Jest/Vitest** - Unit testing JavaScript functions
3. **React Testing Library** - Testing React components
4. **API Testing** - Testing Express routes with Supertest
5. **E2E Testing with Playwright** - Testing complete user flows
6. **Best Practices** - Patterns, anti-patterns, strategies

---

## Learning Objectives

By the end of this module, you will:
- ✅ Understand **testing pyramid** and when to use each test type
- ✅ Write **unit tests** for JavaScript functions
- ✅ Test **React components** with React Testing Library
- ✅ Test **API endpoints** with Supertest
- ✅ Write **end-to-end tests** with Playwright
- ✅ Practice **TDD** (Test-Driven Development)
- ✅ Achieve good **test coverage**
- ✅ Write **maintainable, valuable tests**

---

## Testing Pyramid

```
        /\
       /  \
      / E2E \          Few, slow, expensive
     /______\          Test complete user flows
    /        \
   / Integration \     Moderate, medium speed
  /______________\    Test module interactions
 /                \
/   Unit Tests     \  Many, fast, cheap
/____________________\ Test individual functions
```

### Test Types

**Unit Tests** (70%)
- Test individual functions in isolation
- Fast, focused, many of them
- Example: Test a `calculateTotal()` function

**Integration Tests** (20%)
- Test how modules work together
- Test API endpoints, database interactions
- Example: Test POST /api/users endpoint

**End-to-End Tests** (10%)
- Test complete user flows
- Slow but high confidence
- Example: Complete signup → login → purchase flow

---

## Test-Driven Development (TDD)

### The TDD Cycle

```
1. Write a failing test (Red)
         ↓
2. Write minimal code to pass (Green)
         ↓
3. Refactor the code (Refactor)
         ↓
    (Repeat)
```

**Benefits:**
- Better designed code
- Higher test coverage
- Tests as documentation
- Confidence in changes

---

## Tools Overview

### Jest / Vitest
- **Purpose**: Unit testing JavaScript
- **Use for**: Functions, utilities, logic
- **Speed**: Very fast
- **Difficulty**: Easy to learn

### React Testing Library
- **Purpose**: Testing React components
- **Philosophy**: Test behavior, not implementation
- **Use for**: Component rendering, user interactions
- **Speed**: Fast

### Supertest
- **Purpose**: API testing
- **Use for**: Express routes, HTTP endpoints
- **Speed**: Medium (requires server)

### Playwright
- **Purpose**: End-to-end testing
- **Use for**: Complete user flows, cross-browser
- **Speed**: Slow but comprehensive

---

## Module Structure

### Week 1: Fundamentals & Unit Testing (Days 1-2)
1. Testing fundamentals and philosophy
2. Jest/Vitest setup and basics
3. Writing unit tests
4. Mocking and test doubles

### Week 2: Component & API Testing (Days 3-4)
5. React Testing Library
6. Testing user interactions
7. API testing with Supertest
8. Integration testing patterns

### Week 3: E2E & Best Practices (Day 5)
9. Playwright E2E testing
10. Testing best practices
11. Add tests to previous projects

---

## Prerequisites

- JavaScript ES6+ knowledge
- React fundamentals
- Express.js basics
- Understanding of async/await

---

## Projects to Test

Throughout this module, you'll add tests to:
1. **Utility functions** - Pure JavaScript
2. **Todo App** - React components
3. **Blog API** - Express endpoints
4. **Movie Search App** - End-to-end flows

---

## Code Coverage

**What is code coverage?**
- Metric showing how much code is tested
- Measured in % of lines, branches, functions

**Good coverage targets:**
- **Aim for 80%+** overall coverage
- **Critical paths**: 100% coverage
- **Happy + error paths**: Both tested

**Tools:**
- Jest/Vitest built-in coverage
- View HTML coverage reports
- Track coverage in CI/CD

---

## Testing Philosophy

### ✅ DO Test:
- **Public API** - How users interact with your code
- **User behavior** - What users see and do
- **Edge cases** - Boundary conditions, errors
- **Critical paths** - Core functionality
- **Bug fixes** - Write test, fix bug, test passes

### ❌ DON'T Test:
- **Implementation details** - Internal state, private methods
- **Third-party libraries** - Assume they're tested
- **Trivial code** - Simple getters/setters
- **UI appearance** - Use visual regression tools instead

---

## Key Concepts

### Arrange-Act-Assert (AAA)
```js
test('adds two numbers', () => {
  // Arrange - Setup
  const a = 2;
  const b = 3;

  // Act - Execute
  const result = add(a, b);

  // Assert - Verify
  expect(result).toBe(5);
});
```

### Test Isolation
- Each test runs independently
- No shared state between tests
- Tests can run in any order

### Test Doubles
- **Mocks**: Track function calls
- **Stubs**: Return predefined values
- **Spies**: Observe function behavior

---

## Estimated Time

- Testing fundamentals: 2-3 hours
- Jest/Vitest: 4-5 hours
- React Testing Library: 6-8 hours
- API testing: 4-5 hours
- E2E with Playwright: 6-8 hours
- Adding tests to projects: 10-12 hours
- **Total: 32-41 hours (approximately 1 week)**

---

## Common Testing Mistakes

❌ **Testing implementation instead of behavior**
```js
// Bad - Testing internal state
expect(component.state.count).toBe(1);

// Good - Testing user-visible behavior
expect(screen.getByText('Count: 1')).toBeInTheDocument();
```

❌ **Brittle tests that break easily**
```js
// Bad - Coupled to DOM structure
wrapper.find('.container > div:nth-child(2)').text();

// Good - Test by user-visible text/role
screen.getByRole('button', { name: 'Submit' });
```

❌ **Over-mocking**
```js
// Bad - Mocking everything
jest.mock('./utils');
jest.mock('./api');
jest.mock('./helpers');

// Good - Only mock external dependencies
jest.mock('./api'); // External API call
```

---

## Success Metrics

By the end of this module, you should:
- ✅ Write tests **before fixing bugs**
- ✅ Achieve **80%+ code coverage** on new code
- ✅ Write tests that **catch real bugs**
- ✅ Feel **confident refactoring** with tests
- ✅ Include tests in **all future projects**

---

## Additional Resources

- [Jest Documentation](https://jestjs.io/)
- [Vitest Documentation](https://vitest.dev/)
- [React Testing Library Docs](https://testing-library.com/react)
- [Playwright Documentation](https://playwright.dev/)
- [Testing JavaScript (Kent C. Dodds)](https://testingjavascript.com/)

---

## Next Steps

Ready to write your first test? Let's start with:
1. **Testing Fundamentals** - Core concepts
2. **Jest/Vitest** - Unit testing setup
3. **Your first test** - TDD practice

Continue to the first lesson! →
