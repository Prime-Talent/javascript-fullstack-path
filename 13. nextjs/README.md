# Next.js

## Overview

Next.js is a powerful React framework that enables you to build full-stack web applications with server-side rendering, static site generation, and API routes built-in.

**Why Next.js?**
- ✅ **Server-Side Rendering (SSR)** - Better SEO and performance
- ✅ **Static Site Generation (SSG)** - Lightning-fast page loads
- ✅ **API Routes** - Build full-stack apps without separate backend
- ✅ **File-based routing** - No router configuration needed
- ✅ **Automatic code splitting** - Faster page loads
- ✅ **Built-in optimizations** - Images, fonts, and more
- ✅ **TypeScript support** - First-class TypeScript integration
- ✅ **Production-ready** - Used by top companies

---

## Module Contents

1. **Next.js Fundamentals** - Setup, routing, pages, layouts
2. **Rendering Strategies** - SSR, SSG, ISR, CSR - when to use each
3. **Data Fetching** - getServerSideProps, getStaticProps, client-side fetching
4. **API Routes** - Building backend endpoints in Next.js
5. **Styling & Optimization** - CSS Modules, Tailwind, Image/Font optimization
6. **Deployment** - Vercel deployment, environment variables
7. **Project: Blog** - Static blog with SSG
8. **Project: Full-Stack Todo** - Complete app with API routes + database

---

## Learning Objectives

By the end of this module, you will:
- ✅ Understand **Next.js architecture** and rendering strategies
- ✅ Build **server-rendered React applications**
- ✅ Create **static sites** with optimal performance
- ✅ Build **API endpoints** within Next.js
- ✅ Optimize **images and fonts** automatically
- ✅ Deploy **full-stack applications** to Vercel
- ✅ Choose the **right rendering strategy** for each page
- ✅ Build **production-ready** Next.js applications

---

## Prerequisites

Before starting this module, you should be comfortable with:
- React fundamentals (components, hooks, state)
- JavaScript ES6+ (async/await, destructuring, modules)
- Basic understanding of HTTP and APIs
- CSS basics

**Recommended (but not required):**
- TypeScript basics
- REST API concepts
- Git and version control

---

## Why Next.js?

### React Limitations Next.js Solves

**Problem 1: Client-Side Only Rendering**
```jsx
// Create React App - Everything renders on client
function App() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('/api/data').then(res => res.json()).then(setData);
  }, []);

  if (!data) return <div>Loading...</div>;
  // Problem: Search engines see "Loading..." not content!
}
```

**Next.js Solution: Server-Side Rendering**
```jsx
// Next.js - Content ready when page loads
export async function getServerSideProps() {
  const data = await fetchData();
  return { props: { data } };
}

function Page({ data }) {
  return <div>{data.title}</div>;  // ✅ SEO-friendly, fast!
}
```

**Problem 2: No Built-in Routing**
```jsx
// React - Need to install and configure react-router
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Next.js Solution: File-Based Routing**
```
pages/
├── index.tsx        → /
├── about.tsx        → /about
└── blog/
    ├── index.tsx    → /blog
    └── [slug].tsx   → /blog/:slug
