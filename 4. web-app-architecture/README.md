# Web Application Architecture

## Overview

Learn how to build production-ready web applications with Node.js and Express.js. This module covers everything from basic HTTP servers to complete REST APIs with authentication, validation, and error handling.

**Time:** 15-20 hours

---

## Why This Module Matters

**Backend development is the backbone of web applications.**

Understanding web architecture helps you:
- ✅ Build APIs that frontends can consume
- ✅ Handle thousands of concurrent requests
- ✅ Structure code for maintainability
- ✅ Implement security best practices
- ✅ Debug production issues
- ✅ Scale applications

---

## Module Contents

### 1. Web App Architecture Fundamentals
Understand the big picture:
- What is a web application?
- Client-server architecture
- HTTP protocol deep-dive
- Web server vs application server
- Request-response cycle
- Status codes and when to use them

### 2. HTTP Server Basics
Build servers from scratch:
- Node.js `http` module
- Handling different routes
- Parsing URL parameters
- Setting response headers
- Content types
- HTTP drills project

### 3. Express.js Fundamentals ⭐ NEW
Modern web framework:
- Why Express.js?
- Hello World to production
- Application structure
- Configuration management
- Environment variables

### 4. Routing ⭐ NEW
Handle different endpoints:
- Route methods (GET, POST, PUT, DELETE, PATCH)
- Route parameters
- Query strings
- Route handlers
- Router modules
- Route organization

### 5. Middleware ⭐ NEW
The heart of Express:
- What is middleware?
- Built-in middleware
- Third-party middleware
- Custom middleware
- Error handling middleware
- Middleware chain

### 6. Request & Response ⭐ NEW
Working with HTTP:
- Request object (req.body, req.params, req.query)
- Response methods (res.json, res.send, res.status)
- Headers manipulation
- Cookies
- File uploads

### 7. REST API Design ⭐ NEW
Industry standards:
- REST principles
- Resource naming conventions
- HTTP methods and CRUD
- Status codes best practices
- API versioning
- Response formatting
- Pagination, filtering, sorting

### 8. Error Handling ⭐ NEW
Robust applications:
- Try/catch patterns
- Express error handlers
- Custom error classes
- 404 handlers
- Async error handling
- Error logging

### 9. Request Validation ⭐ NEW
Data integrity:
- Input validation with Zod
- Schema validation
- Sanitization
- Error messages

### 10. Authentication & Authorization ⭐ NEW
Secure your API:
- JWT authentication
- Password hashing with bcrypt
- Protected routes
- Role-based access control (RBAC)
- Refresh tokens

### 11. API Documentation ⭐ NEW
Document your API:
- OpenAPI/Swagger basics
- Generating documentation
- Interactive API docs
- Testing with Swagger UI

### 12. Logging & Monitoring ⭐ NEW
Production readiness:
- Winston logger setup
- Log levels
- Structured logging
- Log rotation
- Monitoring basics

### 13. Rate Limiting & Security ⭐ NEW
Protect your API:
- Rate limiting
- CORS configuration
- Helmet.js security headers
- Input sanitization
- SQL injection prevention

### 14. Projects
Build real applications:
- **HTTP Server Drills** - Build server with native Node.js
- **IPL Project II** - Convert to web app with visualization
- **Blog API** ⭐ NEW - Full CRUD with Express
- **Task Manager API** ⭐ NEW - REST API with authentication

---

## Learning Path

**Start here if you're new:**
1. Web App Architecture (understand the fundamentals)
2. HTTP Server Basics (learn how servers work)
3. Express.js Fundamentals (learn the framework)
4. Routing (handle different endpoints)
5. Middleware (understand the chain)
6. Request & Response (work with HTTP)
7. REST API Design (industry standards)
8. Projects (practice!)

**Already know basics?**
- Jump to REST API Design
- Study Error Handling for production
- Learn Authentication patterns
- Build the projects

---

## What You'll Build

### Project 1: HTTP Server (Native Node.js)
Build a server without frameworks:
- Handle multiple routes
- Return HTML, JSON, and UUID
- Implement delays
- Return different status codes

### Project 2: IPL Project II
Enhance previous project:
- Express server
- Serve static files
- Visualize data with Highcharts
- RESTful endpoints

### Project 3: Blog API ⭐ NEW
Complete CRUD API:
- Create, read, update, delete posts
- User authentication
- Comments system
- Input validation
- Error handling
- API documentation

### Project 4: Task Manager API ⭐ NEW
Production-ready API:
- User registration and login
- JWT authentication
- Protected routes
- RBAC (user roles)
- Comprehensive error handling
- Rate limiting
- Full test suite

---

## Prerequisites

**You should be comfortable with:**
- JavaScript fundamentals
- Async/await
- Promises
- Arrow functions
- ES6+ syntax

**Don't worry if you're not an expert!** We'll explain everything as we go.

