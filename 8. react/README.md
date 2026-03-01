# React

## Overview

React is a JavaScript library for building user interfaces. It allows you to create reusable components, manage application state, and build dynamic, interactive web applications.

**Why React?**
- **Component-Based**: Build encapsulated components that manage their own state
- **Declarative**: Design simple views for each state, React efficiently updates the right components
- **Learn Once, Write Anywhere**: Use React for web, mobile (React Native), and even VR
- **Strong Ecosystem**: Huge community, extensive libraries, excellent tooling

## Module Contents

1. **React Fundamentals** - Core concepts and component basics
2. **JSX** - JavaScript XML syntax
3. **Components and Props** - Building blocks of React apps
4. **State and Events** - Interactive components
5. **Hooks - Basics** - useState and useEffect
6. **Hooks - Advanced** - useReducer, useContext, useRef, useMemo, useCallback, custom hooks
7. **React Router** - Client-side routing with React Router v6
8. **React Patterns** - Advanced patterns and best practices
9. **React Performance** - Optimization techniques
10. **Tooling** - Vite, ESLint, DevTools
11. **Project: REST Countries** - API integration and state management
12. **Project: Trello** - Complex state with useState → useReducer evolution
13. **Project: Movie Search** - Comprehensive application with routing

## Learning Path

### Phase 1: Fundamentals (Days 1-3)
1. React Fundamentals - understand components and declarative UI
2. JSX - learn the syntax
3. Components and Props - build static components
4. **Mini Project**: Build a simple Card component, Profile page

### Phase 2: Interactivity (Days 4-6)
5. State and Events - make components interactive
6. Hooks Basics (useState, useEffect) - manage state and side effects
7. **Project: Counter, Todo List** - practice state management

### Phase 3: Advanced Hooks (Days 7-9)
8. Hooks Advanced - useReducer, useContext, useRef, etc.
9. **Project: REST Countries** - fetch data, manage complex state

### Phase 4: Routing and Patterns (Days 10-12)
10. React Router v6 - multi-page applications
11. React Patterns - composition, render props, HOCs
12. **Project: Movie Search App** - routing, search, details pages

### Phase 5: Performance and Production (Days 13-15)
13. React Performance - optimization techniques
14. Tooling - setup and configuration
15. **Project: Trello Clone** - comprehensive state management

## Prerequisites

Before starting this module, you should be comfortable with:
- JavaScript ES6+ (arrow functions, destructuring, spread operator, modules)
- Asynchronous JavaScript (promises, async/await, fetch API)
- DOM manipulation basics
- HTML and CSS fundamentals

## Estimated Time

- Fundamentals and theory: 15-20 hours
- Hands-on practice and exercises: 10-15 hours
- Projects: 30-40 hours
- **Total: 55-75 hours (approximately 2-3 weeks full-time)**

## Key Concepts You'll Learn

✅ **Components**: Building blocks of React applications
✅ **Props**: Passing data between components
✅ **State**: Managing component data that changes
✅ **Hooks**: useState, useEffect, useReducer, useContext, and more
✅ **Events**: Handling user interactions
✅ **Conditional Rendering**: Show/hide UI based on state
✅ **Lists and Keys**: Rendering dynamic lists
✅ **Forms**: Controlled components, form handling
✅ **Routing**: Multi-page applications with React Router
✅ **Performance**: Optimization with memo, useMemo, useCallback
✅ **Patterns**: Composition, custom hooks, HOCs

## Development Setup

### Using Vite (Recommended)

```bash
# Create new React app with Vite
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

**Why Vite?**
- ⚡ Lightning fast dev server
- 🔥 Hot Module Replacement (HMR)
- 📦 Optimized builds
- 🛠️ Modern tooling out of the box

### Project Structure

```
my-react-app/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── components/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Essential Tools

1. **React DevTools** - Browser extension for debugging React apps
   - [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
   - [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

2. **VS Code Extensions**
   - ES7+ React/Redux/React-Native snippets
   - ESLint
   - Prettier
   - Auto Import

3. **Code Quality Tools**
   - ESLint for React
   - Prettier for formatting
   - Husky for pre-commit hooks

## React vs Other Frameworks

| Feature | React | Vue | Angular |
|---------|-------|-----|---------|
| Type | Library | Framework | Framework |
| Learning Curve | Medium | Easy | Steep |
| Size | Small (~40KB) | Small (~30KB) | Large (~100KB+) |
| Language | JSX | Templates | TypeScript |
| Data Binding | One-way | Two-way | Two-way |
| Use Case | Flexible, any size | Small to medium | Large enterprise |

**React's Philosophy**: Learn React once, use it everywhere (web, mobile, VR, server-side rendering)

## Common Pitfalls to Avoid

❌ Mutating state directly
❌ Forgetting keys in lists
❌ Not using useEffect dependencies correctly
❌ Prop drilling (solved with Context or state management)
❌ Not cleaning up side effects in useEffect
❌ Over-optimizing too early
❌ Not understanding reconciliation

## Additional Resources

- [React Official Documentation](https://react.dev/)
- [React Official Tutorial](https://react.dev/learn/tutorial-tic-tac-toe)
- [React Beta Docs (new documentation)](https://react.dev/learn)
- [React Patterns](https://reactpatterns.com/)
- [Awesome React](https://github.com/enaqx/awesome-react)

---

## What's Next After React?

After completing this module, you'll be ready for:
- **Redux**: Advanced state management
- **Next.js**: Full-stack React framework with SSR
- **TypeScript**: Type-safe React development
- **Testing**: Jest and React Testing Library
- **React Native**: Mobile app development

---

**Note**: This module uses **React 18+** with modern practices. We focus on functional components and hooks (not class components). We use **Vite** for tooling (not Create React App).

Let's start building! 🚀