```

**Problem 3: Separate Backend Required**
```
my-app/
├── frontend/  (React app)
└── backend/   (Express API)
```

**Next.js Solution: API Routes**
```typescript
// pages/api/users.ts - Built-in API endpoint!
export default async function handler(req, res) {
  const users = await db.users.findMany();
  res.json(users);
}
```

---

## Next.js vs Alternatives

| Feature | Next.js | Create React App | Gatsby | Remix |
|---------|---------|------------------|--------|-------|
| SSR | ✅ Built-in | ❌ No | ❌ No | ✅ Built-in |
| SSG | ✅ Built-in | ❌ No | ✅ Built-in | ❌ No |
| API Routes | ✅ Yes | ❌ No | ❌ No | ✅ Yes |
| File Routing | ✅ Yes | ❌ No | ✅ Yes | ✅ Yes |
| Image Optimization | ✅ Automatic | ❌ Manual | ✅ Plugin | ✅ Yes |
| TypeScript | ✅ Built-in | ✅ Built-in | ✅ Built-in | ✅ Built-in |
| Learning Curve | Moderate | Easy | Moderate | Moderate |
| Use Case | Full-stack apps | Simple SPAs | Content sites | Full-stack apps |

---

## When to Use Next.js

### ✅ Perfect For:

- **Marketing websites** - SEO is critical
- **E-commerce** - Fast page loads, good SEO
- **Blogs and content sites** - Static generation for speed
- **Dashboards** - Server-side rendering for dynamic data
- **Full-stack apps** - API routes + frontend in one codebase
- **Applications with varied data** - Mix SSR, SSG, CSR per page

### ❌ Not Ideal For:

- **Simple landing pages** - Might be overkill
- **Highly interactive apps** - Pure client-side might be simpler
- **Real-time apps** - Consider dedicated WebSocket servers
- **Static-only sites** - Gatsby might be simpler

---

## Next.js 13+ App Router vs Pages Router

Next.js has two routing paradigms:

### Pages Router (Legacy - Still Supported)
```
pages/
├── index.tsx
├── about.tsx
└── api/
    └── users.ts
```
- Stable and mature
- Well-documented
- This module focuses on Pages Router

### App Router (New - Next.js 13+)
```
app/
├── page.tsx
├── layout.tsx
└── api/
    └── users/
        └── route.ts
```
- React Server Components
- Nested layouts
- Streaming
- More complex, but more powerful

**This module teaches Pages Router** (easier to learn, more resources available). Once you understand Pages Router, App Router will make more sense.

---

## Module Structure

### Week 1: Fundamentals & Rendering (Days 1-3)
1. Next.js setup and file-based routing
2. Pages, layouts, navigation
3. Rendering strategies (SSR, SSG, ISR, CSR)
4. Data fetching patterns
5. Dynamic routes

### Week 2: Full-Stack Features (Days 4-5)
6. API routes and backend logic
7. Database integration
8. Authentication patterns
9. Environment variables
10. Image and font optimization

### Week 3: Production & Projects (Days 6-7)
11. Deployment to Vercel
12. Performance optimization
13. Project: Static Blog
14. Project: Full-Stack Todo App

---

## Quick Start Preview

### Create Next.js App

```bash
npx create-next-app@latest my-app
cd my-app
npm run dev
```

### Simple Page

```tsx
// pages/index.tsx
export default function Home() {
  return (
    <div>
      <h1>Welcome to Next.js!</h1>
      <p>This is a server-rendered React application.</p>
    </div>
  );
}
```

### Dynamic Route

```tsx
// pages/blog/[slug].tsx
export default function BlogPost({ post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}

export async function getStaticProps({ params }) {
  const post = await fetchPost(params.slug);
  return { props: { post } };
}
```

### API Route

```typescript
// pages/api/hello.ts
import type { NextApiRequest, NextApiResponse } from 'next';

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  res.status(200).json({ message: 'Hello from Next.js!' });
}
```

---

## What You'll Build

### Project 1: Static Blog
- Markdown-based content
- Static generation for all posts
- Lightning-fast performance
- SEO-optimized
- Syntax highlighting

### Project 2: Full-Stack Todo App
- Next.js frontend + API routes
- Database integration (Prisma + PostgreSQL)
- CRUD operations
- Authentication
- Deployed to production

---

## Industry Adoption

**Companies Using Next.js:**
- Vercel (creators)
- Netflix
- Twitch
- TikTok
- Nike
- Uber
- Hulu
- Notion (marketing site)

**Why It Matters:**
- High demand in job market
- Well-supported and maintained
- Large community
- Excellent documentation

---

## Performance Benefits

### Automatic Optimizations

```jsx
// Next.js automatically:
// ✅ Code splits by route
// ✅ Prefetches linked pages
// ✅ Optimizes images
// ✅ Minifies code
// ✅ Compresses responses

// You write:
import Image from 'next/image';

<Image src="/photo.jpg" width={500} height={300} alt="Photo" />

