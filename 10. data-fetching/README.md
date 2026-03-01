# Data Fetching & Caching

## Overview

Modern web applications rely heavily on data fetching from APIs. This module covers best practices for fetching, caching, and managing server state in React applications.

**Why This Module?**
- Learn efficient data fetching patterns
- Understand caching strategies
- Handle loading and error states professionally
- Implement optimistic updates
- Master modern data fetching libraries

---

## Module Contents

1. **Fetch API Deep-Dive** - Native browser API for HTTP requests
2. **Axios** - Popular HTTP client with interceptors and better DX
3. **TanStack Query (React Query)** - Powerful data fetching and caching library
4. **Caching Strategies** - Optimize performance with smart caching
5. **Error Handling** - Robust error handling patterns
6. **Advanced Patterns** - Pagination, infinite scroll, optimistic updates
7. **Project: Dashboard** - Real-world data fetching application

---

## Learning Objectives

By the end of this module, you will:
- ✅ Master the Fetch API and Axios
- ✅ Implement TanStack Query for server state management
- ✅ Design effective caching strategies
- ✅ Handle loading, error, and empty states
- ✅ Implement pagination and infinite scroll
- ✅ Use optimistic updates for better UX
- ✅ Cancel requests to prevent race conditions
- ✅ Implement retry logic and error recovery

---

## Prerequisites

- React fundamentals (components, hooks)
- JavaScript promises and async/await
- Understanding of REST APIs
- Basic HTTP concepts (methods, status codes)

---

## Key Concepts

### Server State vs Client State

**Client State:**
- UI state (modals, forms, toggles)
- Managed in React (useState, useReducer, Redux)
- Synchronous updates
- Lives in the app

**Server State:**
- Data from APIs
- Shared across users
- Asynchronous
- Can become outdated
- Needs caching and synchronization

**This module focuses on Server State management.**

---

## Common Data Fetching Problems

### Problem 1: Loading States
```jsx
// ❌ Poor UX
function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch('/api/users')
      .then(res => res.json())
      .then(setUsers);
  }, []);

  return <div>{/* Users might be empty while loading */}</div>;
}

// ✅ Better UX
function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('/api/users')
      .then(res => res.json())
      .then(data => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <Spinner />;
  return <UserList users={users} />;
}
```

### Problem 2: No Caching
```jsx
// ❌ Fetches every time component mounts
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]);

  // Re-fetch on every mount, even if data hasn't changed
}
```

### Problem 3: Race Conditions
```jsx
// ❌ Can show wrong data if requests resolve out of order
function SearchResults({ query }) {
  const [results, setResults] = useState([]);

  useEffect(() => {
    fetch(`/api/search?q=${query}`)
      .then(res => res.json())
      .then(setResults);  // Wrong if query changed!
  }, [query]);
}
```

**Solutions:**
- **TanStack Query** handles all these automatically
- Proper cancellation with AbortController
- Loading and error state management
- Automatic caching and revalidation

---

## Module Roadmap

### Week 1: Fundamentals (Days 1-2)
1. Master Fetch API
2. Learn Axios basics
3. Understand common patterns

### Week 2: Advanced Library (Days 3-4)
4. TanStack Query fundamentals
5. Caching strategies
6. Mutations and optimistic updates

### Week 3: Production Patterns (Day 5)
7. Error handling
8. Pagination and infinite scroll
9. Build Dashboard project

---

## Tools & Libraries

### Fetch API
- ✅ Native browser API
- ✅ No dependencies
- ❌ Manual error handling
- ❌ No request cancellation built-in
- ❌ No retry logic

### Axios
- ✅ Better error handling
- ✅ Request/response interceptors
- ✅ Automatic JSON parsing
- ✅ Request cancellation
- ❌ Still manual loading states

### TanStack Query (React Query)
- ✅ Automatic caching
- ✅ Background refetching
- ✅ Optimistic updates
- ✅ Infinite scroll support
- ✅ DevTools for debugging
- ✅ Loading/error states handled
- Best for: Complex apps with lots of server data

---

## When to Use Each

| Use Case | Recommendation |
|----------|----------------|
| Simple one-time fetch | Fetch API |
| Multiple API calls, interceptors | Axios |
| Complex app with caching needs | TanStack Query |
| Real-time data updates | TanStack Query + WebSockets |
| Optimistic updates | TanStack Query |

---

## Project Preview

By the end of this module, you'll build a **Dashboard Application** featuring:
- Multiple API endpoints
- Real-time data updates
- Caching with automatic revalidation
- Pagination
- Optimistic updates
- Error handling with retry
- Loading states and skeletons
- Search with debouncing

---

## Estimated Time

- Fetch API & Axios: 3-4 hours
- TanStack Query: 6-8 hours
- Advanced patterns: 4-5 hours
- Dashboard project: 8-10 hours
- **Total: 21-27 hours (approximately 1 week)**

---

## Additional Resources

- [Fetch API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [Axios Documentation](https://axios-http.com/)
- [TanStack Query Documentation](https://tanstack.com/query/latest)
- [REST API Best Practices](https://restfulapi.net/)

---

## Next Steps

Ready to master data fetching? Let's start with:
1. **Fetch API** - The foundation
2. **Axios** - Enhanced HTTP client
3. **TanStack Query** - The game changer

Continue to the first lesson! →
