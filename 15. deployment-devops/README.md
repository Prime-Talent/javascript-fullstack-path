# Deployment & DevOps

## Overview

Learn how to deploy full-stack applications to production and implement DevOps practices. This module covers hosting platforms, Docker, CI/CD pipelines, monitoring, and everything needed to take your applications from development to production.

**Why Deployment Matters:**
- ✅ **Make your work public** - Share projects with the world
- ✅ **Build portfolio** - Deployed apps are impressive to employers
- ✅ **Real-world experience** - Production environments differ from development
- ✅ **Career requirement** - All developers must know deployment
- ✅ **DevOps skills** - Highly valued in the job market

---

## Module Contents

1. **Environment Management** - Dev/staging/production, environment variables
2. **Hosting Platforms** - Vercel, Netlify, Render, Railway, AWS basics
3. **Deployment Steps** - Complete deployment workflows
4. **Docker Basics** - Containerization fundamentals
5. **CI/CD** - Automated testing and deployment with GitHub Actions
6. **Monitoring & Logging** - Application monitoring, error tracking
7. **Deployment Projects** - Deploy full-stack applications

---

## Learning Objectives

By the end of this module, you will:
- ✅ Deploy **frontend apps** to Vercel/Netlify
- ✅ Deploy **backend APIs** to Render/Railway
- ✅ Deploy **full-stack apps** with databases
- ✅ Use **Docker** for consistent environments
- ✅ Set up **CI/CD pipelines** with GitHub Actions
- ✅ Implement **monitoring and logging**
- ✅ Manage **environment variables** securely
- ✅ Configure **custom domains** and HTTPS
- ✅ Optimize for **production performance**

---

## Prerequisites

Before starting this module, you should understand:
- JavaScript/TypeScript
- Node.js and Express.js
- React or Next.js
- Git and GitHub
- Basic terminal commands
- Environment variables

---

## Why Production is Different

### Development vs Production

| Aspect | Development | Production |
|--------|-------------|------------|
| **Errors** | Detailed stack traces | Generic error messages |
| **Performance** | Not optimized | Highly optimized |
| **Security** | Relaxed | Strict |
| **Data** | Test data | Real user data |
| **Scale** | Single user (you) | Thousands of users |
| **Uptime** | Can crash | Must be reliable |
| **URLs** | localhost:3000 | yourdomain.com |

### Common Production Challenges

1. **Environment differences**: "Works on my machine" doesn't mean it works in production
2. **Database connections**: Development uses localhost, production uses remote databases
3. **API keys**: Different keys for dev/staging/production
4. **Build optimization**: Minification, bundling, compression
5. **SSL/HTTPS**: Required in production, optional in development
6. **Scaling**: Handling multiple users simultaneously
7. **Monitoring**: Knowing when things break

---

## Deployment Workflow

```
1. Code → Git → GitHub
2. GitHub → CI (tests, build)
3. CI passes → Deploy to hosting platform
4. Platform → Build → Deploy
5. Monitor → Logs → Alerts
```

**Modern deployment is automated** - push to GitHub, and your app deploys automatically.

---

## Hosting Platforms Overview

### Frontend Hosting

**Vercel** (Recommended for Next.js)
- Zero-config Next.js deployment
- Automatic HTTPS
- Global CDN
- Free tier available

**Netlify** (Great for static sites)
- Drag-and-drop deployment
- Form handling
- Serverless functions
- Free tier available

**Cloudflare Pages**
- Unlimited bandwidth (free)
- Fast global CDN
- Git integration

### Backend Hosting

**Render** (Recommended)
- Easy Node.js deployment
- Automatic HTTPS
- PostgreSQL databases included
- Free tier available

**Railway** (Developer-friendly)
- Simple deployment
- Built-in databases
- Fair pricing
- Great DX

**Fly.io** (Global deployment)
- Deploy near users
- Docker-based
- Edge computing

### Database Hosting

**Supabase** (PostgreSQL + realtime)
- Generous free tier
- Built-in auth
- Realtime subscriptions

**PlanetScale** (MySQL)
- Serverless MySQL
- Branching (like Git)
- Free tier

**MongoDB Atlas** (MongoDB)
- Managed MongoDB
- Free tier available
- Global clusters

### Full-Stack Options

**Vercel** (Next.js)
- Frontend + API routes + database
- All-in-one solution

**AWS** (Enterprise)
- EC2, RDS, S3, CloudFront
- Most powerful, most complex
- Required for large-scale apps

---

## Docker Overview

**What is Docker?**
- Package your app with all dependencies
- Runs consistently everywhere
- "Works on my machine" → "Works everywhere"

