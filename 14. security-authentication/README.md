# Security & Authentication

## Overview

Security is critical for any web application. This module covers authentication, authorization, and common security vulnerabilities to help you build secure, production-ready applications.

**Why Security Matters:**
- ✅ **Protect user data** - Legal and ethical obligation
- ✅ **Build trust** - Users trust secure applications
- ✅ **Prevent attacks** - Stop hackers and malicious actors
- ✅ **Compliance** - Meet legal requirements (GDPR, HIPAA, etc.)
- ✅ **Career requirement** - Expected by all employers

---

## Module Contents

1. **Security Fundamentals** - OWASP Top 10, security mindset
2. **Authentication Basics** - Sessions vs tokens, password security
3. **JWT Implementation** - Token-based authentication
4. **OAuth 2.0** - Third-party authentication (Google, GitHub)
5. **Authorization** - Role-based access control (RBAC)
6. **Secure Coding** - Input validation, XSS, CSRF, SQL injection
7. **Project: Secure Auth System** - Complete authentication implementation

---

## Learning Objectives

By the end of this module, you will:
- ✅ Understand **common security vulnerabilities** (OWASP Top 10)
- ✅ Implement **secure authentication** with JWT
- ✅ Add **OAuth 2.0** login (Google, GitHub)
- ✅ Create **role-based authorization**
- ✅ Prevent **XSS, CSRF, SQL injection** attacks
- ✅ Hash and verify **passwords securely**
- ✅ Implement **secure session management**
- ✅ Follow **security best practices**

---

## Prerequisites

Before starting this module, you should understand:
- JavaScript ES6+ and async/await
- Express.js and API development
- Databases (SQL or NoSQL)
- HTTP (cookies, headers, status codes)
- React basics (for frontend integration)

---

## Why Security is Critical

### Real-World Data Breaches

**2023 Breaches:**
- **LastPass** - Password manager breach (millions affected)
- **T-Mobile** - 37 million customer records stolen
- **Twitter** - 200 million user emails leaked
- **ChatGPT** - Payment info and conversations exposed

**Consequences:**
- 💰 Financial losses (millions in fines)
- 📉 Stock price drops
- ⚖️ Legal action and lawsuits
- 😞 Loss of customer trust
- 🚪 Company closures

### Cost of Security Breaches

**Average costs:**
- Data breach: **$4.35 million** (IBM 2022)
- Lost business: **$1.42 million**
- Legal fees: **$1.24 million**
- Customer notification: **$0.27 million**

**Prevention is cheaper than recovery!**

---

## OWASP Top 10 (2021)

The most critical web application security risks:

1. **Broken Access Control** - Users access unauthorized data
2. **Cryptographic Failures** - Weak encryption, exposed secrets
3. **Injection** - SQL injection, command injection
4. **Insecure Design** - Flawed architecture
5. **Security Misconfiguration** - Default passwords, open ports
6. **Vulnerable Components** - Outdated libraries
7. **Authentication Failures** - Weak passwords, no MFA
8. **Data Integrity Failures** - Unsigned software, untrusted data
9. **Logging Failures** - No audit trail
10. **SSRF** - Server-side request forgery

We'll cover prevention for all of these.

---

## Authentication vs Authorization

### Authentication: Who are you?
Verifying identity (login)

```
User provides: email + password
System verifies: Is this correct?
Result: User identified (or rejected)
```

### Authorization: What can you do?
Determining permissions

```
User is: John (authenticated)
System checks: Does John have permission?
Result: Access granted or denied
```

**Example:**
- Authentication: John logs in ✅
- Authorization: John can edit posts? ✅
- Authorization: John can delete users? ❌ (admin only)

---

## Module Structure

### Week 1: Authentication (Days 1-3)
1. Security fundamentals and OWASP Top 10
2. Password security (hashing, salting, bcrypt)
3. JWT implementation
4. Session management
5. Login/register flow

### Week 2: Advanced Auth & Security (Days 4-5)
6. OAuth 2.0 integration
7. Role-based authorization
8. Common vulnerabilities (XSS, CSRF, SQL injection)
9. Secure coding practices
10. Security testing

### Week 3: Project (Days 6-7)
11. Build complete auth system
12. Add OAuth providers
13. Implement RBAC
14. Security audit and testing

---

## Authentication Methods Comparison

| Method | Security | Scalability | Mobile | Use Case |
|--------|----------|-------------|--------|----------|
| **Sessions** | Medium | Limited | Poor | Traditional web apps |
| **JWT** | High | Excellent | Excellent | Modern APIs, SPAs |
| **OAuth** | High | Excellent | Excellent | Third-party login |
| **API Keys** | Medium | Good | Good | Server-to-server |

---

## What You'll Build

### Project: Secure Authentication System

**Features:**
- User registration with validation
- Login with JWT
- Email verification
- Password reset flow
- OAuth (Google, GitHub)
- Role-based authorization
- Protected routes (frontend + backend)
- Session management
- Rate limiting
- CSRF protection

**Tech Stack:**
- Backend: Express + TypeScript
- Database: PostgreSQL + Prisma
- Auth: JWT + bcrypt
- OAuth: Passport.js or NextAuth
- Frontend: React/Next.js

---

## Common Vulnerabilities Preview

### SQL Injection
```js
// ❌ VULNERABLE
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ SAFE
const query = 'SELECT * FROM users WHERE email = ?';
db.query(query, [email]);
```

### XSS (Cross-Site Scripting)
```js
// ❌ VULNERABLE
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ✅ SAFE
<div>{userInput}</div>
```