---

## Tools You'll Need

- **Node.js** (v18+)
- **Code editor** (VS Code recommended)
- **Postman** or **Thunder Client** (for testing APIs)
- **Git** (version control)

---

## Key Concepts

### Before This Module

You know:
- JavaScript basics
- How to run Node.js scripts
- Async programming

### After This Module

You'll understand:
- ✅ How web servers work
- ✅ HTTP protocol and status codes
- ✅ How to build REST APIs
- ✅ Express.js framework
- ✅ Middleware pattern
- ✅ Authentication with JWT
- ✅ API design best practices
- ✅ Error handling strategies
- ✅ Request validation
- ✅ Production readiness

---

## REST API Principles

**Key principles you'll learn:**

1. **Resources** - Use nouns, not verbs
   - ✅ GET /users
   - ❌ GET /getUsers

2. **HTTP Methods** - Use the right verb
   - GET - Read
   - POST - Create
   - PUT/PATCH - Update
   - DELETE - Delete

3. **Status Codes** - Communicate clearly
   - 200 - Success
   - 201 - Created
   - 400 - Bad request
   - 401 - Unauthorized
   - 404 - Not found
   - 500 - Server error

4. **Consistent Structure** - Predictable responses
   ```json
   {
     "success": true,
     "data": { ... },
     "message": "User created successfully"
   }
   ```

---

## Common Pitfalls

### 1. Not Using Middleware
```javascript
// ❌ Repetitive code
app.get('/api/users', (req, res) => {
  if (!req.headers.authorization) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  // ... rest of code
});

// ✅ Use middleware
const auth = (req, res, next) => {
  if (!req.headers.authorization) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  next();
};

app.get('/api/users', auth, (req, res) => {
  // ... handler code
});
```

### 2. Not Validating Input
```javascript
// ❌ No validation
app.post('/api/users', (req, res) => {
  const user = await User.create(req.body);
  // What if req.body has invalid data?
});

// ✅ Validate input
app.post('/api/users', validate(userSchema), async (req, res) => {
  const user = await User.create(req.body);
  res.status(201).json(user);
});
```

### 3. Not Handling Errors
```javascript
// ❌ Unhandled errors crash server
app.get('/api/users', async (req, res) => {
  const users = await User.findAll(); // Might throw error!
  res.json(users);
});

// ✅ Handle errors
app.get('/api/users', async (req, res, next) => {
  try {
    const users = await User.findAll();
    res.json(users);
  } catch (error) {
    next(error);
  }
});
```

---

## Debugging Tips

**Common issues:**
- "Cannot GET /api/users" - Route not defined or wrong method
- "Cannot POST /api/users" - Body parser not configured
- "CORS error" - CORS not configured for frontend origin
- "401 Unauthorized" - Missing or invalid token
- "500 Internal Server Error" - Unhandled exception

**Tools:**
- `console.log()` for quick debugging
- Postman/Thunder Client for testing APIs
- Chrome DevTools Network tab
- Node.js debugger (VS Code)

---

## Success Metrics

By the end of this module, you should be able to:

- [ ] Explain how HTTP works
- [ ] Build a server with native Node.js http module
- [ ] Create Express applications
- [ ] Design RESTful APIs
- [ ] Implement middleware chains
- [ ] Handle errors gracefully
- [ ] Validate user input
- [ ] Implement JWT authentication
- [ ] Document APIs with Swagger
- [ ] Test APIs with Postman
- [ ] Structure Express applications
- [ ] Deploy to production

---

## Estimated Timeline

- **Architecture & HTTP:** 3-4 hours
- **Express Basics:** 2-3 hours
- **Middleware & Routing:** 2-3 hours
- **REST API Design:** 2-3 hours
- **Authentication:** 2-3 hours
- **Advanced Topics:** 2-3 hours
- **Projects:** 4-6 hours
- **Total:** 15-20 hours

---

## Additional Resources

**Documentation:**
- [Express.js Official Docs](https://expressjs.com/)
- [Node.js HTTP Module](https://nodejs.org/api/http.html)
- [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP)

**Tools:**
- [Postman](https://www.postman.com/)
- [Thunder Client](https://www.thunderclient.com/)
- [Swagger Editor](https://editor.swagger.io/)

**Best Practices:**
- [REST API Best Practices](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- [Express.js Production Best Practices](https://expressjs.com/en/advanced/best-practice-performance.html)

---

## Let's Get Started!

Ready to build production-ready web applications? Start with **Web App Architecture Fundamentals**!

**Remember:** Building APIs is a fundamental skill. Take your time, understand the concepts, and practice with projects. Every backend developer started exactly where you are now!

---

## Questions?

If you get stuck:
1. Re-read the relevant section
2. Test with Postman
3. Check server logs
4. Use debugger
5. Draw the request flow
6. Ask for help in the community

**You've got this! 🚀**