**Why Docker?**
- ✅ Consistent environments (dev, staging, prod)
- ✅ Easy deployment
- ✅ Isolation (apps don't interfere)
- ✅ Reproducible builds

**Docker Concepts:**
- **Image**: Template for your app
- **Container**: Running instance of an image
- **Dockerfile**: Recipe to build an image
- **Docker Compose**: Multi-container apps

---

## CI/CD Pipeline

**What is CI/CD?**
- **CI (Continuous Integration)**: Automatically test code on every push
- **CD (Continuous Deployment)**: Automatically deploy when tests pass

**GitHub Actions Workflow:**
```
Push code → Run tests → Build app → Deploy to production
```

**Benefits:**
- ✅ Catch bugs before deployment
- ✅ Consistent build process
- ✅ Fast deployment (no manual steps)
- ✅ Rollback if deployment fails

---

## Monitoring & Logging

**Why Monitor?**
- Know when your app crashes
- Track performance issues
- Understand user behavior
- Debug production errors

**Essential Monitoring:**
1. **Error tracking** (Sentry) - Catch and fix errors
2. **Performance monitoring** - Track response times
3. **Uptime monitoring** - Know if your site is down
4. **Log aggregation** - Centralized logging
5. **Analytics** - User behavior and metrics

---

## Environment Variables

**Development:**
```bash
# .env.local
DATABASE_URL=postgresql://localhost:5432/myapp
API_KEY=dev_key_123
NODE_ENV=development
```

**Production:**
```bash
# Set in hosting platform dashboard
DATABASE_URL=postgresql://prod-server/myapp
API_KEY=prod_key_xyz
NODE_ENV=production
```

**Never commit secrets to Git!**

---

## Deployment Checklist

Before deploying to production:

**Code:**
- [ ] All features tested locally
- [ ] Tests passing
- [ ] No console.logs
- [ ] No hardcoded secrets
- [ ] Error handling implemented

**Configuration:**
- [ ] Environment variables configured
- [ ] Database migrations ready
- [ ] CORS configured correctly
- [ ] API rate limiting enabled
- [ ] Security headers set

**Performance:**
- [ ] Frontend optimized (minified, compressed)
- [ ] Images optimized
- [ ] Database indexed
- [ ] Caching implemented
- [ ] CDN configured (if needed)

**Security:**
- [ ] HTTPS enabled
- [ ] Secrets in environment variables
- [ ] Authentication tested
- [ ] Authorization tested
- [ ] Input validation on all endpoints

**Monitoring:**
- [ ] Error tracking set up (Sentry)
- [ ] Logging configured
- [ ] Uptime monitoring enabled
- [ ] Analytics integrated

---

## Common Deployment Errors

### 1. Build Failures

**Problem:** Build fails on hosting platform but works locally

**Solutions:**
- Check Node.js version matches
- Ensure all dependencies in package.json
- Check environment variables
- Review build logs

### 2. Environment Variable Issues

**Problem:** App can't connect to database in production

**Solutions:**
- Verify environment variables are set
- Check variable names (typos)
- Ensure .env is NOT committed (use platform dashboard)

### 3. CORS Errors

**Problem:** Frontend can't call backend API

**Solutions:**
- Configure CORS to allow frontend domain
- Check API URL in frontend
- Ensure HTTPS (not HTTP)

### 4. Database Connection Errors

**Problem:** Can't connect to production database

**Solutions:**
- Check DATABASE_URL is correct
- Verify database is running
- Check firewall/IP whitelist
- Ensure SSL is enabled if required

### 5. Port Binding Issues

**Problem:** App crashes with "Port already in use"

**Solutions:**
```javascript
// ❌ Don't hardcode port
app.listen(3000);

// ✅ Use environment variable
const PORT = process.env.PORT || 3000;
app.listen(PORT);
```

---

## Module Structure

### Week 1: Deployment Basics (Days 1-2)
1. Environment management
2. Deploy frontend to Vercel
3. Deploy backend to Render
4. Connect frontend and backend

### Week 2: Docker & CI/CD (Days 3-4)
5. Docker fundamentals
6. Dockerize applications
7. GitHub Actions setup
8. Automated testing and deployment

### Week 3: Production (Days 5-7)
9. Monitoring and logging
10. Performance optimization
11. Custom domains and HTTPS
12. Complete deployment project

---

## Cost Considerations

**Free Tiers:**
- Vercel: Generous free tier (hobby projects)
- Netlify: 100GB bandwidth/month free
- Render: Free tier for web services (sleeps after inactivity)
- Railway: $5 credit/month free
- Supabase: 2 free projects
- PlanetScale: 1 free database

**Paid Plans (when needed):**
- Vercel Pro: $20/month (remove limitations)
- Render: $7/month (always-on services)
- Railway: Pay-as-you-go ($5/month typical)
- AWS: Variable (can be expensive)

**Cost-saving tips:**
- Use free tiers for learning and side projects
- Start with managed platforms (easier than AWS)
- Monitor usage to avoid surprises
- Upgrade only when necessary

---

## Industry Best Practices

### 1. Use Staging Environment

```
Development → Staging → Production
```

Test in staging before deploying to production.

### 2. Implement Blue-Green Deployment

- Blue: Current production version
- Green: New version
- Switch instantly, rollback if issues

### 3. Database Migrations

- Always use migrations (not manual SQL)
- Test migrations in staging first
- Keep migrations reversible

### 4. Version Everything

- Git tag releases (v1.0.0, v1.1.0)
- Track deployed versions
- Know what's in production

### 5. Monitor Everything

- Uptime (is it running?)
- Performance (is it fast?)
- Errors (what's breaking?)
- Usage (how many users?)

---

## Career Impact

**Deployment skills are essential:**
- 💼 All full-stack roles require deployment knowledge
- 💰 DevOps skills command higher salaries
- 📈 CI/CD experience is in high demand
- 🎯 Portfolio projects must be deployed

**DevOps Career Path:**
- Junior Developer → Full-Stack Developer → DevOps Engineer
- Average DevOps salary: $120k+ (US)

---

## Real-World Deployment Stories

### Success Story 1: Y Combinator Startup

"We deployed to Vercel on day one. Zero DevOps complexity. Focused on building product, not infrastructure." - Startup founder

### Success Story 2: Agency Developer

"Mastering deployment made me invaluable. I deploy 5-10 client sites per month. Automated everything with GitHub Actions." - Freelancer

### Success Story 3: Career Switch

"Learning Docker and Kubernetes helped me transition from frontend to full-stack. Salary increased 40%." - Developer

---

## What You'll Deploy

By the end of this module, you'll have deployed:

1. **Static website** to Netlify
2. **React app** to Vercel
3. **Express API** to Render
4. **Full-stack Next.js app** to Vercel
5. **Dockerized application**
6. **App with CI/CD pipeline**
7. **Monitored production app**

---

## Tools You'll Use

**Essential:**
- Git & GitHub
- Vercel CLI
- Render dashboard
- Docker Desktop
- GitHub Actions

**Optional (advanced):**
- Terraform (infrastructure as code)
- Kubernetes (container orchestration)
- AWS CLI
- Nginx (reverse proxy)

---

## Estimated Time

- Environment management: 1-2 hours
- First deployment (Vercel): 1-2 hours
- Backend deployment (Render): 2-3 hours
- Docker basics: 3-4 hours
- CI/CD setup: 3-4 hours
- Monitoring & logging: 2-3 hours
- Deployment projects: 6-8 hours
- **Total: 18-26 hours (approximately 1 week)**

---

## Success Criteria

By the end of this module, you should be able to:

- ✅ Deploy frontend apps with zero downtime
- ✅ Deploy backend APIs with databases
- ✅ Use Docker for local development
- ✅ Set up automated CI/CD pipelines
- ✅ Monitor production applications
- ✅ Debug production issues
- ✅ Configure custom domains with HTTPS
- ✅ Optimize applications for production
- ✅ Manage secrets securely
- ✅ Handle deployment failures

---

## Resources

**Documentation:**
- [Vercel Docs](https://vercel.com/docs)
- [Netlify Docs](https://docs.netlify.com)
- [Render Docs](https://render.com/docs)
- [Docker Docs](https://docs.docker.com)
- [GitHub Actions](https://docs.github.com/en/actions)

**Learning:**
- [Docker for Beginners](https://docker-curriculum.com)
- [CI/CD with GitHub Actions](https://lab.github.com/githubtraining/github-actions:-continuous-integration)
- [The Twelve-Factor App](https://12factor.net)

**Tools:**
- [Sentry](https://sentry.io) - Error tracking
- [LogRocket](https://logrocket.com) - Session replay
- [UptimeRobot](https://uptimerobot.com) - Uptime monitoring

---

## Next Steps

Ready to deploy your first application? Let's start with environment management!

**Start with Lesson 1** → Environment Management

---

**Remember:** Deployed applications are living proof of your skills. Every deployed project strengthens your portfolio and demonstrates production experience to employers! 🚀