### Password Storage
```js
// ❌ NEVER DO THIS
user.password = plainPassword;

// ✅ ALWAYS HASH
user.password = await bcrypt.hash(plainPassword, 10);
```

---

## Security Mindset

### Think Like an Attacker

**Questions to ask:**
- What's the worst someone could do with this feature?
- How could I bypass this validation?
- What if I send unexpected input?
- Can I access data I shouldn't see?
- What happens if I replay this request?

### Defense in Depth

**Multiple layers of security:**
1. Input validation (frontend)
2. Input validation (backend) ✅ **Never trust client!**
3. Authentication
4. Authorization
5. Database constraints
6. Logging and monitoring
7. Rate limiting

**If one layer fails, others still protect.**

---

## Industry Standards

### Password Requirements
- ✅ Minimum 8 characters (12+ recommended)
- ✅ Mix: uppercase, lowercase, numbers, symbols
- ✅ No common passwords (password123, qwerty)
- ✅ No dictionary words
- ✅ Password strength meter

### Token Security
- ✅ Use HTTPS only
- ✅ Short expiration (15 min access, 7 day refresh)
- ✅ Secure storage (httpOnly cookies or memory)
- ✅ Token rotation
- ✅ Revocation capability

### Session Security
- ✅ Secure, HttpOnly, SameSite cookies
- ✅ CSRF tokens
- ✅ Session expiration
- ✅ Session invalidation on logout
- ✅ Regenerate session ID on login

---

## Tools & Libraries

### Password Hashing
- **bcrypt** - Industry standard (recommended)
- **argon2** - Modern alternative
- **scrypt** - Node.js built-in

### JWT
- **jsonwebtoken** - Most popular
- **jose** - Modern, secure

### OAuth
- **Passport.js** - Flexible, many strategies
- **NextAuth.js** - Next.js specific
- **Grant** - OAuth middleware

### Validation
- **Zod** - TypeScript-first (recommended)
- **Joi** - Mature, feature-rich
- **Yup** - Popular with forms

### Security Headers
- **helmet** - Express security headers
- **cors** - CORS configuration

---

## Estimated Time

- Security fundamentals: 2-3 hours
- Password security & hashing: 2-3 hours
- JWT implementation: 4-5 hours
- OAuth integration: 4-5 hours
- Authorization (RBAC): 3-4 hours
- Secure coding practices: 3-4 hours
- Vulnerabilities prevention: 4-5 hours
- Project implementation: 10-12 hours
- **Total: 32-40 hours (approximately 1 week)**

---

## Success Criteria

By the end of this module, you should be able to:

- ✅ Implement secure user registration and login
- ✅ Hash passwords with bcrypt
- ✅ Generate and verify JWT tokens
- ✅ Integrate OAuth providers (Google, GitHub)
- ✅ Create role-based authorization
- ✅ Prevent common attacks (XSS, CSRF, SQL injection)
- ✅ Validate and sanitize user input
- ✅ Configure security headers
- ✅ Implement rate limiting
- ✅ Build production-ready auth systems

---

## Common Mistakes to Avoid

❌ **Storing passwords in plain text**
- Always hash with bcrypt or argon2

❌ **Trusting client-side validation**
- Always validate on server

❌ **Using weak secrets**
- Generate strong, random secrets (32+ characters)

❌ **Not using HTTPS**
- All production apps must use HTTPS

❌ **Logging sensitive data**
- Never log passwords, tokens, credit cards

❌ **Rolling your own crypto**
- Use established libraries

❌ **No rate limiting**
- Protect against brute force attacks

❌ **Ignoring security updates**
- Keep dependencies updated

---

## Security Resources

### Official Documentation
- [OWASP](https://owasp.org/) - Security standards
- [Auth0 Blog](https://auth0.com/blog/) - Auth best practices
- [MDN Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)

### Tools
- [npm audit](https://docs.npmjs.com/cli/v8/commands/npm-audit) - Check for vulnerabilities
- [Snyk](https://snyk.io/) - Security scanning
- [OWASP ZAP](https://www.zaproxy.org/) - Penetration testing
- [Let's Encrypt](https://letsencrypt.org/) - Free SSL certificates

### Learning
- [PortSwigger Academy](https://portswigger.net/web-security) - Free security training
- [HackTheBox](https://www.hackthebox.com/) - Practice hacking
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) - Vulnerable app for learning

---

## Legal & Compliance

### Regulations to Know
- **GDPR** - European data protection (Europe)
- **CCPA** - California privacy law (US)
- **HIPAA** - Healthcare data (US)
- **PCI DSS** - Payment card data (Global)
- **SOC 2** - Security auditing (US)

### Key Requirements
- 🔒 Encrypt data at rest and in transit
- 📋 Data breach notification (72 hours)
- 🗑️ User data deletion on request
- 📝 Privacy policy and terms
- 🛡️ Security controls documentation

---

## Career Impact

**Security skills are highly valued:**
- 💰 Higher salaries (10-20% premium)
- 🎯 More job opportunities
- 📈 Career advancement
- 🏆 Industry certifications available

**Security-focused roles:**
- Security Engineer
- DevSecOps Engineer
- Application Security Engineer
- Security Architect

---

## Next Steps

Ready to build secure applications? Let's start with security fundamentals!

**Start with Lesson 1** → Security Fundamentals

---

**Remember:** Security is not optional. It's your responsibility to protect your users' data. One security breach can destroy a company. Build secure applications from day one! 🔒
