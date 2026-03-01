# Redux

## Overview

Redux is a predictable state container for JavaScript applications. It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test.

**Why Redux?**
- **Centralized State**: Single source of truth for application state
- **Predictable**: State changes are explicit and traceable
- **Debuggable**: Time-travel debugging and clear action logs
- **Testable**: Pure functions make testing straightforward

## When to Use Redux

Redux is valuable when:
- Multiple components need access to the same state
- State needs to be shared across different parts of the application
- You need a clear history of state changes for debugging
- Complex state logic needs to be organized

**You might not need Redux if:**
- Your app has simple, local component state
- State is only used in a small component tree (Context API may suffice)
- You're building a small prototype or MVP

## Module Contents

1. **Redux Core Concepts** - Understanding the fundamentals
2. **Redux Toolkit** - Modern Redux with less boilerplate
3. **React-Redux Integration** - Connecting Redux to React
4. **Redux Best Practices** - Patterns and conventions
5. **Project: Shopping Cart** - Hands-on Redux implementation
6. **Project: Trello with Redux** - Advanced state management

## Learning Path

1. Start with **Redux Core Concepts** to understand the philosophy
2. Move to **Redux Toolkit** to learn the modern approach (this is what you'll use in real projects)
3. Learn **React-Redux** integration to connect your store to components
4. Review **Best Practices** for production-ready code
5. Build the **Shopping Cart** project to practice fundamentals
6. Enhance the **Trello project** with Redux for complex state management

## Prerequisites

Before starting this module, you should be comfortable with:
- React fundamentals (components, props, state)
- React Hooks (useState, useEffect, useContext)
- useReducer hook (helpful but not required)
- JavaScript ES6+ features (destructuring, spread operator, arrow functions)

## Estimated Time

- Core concepts and theory: 4-6 hours
- Redux Toolkit: 3-4 hours
- React-Redux integration: 3-4 hours
- Shopping Cart project: 6-8 hours
- Trello Redux project: 12-16 hours
- **Total: 28-38 hours (approximately 1-1.5 weeks)**

## Additional Resources

- [Redux Official Documentation](https://redux.js.org/)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [React-Redux Documentation](https://react-redux.js.org/)
- [Redux DevTools Extension](https://github.com/reduxjs/redux-devtools)

---

**Note**: This module focuses on **Redux Toolkit**, which is the modern, recommended approach. Traditional Redux (manual action creators, reducers with switch statements) is covered briefly for understanding but not emphasized for new projects.