// Next.js delivers:
// ✅ WebP format
// ✅ Responsive sizes
// ✅ Lazy loading
// ✅ Blur placeholder
```

---

## Comparison: Traditional React vs Next.js

### Traditional React App (CSR)
```
1. Browser requests index.html
2. Browser downloads JavaScript bundle (large!)
3. JavaScript executes
4. Fetches data from API
5. Renders content
6. User sees page (SLOW)
```

**Problems:**
- ❌ Slow initial page load
- ❌ Poor SEO (empty HTML)
- ❌ Large JavaScript bundle
- ❌ Multiple network requests

### Next.js (SSR/SSG)
```
1. Browser requests page
2. Server renders HTML with content
3. Browser displays page (FAST)
4. JavaScript hydrates for interactivity
5. User sees page immediately
```

**Benefits:**
- ✅ Fast initial page load
- ✅ Great SEO (full HTML)
- ✅ Code splitting (smaller bundles)
- ✅ Progressive enhancement

---

## Tooling & Ecosystem

### Built-in Features
- TypeScript support
- Fast Refresh (instant updates)
- Environment variables
- CSS/Sass support
- CSS Modules
- Built-in ESLint

### Easy Integrations
- Tailwind CSS
- Styled Components
- Prisma (database)
- NextAuth (authentication)
- Vercel Analytics
- Sentry (error tracking)

---

## Estimated Time

- Next.js fundamentals: 4-5 hours
- Rendering strategies: 3-4 hours
- Data fetching patterns: 3-4 hours
- API routes: 3-4 hours
- Styling and optimization: 2-3 hours
- Deployment: 1-2 hours
- Static blog project: 4-6 hours
- Full-stack todo project: 6-8 hours
- **Total: 26-36 hours (approximately 1 week)**

---

## Tips for Learning Next.js

1. **Already know React?** - Next.js will feel natural
2. **Start with SSG** - Easier than SSR to understand
3. **Read error messages** - Next.js has helpful errors
4. **Use TypeScript** - Better developer experience
5. **Check the docs** - Next.js docs are excellent
6. **Deploy early** - See your app live on Vercel
7. **Understand rendering** - Core concept of Next.js

---

## Resources

### Official Documentation
- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js Examples](https://github.com/vercel/next.js/tree/canary/examples)
- [Next.js Learn Course](https://nextjs.org/learn)

### Tools
- [Vercel](https://vercel.com/) - Deployment platform
- [Next.js Conf](https://nextjs.org/conf) - Annual conference
- [Next.js Discord](https://nextjs.org/discord) - Community support

### Integrations
- [Prisma](https://www.prisma.io/) - Database ORM
- [NextAuth.js](https://next-auth.js.org/) - Authentication
- [Tailwind CSS](https://tailwindcss.com/) - Styling

---

## Success Criteria

By the end of this module, you should be able to:

- ✅ Create new Next.js projects from scratch
- ✅ Build pages with file-based routing
- ✅ Choose appropriate rendering strategies (SSR/SSG/ISR/CSR)
- ✅ Fetch data at build time and request time
- ✅ Create API endpoints with Next.js API routes
- ✅ Optimize images and fonts
- ✅ Style applications with CSS Modules or Tailwind
- ✅ Deploy to Vercel
- ✅ Build full-stack applications with Next.js
- ✅ Understand when to use Next.js vs alternatives

---

## Common Misconceptions

❌ **"Next.js is only for static sites"**
- Next.js supports SSR, SSG, ISR, and CSR

❌ **"Next.js is too complex"**
- Start simple, add features as needed

❌ **"Need to learn App Router immediately"**
- Pages Router is stable and easier to learn first

❌ **"Can't use my favorite React libraries"**
- Most React libraries work with Next.js

❌ **"Only works with Vercel"**
- Can deploy anywhere (AWS, Docker, etc.)

---

## Next Steps

Ready to build production-ready React applications with Next.js? Let's start with the fundamentals!

**Start with Lesson 1** → Next.js Fundamentals

---

**Remember:** Next.js is React with superpowers. Everything you know about React still applies. You're just adding server-side rendering, static generation, and API routes! 🚀
