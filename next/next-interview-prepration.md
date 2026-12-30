# 🚀 Next.js Complete Reference Guide

> A comprehensive interview-ready reference covering Next.js App Router — from fundamentals to advanced patterns.
> Last updated: October 2026

---

## 📑 Table of Contents

1. [What is Next.js?](#1-what-is-nextjs)
2. [React.js vs Next.js](#2-reactjs-vs-nextjs)
3. [Routing in Next.js](#3-routing-in-nextjs)
4. [Layouts, Metadata & Special Files](#4-layouts-metadata--special-files)
5. [Rendering Paradigms](#5-rendering-paradigms)
6. [Streaming, Hydration & Data Fetching](#6-streaming-hydration--data-fetching)
7. [Suspense, Parallel Fetching & Error Handling](#7-suspense-parallel-fetching--error-handling)
8. [Styling in Next.js](#8-styling-in-nextjs)
9. [Image Optimization](#9-image-optimization)
10. [Backend Development](#10-backend-development)

---

## 1. What is Next.js?

**Next.js** is a **React framework** built by **Vercel** that extends React with SSR, SSG, ISR, API routes, and file-based routing — making React a full-stack framework.

### Core Rendering Strategies

| Strategy | What it does | Use case |
|---|---|---|
| **SSG** | Pre-renders at build time | Blogs, docs, marketing |
| **SSR** | Renders on each request | Dashboards, personalized content |
| **ISR** | Re-generates static pages at intervals | E-commerce product pages |
| **CSR** | Renders in the browser | Highly interactive SPAs |

### App Router vs Pages Router

| Feature | Pages Router | App Router |
|---|---|---|
| Directory | `pages/` | `app/` |
| Default component | Client Component | **Server Component** |
| Data fetching | `getServerSideProps`, `getStaticProps` | `fetch()` in components |
| Layouts | `_app.js` (global) | Nested `layout.tsx` per route |
| Server Actions | ❌ | ✅ |
| Status (2026) | Maintenance mode | **Active development** |

### Key Features (Next.js 15+)

- **Turbopack** — default dev server, 5–10× faster
- **React 19** + Server Actions (stable)
- **Partial Prerendering (PPR)**
- **Async request APIs** — `cookies()`, `headers()`, `params` are now async
- **Tagged cache revalidation** — `revalidateTag('blog')`
- **`next/form`** — enhanced HTML forms

---

## 2. React.js vs Next.js

| Feature | React (Library) | Next.js (Framework) |
|---|---|---|
| **Type** | UI component library | Full-stack framework |
| **Rendering** | CSR by default | SSR, SSG, ISR, CSR, RSC |
| **Routing** | Third-party (`react-router`) | Built-in file-based |
| **SEO** | Poor out of the box | Excellent (pre-rendered HTML) |
| **API / Backend** | ❌ Need Express separately | ✅ Route Handlers + Server Actions |
| **Code Splitting** | Manual | Automatic per route |
| **Image Optimization** | Manual | Built-in `<Image>` |
| **Best For** | SPAs, dashboards, internal tools | Public sites, e-commerce, SaaS, blogs |

> **One-liner:** React is the engine, Next.js is the car. You don't choose "engine vs car" — you choose whether you want to build the car yourself or drive one that's already assembled.

---

## 3. Routing in Next.js

### Basic Routing (File-System Based)

app/
├── layout.tsx → Root layout
├── page.tsx → /
├── about/
│ └── page.tsx → /about
└── contact/
└── page.tsx → /contact

### Special Files

| File | Purpose |
|---|---|
| `page.tsx` | Renderable page |
| `layout.tsx` | Shared UI (persists across navigations) |
| `loading.tsx` | Suspense fallback |
| `error.tsx` | Error boundary |
| `not-found.tsx` | Custom 404 |
| `route.ts` | API endpoint |
| `template.tsx` | Layout that re-renders on navigation |

### Nested Routing

app/
└── blog/
├── layout.tsx → Shared blog layout
├── page.tsx → /blog
├── authors/
│ ├── layout.tsx
│ ├── page.tsx → /blog/authors
│ └── jane/
│ └── page.tsx → /blog/authors/jane
└── posts/
└── page.tsx → /blog/posts

### Dynamic Routing

app/blog/[slug]/page.tsx → /blog/any-post-slug

```tsx
// app/blog/[slug]/page.tsx
type Props = { params: Promise<{ slug: string }> };

export default async function BlogPost({ params }: Props) {
  const { slug } = await params;  // Must await (Next.js 15+)
  const post = await getPost(slug);
  return <article><h1>{post.title}</h1></article>;
}

Pre-rendering with generateStaticParams:

export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({ slug: post.slug }));
}

Nested Dynamic Routing
app/shop/[category]/[product]/page.tsx
→ /shop/electronics/iphone-16

type Props = { params: Promise<{ category: string; product: string }> };

export default async function ProductPage({ params }: Props) {
  const { category, product } = await params;
  const item = await getProduct(category, product);
  return <h1>{item.name}</h1>;
}

Catch-All Routes
Type	Syntax	Matches /docs	/docs/a	/docs/a/b/c
Dynamic	[slug]	❌	✅	❌
Catch-All	[...slug]	❌	✅	✅
Optional Catch-All	[[...slug]]	✅	✅	✅

// app/docs/[...slug]/page.tsx
type Props = { params: Promise<{ slug: string[] }> };

export default async function DocsPage({ params }: Props) {
  const { slug } = await params;
  // slug = ['getting-started', 'installation']
  const path = slug.join('/');
  return <article>{/* ... */}</article>;
}

Route Groups (name)
app/
├── (marketing)/
│   ├── about/page.tsx   → /about
│   └── contact/page.tsx → /contact
└── (auth)/
    ├── login/page.tsx   → /login
    └── register/page.tsx → /register

Parentheses are invisible in the URL. Each group can have its own layout.

Private Folders _name
app/blog/
├── page.tsx
├── _components/       → NOT a route
│   └── PostCard.tsx
└── _lib/
    └── utils.ts

Underscore prefix = completely non-routable. Only holds code.

4. Layouts, Metadata & Special Files
Reusable Layouts
// app/layout.tsx → Root layout
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <GlobalNavbar />
        <main>{children}</main>
        <GlobalFooter />
      </body>
    </html>
  );
}

Layouts do NOT unmount during navigation. Only children swaps.

Metadata API
// Static
export const metadata: Metadata = {
  title: { default: 'My App', template: '%s | My App' },
  description: 'Default description',
};

// Dynamic
export async function generateMetadata({ params }): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: { images: [post.coverImage] },
  };
}

Custom 404
// app/not-found.tsx (global)
// app/blog/not-found.tsx (segment-specific)

import { notFound } from 'next/navigation';

export default async function BlogPost({ params }) {
  const post = await getPost(slug);
  if (!post) notFound();  // → Triggers nearest not-found.tsx
}

5. Rendering Paradigms
Static vs Dynamic
Aspect	Static (SSG/ISR)	Dynamic (SSR)
When rendered	Build time / background	Every request
Response time	~50ms (CDN)	~200–500ms
Cost	Low	High
Data freshness	Stale until revalidated	Always fresh
Personalization	❌	✅

What makes a page dynamic (auto-detected):
cookies()
headers()
searchParams
Un-cached fetch
Overriding:
export const dynamic = 'force-static';   // Always static
export const dynamic = 'force-dynamic';   // Always dynamic
export const dynamic = 'auto';            // Default
export const dynamic = 'error';           // Build fails if dynamic
export const revalidate = 60;             // ISR: 60 seconds
export const dynamicParams = false;       // Only pre-generated paths

SSG (Static Site Generation)
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({ slug: post.slug }));
}

Build time: pages pre-rendered → CDN → served in <50ms.

dynamicParams
Value	Behavior for unknown paths
true (default)	Falls through to dynamic rendering (SSR)
false	Returns 404 immediately

ISR (Incremental Static Regeneration)
export const revalidate = 3600;  // Every hour

// On-demand revalidation:
import { revalidatePath, revalidateTag } from 'next/cache';

revalidatePath('/blog/post-1');     // By path
revalidateTag('products');          // By tag (granular)

Flow: Build → Cache → Stale → Background regenerate → User gets stale (fast) → Next request gets fresh.

6. Streaming, Hydration & Data Fetching
Streaming
// app/dashboard/page.tsx
import { Suspense } from 'react';

async function RevenueChart() {
  const data = await fetchRevenue();  // 2s
  return <Chart data={data} />;
}

async function UserProfile() {
  const user = await fetchUser();     // 200ms
  return <Profile user={user} />;
}

export default function Dashboard() {
  return (
    <>
      <Navigation />  {/* Instant */}
      <Suspense fallback={<ProfileSkeleton />}>
        <UserProfile />       {/* 200ms */}
      </Suspense>
      <Suspense fallback={<ChartSkeleton />}>
        <RevenueChart />      {/* 2s — doesn't block the rest */}
      </Suspense>
    </>
  );
}

Server vs Client Components
Aspect	Server Components	Client Components
Directive	None (default)	'use client'
Runs on	Server only	Server + Browser
JS sent	❌ Zero	✅ Full bundle
Hooks	❌	✅
Data fetching	✅ Direct await	⚠️ useEffect / SWR
Secrets	✅	❌

Golden Rule: Push 'use client' as low as possible (leaf components).

Hydration
1. Server renders HTML → sends to browser
2. Browser shows HTML immediately (no JS needed)
3. Browser downloads JS → React "hydrates" → attaches event listeners

Common Hydration Errors
#	Cause	Fix
1	Date/Time mismatch	Format in useEffect
2	window / localStorage during render	Move to useEffect
3	Math.random() / Date.now()	Generate on server, pass as prop
4	Conditional rendering by client state	useEffect to set after mount
5	Invalid HTML nesting	Use valid HTML
6	Browser extensions	suppressHydrationWarning

Data Fetching in Server Components
export default async function ProductsPage() {
  const products = await db.products.findMany({
    where: { published: true },
    orderBy: { createdAt: 'desc' },
  });
  return <ProductGrid products={products} />;
}

Data Fetching in Client Components
'use client';
import useSWR from 'swr';

export default function BlogList() {
  const { data: posts, error, isLoading } = useSWR('/api/posts', fetcher);
  if (isLoading) return <Skeleton />;
  if (error) return <Error />;
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}

Loading Strategies
Scenario	Approach
Whole page slow	loading.tsx
One section slow	<Suspense>
Server → Client streaming	use() hook
Client-side fetch	SWR / TanStack Query
User action	Optimistic UI

7. Suspense, Parallel Fetching & Error Handling
Parallel Data Fetching
// ❌ Waterfall: 3.5s
const user = await fetchUser();
const posts = await fetchUserPosts();
const comments = await fetchComments();

// ✅ Parallel + Streaming: max(2s, 1s, 0.5s) = 2s, but each section appears independently
<Suspense fallback={<ProfileSkeleton />}>
  <UserSection />     {/* 2s */}
</Suspense>
<Suspense fallback={<PostsSkeleton />}>
  <PostsSection />    {/* 1s */}
</Suspense>
<Suspense fallback={<CommentsSkeleton />}>
  <CommentsSection /> {/* 0.5s — appears first! */}
</Suspense>

Server Component inside Client Component
// page.tsx (SERVER)
export default function Page() {
  return (
    <ClientLayout>
      <ServerContent />   {/* Passed as children — NOT imported */}
    </ClientLayout>
  );
}

// ClientLayout.tsx (CLIENT)
'use client';
export default function ClientLayout({ children }) {
  return <div>{children}</div>;
}

❌ Cannot import Server Component into Client Component. ✅ Pass as children.

Context API in Next.js
// context/ThemeContext.tsx
'use client';
const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  return <ThemeContext.Provider value={{ theme, toggleTheme }}>{children}</ThemeContext.Provider>;
}

Context requires 'use client'. Cannot be used in Server Components.

Error Handling Hierarchy
app/
├── global-error.tsx      → Root layout crash (must have <html><body>)
├── error.tsx             → All other segment errors
├── not-found.tsx         → 404
└── dashboard/
    ├── error.tsx         → Dashboard-specific
    └── analytics/
        └── error.tsx     → Analytics-specific

error.tsx (Must be Client Component)
'use client';

export default function Error({ error, reset }) {
  useEffect(() => {
    console.error('Error:', error);
    // Sentry.captureException(error);
  }, [error]);

return (
    <div>
      <h2>Something went wrong</h2>
      <p>{error.message}</p>
      <p>ID: {error.digest}</p>
      <button onClick={() => reset()}>Try Again</button>
    </div>
  );
}

global-error.tsx (Last Resort)
'use client';

export default function GlobalError({ error, reset }) {
  return (
    <html lang="en">
      <body>
        <div>
          <h1>Critical Error</h1>
          <p>ID: {error.digest}</p>
          <button onClick={() => reset()}>Try Again</button>
        </div>
      </body>
    </html>
  );
}

Must render its own <html> and <body>. Only runs in production.

What Catches What
Error Type	Caught by
Rendering error in page	Nearest error.tsx
Root layout crash	global-error.tsx
Event handler error	Manual try/catch / Class Error Boundary
Unhandled promise rejection	window.addEventListener('unhandledrejection')
notFound() call	Nearest not-found.tsx

8. Styling in Next.js
Global CSS
// app/layout.tsx
import './globals.css';

Global CSS can ONLY be imported in root layout.tsx.

CSS Modules
/* header.module.css */
.container { display: flex; padding: 1rem 2rem; }
.logo { font-size: 1.5rem; font-weight: 700; }

import styles from './header.module.css';
<header className={styles.container}>
  <span className={styles.logo}>MyApp</span>
</header>

SCSS
npm install sass

/* card.module.scss */
.card {
  background: white;
  border-radius: 0.5rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);

&:hover { transform: translateY(-2px); }

.title { font-size: 1.125rem; font-weight: 700; }
}

Tailwind CSS v4
npm install tailwindcss @tailwindcss/postcss postcss

// postcss.config.mjs
export default { plugins: { '@tailwindcss/postcss': {} } };

/* app/globals.css */
@import "tailwindcss";

@theme {
  --color-primary: #2563eb;
  --font-display: "Inter", sans-serif;
}

v4 vs v3:

Feature	v3	v4
Config	tailwind.config.js	CSS @theme (optional)
Directives	@tailwind base; etc.	@import "tailwindcss";
Build speed	Baseline	3–10× faster
Content scanning	Manual content: [...]	Automatic

9. Image Optimization
import Image from 'next/image';

// Basic
<Image src="/hero.jpg" alt="Hero" width={1200} height={600} priority />

// Fill mode (responsive)
<div className="relative h-64 w-full overflow-hidden rounded-xl">
  <Image src="/product.jpg" alt="Product" fill sizes="(max-width:768px) 100vw, 50vw" className="object-cover" />
</div>

Remote Images
// next.config.js
const nextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.unsplash.com', pathname: '/**' },
    ],
  },
};

Key Props
Prop	Purpose
width / height	CLS prevention
fill + sizes	Responsive container
priority	LCP image preload
quality	Compression (1–100, default 75)
placeholder="blur"	LQIP
unoptimized	Skip optimization (SVGs)

10. Backend Development
The 3 Backend Primitives
Primitive	What	Best for
Route Handlers	HTTP endpoints (app/api/**/route.ts)	Public APIs, webhooks, mobile
Server Actions	'use server' functions	Internal mutations, forms
Server Components	Async server rendering	Data fetching for UI

Decision Rule
Triggered by YOUR React UI?
├── YES → Server Action
└── NO (external, webhook, mobile) → Route Handler

Route Handler Example
// app/api/posts/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { db } from '@/lib/db';

export async function GET(request: NextRequest) {
  const posts = await db.post.findMany({ orderBy: { createdAt: 'desc' } });
  return NextResponse.json(posts);
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  const post = await db.post.create({ data: body });
  return NextResponse.json(post, { status: 201 });
}

Server Action Example
// app/actions/post.ts
'use server';

import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string;
  const content = formData.get('content') as string;

await db.post.create({ data: { title, content } });
  revalidatePath('/posts');
}

// Form usage (no fetch needed!)
<form action={createPost}>
  <input name="title" required />
  <textarea name="content" required />
  <button>Create Post</button>
</form>

Middleware
// middleware.ts (project root)
import { NextRequest, NextResponse } from 'next/server';

export async function middleware(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith('/dashboard')) {
    const token = request.cookies.get('session')?.value;
    if (!token) {
      return NextResponse.redirect(new URL('/login', request.url));
    }
  }
  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};

Database (Prisma)
// lib/db.ts
import { PrismaClient } from '@prisma/client';
const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };
export const db = globalForPrisma.prisma ?? new PrismaClient();
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db;

DB clients can ONLY be used in Server Components, Server Actions, and Route Handlers. Never in Client Components.

Auth (NextAuth / Auth.js)
// Server Component
import { auth } from '@/lib/auth';

export default async function Dashboard() {
  const session = await auth();
  if (!session?.user) redirect('/login');
  return <DashboardUI user={session.user} />;
}

Project Structure
my-app/
├── middleware.ts
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── api/
│   │   ├── posts/
│   │   │   ├── route.ts
│   │   │   └── [id]/route.ts
│   │   └── webhooks/stripe/route.ts
│   ├── actions/
│   │   ├── post.ts
│   │   └── cart.ts
│   ├── dashboard/
│   │   ├── page.tsx
│   │   ├── layout.tsx
│   │   └── error.tsx
│   └── not-found.tsx
├── lib/
│   ├── db.ts
│   ├── auth.ts
│   └── validators/
└── prisma/
    └── schema.prisma

Common Pitfalls
Pitfall	Fix
Importing DB in Client Component	Use Server Action as bridge
fetch() to own Route Handler from Server Component	Call DB directly
Forgetting await params (15+)	Always const { id } = await params
Server Actions for GET/data fetching	Use Server Component or Route Handler
No input validation in Server Actions	Always use Zod

📚 Quick Reference Cards
Rendering Control
export const dynamic = 'auto' | 'force-static' | 'force-dynamic' | 'error';
export const revalidate = 60;          // ISR (seconds)
export const dynamicParams = false;    // 404 for unknown paths
export const runtime = 'edge';         // Edge runtime
export const fetchCache = 'force-cache' | 'force-no-store';

Caching Options for fetch()
fetch(url, {
  next: {
    revalidate: 60,        // ISR
    tags: ['blog'],        // On-demand revalidation
  },
  cache: 'no-store',       // Always fresh
});

Error Files
File	When	Must be Client?
error.tsx	Segment error	✅ Yes
global-error.tsx	Root layout crash	✅ Yes (+ <html><body>)
not-found.tsx	404	❌ No
loading.tsx	Loading state	❌ No

# Next.js Complete Interview Guide

> A comprehensive, interview-focused reference covering API Routes, MongoDB, Authentication, Server Actions, Advanced Features, and Industry-Level Setup.

---

## 📑 Table of Contents

- [API Routes in Next.js](#api-routes-in-nextjs)
  - [1. Creating GET Route Handler](#1-creating-get-route-handler)
  - [2. Dynamic Route Handler](#2-dynamic-route-handler)
  - [3. Understanding Request Object](#3-understanding-request-object)
  - [4. Handling POST Request](#4-handling-post-request)
  - [5. Implementing Edit Todo (PUT)](#5-implementing-edit-todo-put)
  - [6. Handling DELETE Request](#6-handling-delete-request)
  - [7. Integrating GET and POST Todo APIs](#7-integrating-get-and-post-todo-apis)
  - [8. Integrating PUT and DELETE Todo APIs](#8-integrating-put-and-delete-todo-apis)
- [MongoDB in Next.js](#mongodb-in-nextjs)
  - [9. Connecting MongoDB](#9-connecting-mongodb)
  - [10. Creating Mongoose Model](#10-creating-mongoose-model)
  - [11. CRUD Part 1: Create & Read](#11-crud-part-1-create--read)
  - [12. CRUD Part 2: Update & Delete](#12-crud-part-2-update--delete)
- [Authentication in Next.js](#authentication-in-nextjs)
  - [13. Understanding Auth Flow](#13-understanding-auth-flow)
  - [14. User Registration](#14-user-registration)
  - [15. Working with Cookies](#15-working-with-cookies)
  - [16. Implement Login Feature](#16-implement-login-feature)
  - [17. Protecting Todo Endpoints](#17-protecting-todo-endpoints)
  - [18. Signing Cookies](#18-signing-cookies)
  - [19. Session Based Login](#19-session-based-login)
  - [20. User Profile Feature](#20-user-profile-feature)
  - [21. Logout Feature](#21-logout-feature)
  - [22. Hashing Passwords](#22-hashing-passwords)
- [Deploying Next.js App](#deploying-nextjs-app)
  - [23. Preparing for Deployment](#23-preparing-for-deployment)
  - [24. Deploying on Vercel](#24-deploying-on-vercel)
  - [25. Custom Domain](#25-custom-domain)
- [Server Actions](#server-actions)
  - [26. What are Server Actions?](#26-what-are-server-actions)
  - [27. Server Actions in Client Component](#27-server-actions-in-client-component)
  - [28. useActionState Hook](#28-useactionstate-hook)
  - [29. Basic Client Side Validation](#29-basic-client-side-validation)
  - [30. Form Validation with Zod](#30-form-validation-with-zod)
  - [31. Registration with Server Actions](#31-registration-with-server-actions)
  - [32. Login with Server Actions](#32-login-with-server-actions)
  - [33. Server Actions without Forms](#33-server-actions-without-forms)
- [Advanced Next.js Features](#advanced-nextjs-features)
  - [34. Middleware](#34-middleware)
  - [35. Rewrite vs Redirect](#35-rewrite-vs-redirect)
  - [36. Edge Runtime](#36-edge-runtime)
  - [37. Internationalization (i18n)](#37-internationalization-i18n)
  - [38. Google Login with Auth.js](#38-google-login-with-authjs)
- [Industry Level Setup](#industry-level-setup)
  - [39. ESLint Deep Dive](#39-eslint-deep-dive)
  - [40. ESLint as Formatter](#40-eslint-as-formatter)
  - [41. Prettier Setup](#41-prettier-setup)
  - [42. Lint-Staged](#42-lint-staged)
- [Quick Reference](#quick-reference)

---

## API Routes in Next.js

### 1. Creating GET Route Handler

**Q: How do you create a GET route handler in Next.js App Router?**

**A:** Create a file at `app/api/your-endpoint/route.ts` and export an async function named `GET`.

```typescript
// app/api/todos/route.ts
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
  const todos = await getTodos();
  return NextResponse.json(todos, { status: 200 });
}

Key Points:

File must be named route.ts inside app/ directory
URL path = folder structure: app/api/todos/route.ts → /api/todos
Query params: new URL(request.url).searchParams.get('key')
Use NextResponse.json() for JSON, new Response() for raw text/binary
Unsupported methods return 405 Method Not Allowed
2. Dynamic Route Handler
Q: How do you handle dynamic segments (like /api/todos/:id)?

A: Use a folder with brackets: app/api/todos/[id]/route.ts. In Next.js 15, params is a Promise.

// app/api/todos/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';

type Params = { params: Promise<{ id: string }> };

export async function GET(request: NextRequest, { params }: Params) {
  const { id } = await params; // ← REQUIRED in Next.js 15
  const todo = await getTodoById(id);
  if (!todo) {
    return NextResponse.json({ error: 'Not found' }, { status: 404 });
  }
  return NextResponse.json(todo);
}

Key Points:

⚠️ Next.js 15 breaking change: params is Promise<{ id: string }> — MUST await
Multiple dynamic segments: app/api/users/[userId]/todos/[todoId]/route.ts
Catch-all: app/api/[...slug]/route.ts
3. Understanding Request Object
Q: What is the Request object and how do you use it?

A: The first argument to any route handler is a Request/NextRequest object from the Web API.

import { NextRequest } from 'next/server';

export async function POST(request: NextRequest) {
  const body = await request.json();
  const auth = request.headers.get('authorization');
  const token = request.cookies.get('session')?.value;
  const { searchParams } = new URL(request.url);
  const page = searchParams.get('page');
  const method = request.method;
}

Property	Description
request.json()	Parse JSON body (async)
request.text()	Get raw text body
request.formData()	Parse multipart form data
request.headers	Read request headers
request.cookies	Read cookies (NextRequest only)
request.nextUrl	URL object with pathname, searchParams
request.method	HTTP method string
request.geo	Geolocation (Edge Runtime only)

4. Handling POST Request
Q: How do you handle a POST request?

A:

// app/api/todos/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  try {
    const { title, description } = await request.json();

if (!title) {
      return NextResponse.json({ error: 'Title is required' }, { status: 400 });
    }

const newTodo = await createTodo({ title, description });
    return NextResponse.json(newTodo, { status: 201 });
  } catch (error) {
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}

Status Codes:

Code	Meaning
200	OK
201	Created
204	No Content (delete)
400	Bad Request
401	Unauthorized
404	Not Found
500	Server Error

5. Implementing Edit Todo (PUT)
Q: How do you implement an update endpoint?

A:

// app/api/todos/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';

type Params = { params: Promise<{ id: string }> };

export async function PUT(request: NextRequest, { params }: Params) {
  const { id } = await params;
  const { title, description } = await request.json();

const updated = await updateTodo(id, { title, description });

if (!updated) {
    return NextResponse.json({ error: 'Todo not found' }, { status: 404 });
  }

return NextResponse.json(updated, { status: 200 });
}

PUT vs PATCH:

PUT → replaces entire resource
PATCH → updates only specified fields
6. Handling DELETE Request
Q: How do you implement a DELETE endpoint?

A:

// app/api/todos/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';

type Params = { params: Promise<{ id: string }> };

export async function DELETE(request: NextRequest, { params }: Params) {
  const { id } = await params;
  const deleted = await deleteTodo(id);

if (!deleted) {
    return NextResponse.json({ error: 'Todo not found' }, { status: 404 });
  }

return new Response(null, { status: 204 });
}

Convention: Return 204 No Content for successful deletes.

7. Integrating GET and POST Todo APIs
Q: How do you integrate frontend with GET and POST API routes?

A:

// Server Component — direct call, no fetch needed
// app/todos/page.tsx
import { getTodos } from '@/lib/todos';

export default async function TodosPage() {
  const todos = await getTodos();
  return <TodoList todos={todos} />;
}

// Client Component — use fetch
'use client';
import { useState } from 'react';

export default function AddTodoForm() {
  const [title, setTitle] = useState('');

const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    const res = await fetch('/api/todos', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title }),
    });
    const data = await res.json();
  };

return (
    <form onSubmit={handleSubmit}>
      <input value={title} onChange={e => setTitle(e.target.value)} />
      <button>Add</button>
    </form>
  );
}

Rule: Server Components → direct function call. Client Components → fetch().

8. Integrating PUT and DELETE Todo APIs
Q: How do you wire up edit and delete from the frontend?

A:

'use client';

const handleEdit = async (id: string, data: { title: string }) => {
  const res = await fetch(`/api/todos/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });
};

const handleDelete = async (id: string) => {
  const res = await fetch(`/api/todos/${id}`, { method: 'DELETE' });
  // No body, no Content-Type needed for DELETE
};

After mutations: call revalidatePath('/todos') (Server Actions) or router.refresh() (Client).

MongoDB in Next.js
9. Connecting MongoDB
Q: How do you connect MongoDB in Next.js?

A: Use Mongoose with a cached connection pattern.

// lib/mongodb.ts
import mongoose from 'mongoose';

const MONGODB_URI = process.env.MONGODB_URI!;

let cached = (global as any).mongoose;

if (!cached) {
  cached = (global as any).mongoose = { conn: null, promise: null };
}

export async function dbConnect() {
  if (cached.conn) return cached.conn;

if (!cached.promise) {
    cached.promise = mongoose
      .connect(MONGODB_URI, { bufferCommands: false })
      .then((m) => m);
  }

try {
    cached.conn = await cached.promise;
  } catch (e) {
    cached.promise = null;
    throw e;
  }

return cached.conn;
}

Why caching?

Dev hot-reload creates multiple connections → "Too many open connections" error
global.mongoose persists across hot-reloads in same Node.js process
10. Creating Mongoose Model
Q: How do you create a Mongoose model/schema?

A:

// models/Todo.ts
import mongoose, { Schema, Document } from 'mongoose';

export interface ITodo extends Document {
  title: string;
  description?: string;
  completed: boolean;
  userId: string;
  createdAt: Date;
  updatedAt: Date;
}

const TodoSchema = new Schema<ITodo>(
  {
    title: { type: String, required: true, trim: true },
    description: { type: String, default: '' },
    completed: { type: Boolean, default: false },
    userId: { type: String, required: true, index: true },
  },
  { timestamps: true }
);

const Todo =
  (mongoose.models.Todo as mongoose.Model<ITodo>) ||
  mongoose.model<ITodo>('Todo', TodoSchema);

export default Todo;

Key Points:

mongoose.models.Todo || prevents "OverwriteModelError" on hot-reload
timestamps: true → auto createdAt + updatedAt
index: true → DB index for faster queries
11. CRUD Part 1: Create & Read
Q: How do you implement Create and Read operations?

A:

// app/api/todos/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { dbConnect } from '@/lib/mongodb';
import Todo from '@/models/Todo';

// CREATE
export async function POST(request: NextRequest) {
  await dbConnect();
  const { title, description, userId } = await request.json();
  const todo = await Todo.create({ title, description, userId });
  return NextResponse.json(todo, { status: 201 });
}

// READ ALL
export async function GET(request: NextRequest) {
  await dbConnect();
  const { searchParams } = new URL(request.url);
  const userId = searchParams.get('userId');
  const todos = await Todo.find({ userId }).sort({ createdAt: -1 });
  return NextResponse.json(todos);
}

// app/api/todos/[id]/route.ts
// READ ONE
export async function GET(request: NextRequest, { params }: Params) {
  const { id } = await params;
  await dbConnect();
  const todo = await Todo.findById(id);
  if (!todo) return NextResponse.json({ error: 'Not found' }, { status: 404 });
  return NextResponse.json(todo);
}

Operation	Method
Create	Todo.create(data)
Read All	Todo.find({ filter })
Read One	Todo.findById(id)

12. CRUD Part 2: Update & Delete
Q: How do you implement Update and Delete operations?

A:

// app/api/todos/[id]/route.ts

// UPDATE
export async function PUT(request: NextRequest, { params }: Params) {
  const { id } = await params;
  const body = await request.json();
  await dbConnect();

const todo = await Todo.findByIdAndUpdate(
    id,
    { $set: body },
    { new: true, runValidators: true }
  );

if (!todo) return NextResponse.json({ error: 'Not found' }, { status: 404 });
  return NextResponse.json(todo);
}

// DELETE
export async function DELETE(request: NextRequest, { params }: Params) {
  const { id } = await params;
  await dbConnect();

const todo = await Todo.findByIdAndDelete(id);
  if (!todo) return NextResponse.json({ error: 'Not found' }, { status: 404 });
  return new Response(null, { status: 204 });
}

Operation	Method
Update	Todo.findByIdAndUpdate(id, { $set: data }, { new: true })
Delete	Todo.findByIdAndDelete(id)

new: true → returns the updated document (not old one)

Authentication in Next.js
13. Understanding Auth Flow
Q: Explain the complete authentication flow.

A:

User submits credentials
    → Server validates (bcrypt.compare)
        → Creates session token (JWT)
            → Sets httpOnly cookie
                → Subsequent requests carry cookie
                    → Server verifies session
                        → Grants / denies access

Security Principles:

Never store plain-text passwords → use bcrypt/argon2
Never store session in localStorage → XSS vulnerable
Use httpOnly + Secure + SameSite cookies
Sign cookies to prevent tampering
14. User Registration
Q: How do you implement user registration with password hashing?

A:

// app/api/auth/register/route.ts
import { NextRequest, NextResponse } from 'next/server';
import bcrypt from 'bcryptjs';
import { dbConnect } from '@/lib/mongodb';
import User from '@/models/User';

export async function POST(request: NextRequest) {
  try {
    const { name, email, password } = await request.json();

if (!name || !email || !password) {
      return NextResponse.json({ error: 'All fields required' }, { status: 400 });
    }

await dbConnect();

const existing = await User.findOne({ email });
    if (existing) {
      return NextResponse.json({ error: 'Email already registered' }, { status: 409 });
    }

const salt = await bcrypt.genSalt(10);
    const hashedPassword = await bcrypt.hash(password, salt);

const user = await User.create({ name, email, password: hashedPassword });

const { password: _, ...safeUser } = user.toObject();
    return NextResponse.json(safeUser, { status: 201 });
  } catch (error) {
    return NextResponse.json({ error: 'Registration failed' }, { status: 500 });
  }
}

Cost factor 10 = 2^10 iterations. Standard range: 10–12.

15. Working with Cookies
Q: How do you set and read cookies in Next.js?

A:

// SET (in Route Handler)
const res = NextResponse.json({ ok: true });
res.cookies.set('session', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  path: '/',
  maxAge: 60 * 60 * 24 * 7, // 7 days
});
return res;

// READ (in Server Component / Route Handler)
import { cookies } from 'next/headers';

const cookieStore = await cookies(); // Next.js 15: async!
const session = cookieStore.get('session')?.value;

Option	Purpose
httpOnly: true	JS can't read → XSS protection
secure: true	HTTPS only
sameSite: 'lax'	CSRF protection
path: '/'	Available on all routes

⚠️ Next.js 15: cookies() is async — must await.

16. Implement Login Feature
Q: How do you implement a login endpoint?

A:

// app/api/auth/login/route.ts
import { NextRequest, NextResponse } from 'next/server';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { dbConnect } from '@/lib/mongodb';
import User from '@/models/User';

const JWT_SECRET = process.env.JWT_SECRET!;

export async function POST(request: NextRequest) {
  const { email, password } = await request.json();
  await dbConnect();

const user = await User.findOne({ email }).select('+password');

if (!user || !(await bcrypt.compare(password, user.password))) {
    return NextResponse.json({ error: 'Invalid credentials' }, { status: 401 });
  }

const token = jwt.sign(
    { userId: user._id, email: user.email },
    JWT_SECRET,
    { expiresIn: '7d' }
  );

const res = NextResponse.json({ success: true });
  res.cookies.set('auth-token', token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: 60 * 60 * 24 * 7,
  });

return res;
}

Timing Attack Prevention: Always run bcrypt.compare against a dummy hash if user not found, to keep response time consistent.

17. Protecting Todo Endpoints
Q: How do you protect API routes for authenticated users only?

A:

// lib/auth.ts
import jwt from 'jsonwebtoken';
import { cookies } from 'next/headers';

export async function getAuthUser() {
  const cookieStore = await cookies();
  const token = cookieStore.get('auth-token')?.value;

if (!token) return null;

try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!);
    return decoded; // { userId, email, iat, exp }
  } catch {
    return null;
  }
}

// app/api/todos/route.ts
import { getAuthUser } from '@/lib/auth';

export async function GET() {
  const user = await getAuthUser();
  if (!user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

await dbConnect();
  const todos = await Todo.find({ userId: user.userId });
  return NextResponse.json(todos);
}

Two approaches:

Approach	Where	Pros	Cons
Middleware	middleware.ts	Fast, runs before route	No DB access
Route Handler	Each handler	Full verification	Repetitive

18. Signing Cookies
Q: What is cookie signing and why is it important?

A: Cookie signing adds a cryptographic signature so the server can detect tampering.

// Next.js App Router — auto-signs cookies
import { cookies } from 'next/headers';
const cookieStore = await cookies();
cookieStore.set('session', JSON.stringify({ userId: '123' }), { httpOnly: true });
// Auto-signed using AUTH_SECRET env var

// Manual signing with jose (for Edge/Middleware)
import { SignJWT, jwtVerify } from 'jose';

const secret = new TextEncoder().encode(process.env.COOKIE_SECRET);

// Sign
const signed = await new SignJWT({ userId: '123' })
  .setProtectedHeader({ alg: 'HS256' })
  .setExpirationTime('7d')
  .sign(secret);

// Verify
const { payload } = await jwtVerify(signed, secret);

Why? httpOnly prevents JS access, but user can still edit cookies in DevTools. Signing detects tampering.

19. Session Based Login
Q: How does session-based auth work vs JWT?

A:

Feature	Session-based	JWT
Storage	Server (DB/Redis)	Client (cookie)
Revocation	Easy (delete session)	Hard (blacklist)
State	Stateful	Stateless
Performance	DB hit per request	No DB hit
Scaling	Needs shared store	Scales easily

// Session-based: Store in MongoDB
const token = crypto.randomBytes(32).toString('hex');
await Session.create({
  token,
  userId: user._id,
  expiresAt: new Date(Date.now() + 7 * 24 * 3600 * 1000),
});
res.cookies.set('session', token, { httpOnly: true, secure: true });

// Verify on each request:
const session = await Session.findOne({ token, expiresAt: { $gt: new Date() } });

For a Todo app: JWT in httpOnly cookie is simpler. For enterprise: session + Redis.

20. User Profile Feature
Q: How do you build a user profile page with authenticated access?

A:

// app/profile/page.tsx (Server Component)
import { getAuthUser } from '@/lib/auth';
import { dbConnect } from '@/lib/mongodb';
import User from '@/models/User';
import { redirect } from 'next/navigation';

export default async function ProfilePage() {
  const auth = await getAuthUser();
  if (!auth) redirect('/login');

await dbConnect();
  const user = await User.findById(auth.userId);

return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <p>Member since: {user.createdAt.toLocaleDateString()}</p>
    </div>
  );
}

// app/api/profile/route.ts (PUT)
export async function PUT(request: NextRequest) {
  const auth = await getAuthUser();
  if (!auth) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

const { name } = await request.json();
  await dbConnect();
  const user = await User.findByIdAndUpdate(auth.userId, { $set: { name } }, { new: true });
  return NextResponse.json(user);
}

redirect('/login') from next/navigation works in Server Components as an auth guard.

21. Logout Feature
Q: How do you implement logout?

A:

// app/api/auth/logout/route.ts
import { NextResponse } from 'next/server';

export async function POST() {
  const res = NextResponse.json({ success: true });
  res.cookies.delete('auth-token');
  return res;
}

// Client-side
'use client';
import { useRouter } from 'next/navigation';

export default function LogoutButton() {
  const router = useRouter();

const handleLogout = async () => {
    await fetch('/api/auth/logout', { method: 'POST' });
    router.push('/login');
    router.refresh();
  };

return <button onClick={handleLogout}>Logout</button>;
}

For session-based: also delete the session document from DB.

22. Hashing Passwords
Q: How and why do you hash passwords?

A:

import bcrypt from 'bcryptjs';

// Hashing (registration)
const salt = await bcrypt.genSalt(10);
const hashed = await bcrypt.hash('userPassword123', salt);
// → "$2a$10$N9qo8uLOickgx2ZMRZoMye..."

// Verifying (login)
const isMatch = await bcrypt.compare('userPassword123', hashed); // true
const isWrong = await bcrypt.compare('wrongPassword', hashed);   // false

Algorithm	Use for
bcrypt	Passwords (slow by design, cost factor)
argon2	Passwords (newer, memory-hard, GPU-resistant)
❌ MD5/SHA1	Never for passwords (too fast, rainbow tables)

Cost factor 10 ≈ 100ms, Factor 12 ≈ 400ms. Balance security vs UX.

Deploying Next.js App
23. Preparing for Deployment
Q: What are the key steps to prepare for production?

A:

# 1. Set env vars on hosting platform
# 2. Build
npm run build
# 3. Test production build
npm start

Checklist:

[ ] All env vars configured (MONGODB_URI, JWT_SECRET, AUTH_SECRET)
[ ] No console.log in production code
[ ] Error boundaries added
[ ] Security headers configured
[ ] Rate limiting on auth endpoints
[ ] .env.local NOT committed to git
24. Deploying on Vercel
Q: How do you deploy on Vercel?

A:

# CLI
npm i -g vercel
vercel          # Preview
vercel --prod   # Production

Or via GitHub:

Push code to GitHub
vercel.com → "Add New Project" → Import repo
Auto-detects Next.js
Add env vars in Dashboard → Settings → Environment Variables
Deploy!
Key Features:

Zero-config for Next.js
Preview Deployments: Every PR gets unique URL
Serverless limits: 10s (Hobby) / 60s (Pro)
25. Custom Domain
Q: How do you connect a custom domain?

A:

On Vercel: Project → Settings → Domains → Add domain

At DNS provider:

Type	Name	Value
A	@	76.76.21.21
CNAME	www	cname.vercel-dns.com

DNS propagation: 5 min – 48 hrs (usually < 1 hr). SSL/HTTPS is auto-provisioned by Vercel.

Server Actions
26. What are Server Actions?
Q: What are Server Actions and how do they differ from API Routes?

A: Server Actions are async functions that run on the server, triggered directly from the client — no separate API endpoint needed.

// app/actions/todos.ts
'use server';

import { dbConnect } from '@/lib/mongodb';
import Todo from '@/models/Todo';

export async function createTodo(formData: FormData) {
  const title = formData.get('title') as string;
  await dbConnect();
  await Todo.create({ title, userId: '123' });
}

// Client Component
'use client';
import { createTodo } from '@/app/actions/todos';

export default function AddTodo() {
  return (
    <form action={createTodo}>
      <input name="title" />
      <button>Add Todo</button>
    </form>
  );
}

Feature	Server Actions	API Routes
Endpoint	No separate URL	/api/...
CSRF protection	Built-in	Manual
Return type	Data, redirect, revalidate	Must return Response
Use case	Form mutations	Webhooks, file uploads
Client call	Direct function ref	fetch()

27. Server Actions in Client Component
Q: How do you use a Server Action inside a Client Component?

A:

// 'use client'
'use client';
import { addTodo } from '@/actions';
import { useActionState } from 'react';

export default function AddTodoForm() {
  const [state, formAction, isPending] = useActionState(addTodo, { message: '' });

return (
    <form action={formAction}>
      <input name="title" placeholder="New todo..." />
      <button disabled={isPending}>{isPending ? 'Adding...' : 'Add'}</button>
      {state.message && <p>{state.message}</p>}
    </form>
  );
}

Server Actions can be called from any component (Server or Client).

28. useActionState Hook
Q: What does useActionState do?

A: useActionState (React 19) manages form state with Server Actions.

const [state, formAction, isPending] = useActionState(serverAction, initialState);

Return Value	Description
state	Return value from last server action call
formAction	Pass to <form action={formAction}>
isPending	true while action is in flight

'use client';
import { useActionState } from 'react';
import { signup } from '@/actions';

const initialState = { success: false, errors: {}, message: '' };

export default function Signup() {
  const [state, formAction, isPending] = useActionState(signup, initialState);

return (
    <form action={formAction}>
      <input name="email" />
      {state.errors?.email && <span>{state.errors.email[0]}</span>}
      <button disabled={isPending}>{isPending ? 'Signing up...' : 'Sign Up'}</button>
      {state.success && <p>{state.message}</p>}
    </form>
  );
}

Replaces deprecated useFormState and useFormStatus from React 18.

29. Basic Client Side Validation
Q: How do you do basic client-side validation?

A:

'use client';
import { useState } from 'react';

export default function SignupForm() {
  const [errors, setErrors] = useState<Record<string, string>>({});

const validate = (data: { email: string; password: string }) => {
    const errs: Record<string, string> = {};
    if (!data.email) errs.email = 'Email is required';
    else if (!/^\S+@\S+\.\S+$/.test(data.email)) errs.email = 'Invalid email';
    if (!data.password) errs.password = 'Password is required';
    else if (data.password.length < 8) errs.password = 'Min 8 characters';
    return errs;
  };

const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    const formData = new FormData(e.target as HTMLFormElement);
    const data = {
      email: formData.get('email') as string,
      password: formData.get('password') as string,
    };
    const errs = validate(data);
    if (Object.keys(errs).length > 0) {
      setErrors(errs);
      return;
    }
  };

return (
    <form onSubmit={handleSubmit}>
      <input name="email" />
      {errors.email && <span className="error">{errors.email}</span>}
      <input name="password" type="password" />
      {errors.password && <span className="error">{errors.password}</span>}
      <button>Submit</button>
    </form>
  );
}

Rule: Client validation = UX. Server validation = Security. Always do BOTH.

30. Form Validation with Zod
Q: How do you use Zod for type-safe validation?

A:

// lib/schemas.ts
import { z } from 'zod';

export const signupSchema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

export type SignupData = z.infer<typeof signupSchema>;

// actions.ts
'use server';
import { signupSchema } from '@/lib/schemas';
import { revalidatePath } from 'next/cache';

export async function signup(prevState: any, formData: FormData) {
  const parsed = signupSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    password: formData.get('password'),
  });

if (!parsed.success) {
    return {
      success: false,
      errors: parsed.error.flatten().fieldErrors,
    };
  }

const { name, email, password } = parsed.data;
  // ... create user
  revalidatePath('/dashboard');
  return { success: true, message: 'Account created!' };
}

Key Zod methods:

Method	Returns
schema.parse(data)	Data or throws
schema.safeParse(data)	{ success, data, error }
error.flatten().fieldErrors	{ email: ['Invalid email'], ... }
z.infer<typeof schema>	TypeScript type

31. Registration with Server Actions
Q: How do you implement registration using Server Actions?

A:

// app/actions/auth.ts
'use server';
import { signupSchema } from '@/lib/schemas';
import bcrypt from 'bcryptjs';
import { dbConnect } from '@/lib/mongodb';
import User from '@/models/User';
import { redirect } from 'next/navigation';

export async function register(prevState: any, formData: FormData) {
  const parsed = signupSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    password: formData.get('password'),
  });

if (!parsed.success) {
    return { success: false, errors: parsed.error.flatten().fieldErrors };
  }

const { name, email, password } = parsed.data;
  await dbConnect();

const existing = await User.findOne({ email });
  if (existing) {
    return { success: false, errors: { email: ['Email already registered'] } };
  }

const hashed = await bcrypt.hash(password, 10);
  await User.create({ name, email, password: hashed });

redirect('/login');
}

No fetch(), no API route. Form → Server Action → validate → hash → save → redirect. All in one function.

32. Login with Server Actions
Q: How do you implement login using a Server Action?

A:

// app/actions/auth.ts
'use server';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { cookies } from 'next/headers';
import { dbConnect } from '@/lib/mongodb';
import User from '@/models/User';
import { redirect } from 'next/navigation';

export async function login(prevState: any, formData: FormData) {
  const email = formData.get('email') as string;
  const password = formData.get('password') as string;

await dbConnect();
  const user = await User.findOne({ email }).select('+password');

if (!user || !(await bcrypt.compare(password, user.password))) {
    return { success: false, message: 'Invalid email or password' };
  }

const token = jwt.sign(
    { userId: user._id },
    process.env.JWT_SECRET!,
    { expiresIn: '7d' }
  );

const cookieStore = await cookies();
  cookieStore.set('auth-token', token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: 60 * 60 * 24 * 7,
  });

redirect('/dashboard');
}

In Next.js 15, cookies() is async in Server Actions. redirect() works inside Server Actions.

33. Server Actions without Forms
Q: Can you call Server Actions outside of a form?

A: Yes! Call directly from event handlers.

// actions.ts
'use server';
export async function toggleTodo(id: string) {
  await dbConnect();
  await Todo.findByIdAndUpdate(id, { $set: { completed: true } });
  revalidatePath('/todos');
}

export async function deleteTodo(id: string) {
  await dbConnect();
  await Todo.findByIdAndDelete(id);
  revalidatePath('/todos');
}

// Client component
'use client';
import { toggleTodo, deleteTodo } from '@/actions';

export default function TodoItem({ todo }: { todo: Todo }) {
  return (
    <div>
      <span>{todo.title}</span>
      <button onClick={() => toggleTodo(todo._id)}>Complete</button>
      <button onClick={() => deleteTodo(todo._id)}>Delete</button>
    </div>
  );
}

Rules:

Arguments must be serializable (string, number, object, array)
❌ Cannot pass: functions, class instances, Map, Set
Advanced Next.js Features
34. Middleware
Q: What is Middleware and when should you use it?

A: Middleware runs before every request on the Edge Runtime.

// middleware.ts
import { NextRequest, NextResponse } from 'next/server';

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const session = request.cookies.get('auth-token');

if (pathname.startsWith('/dashboard') && !session) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/admin/:path*'],
};

Use Cases:

Auth redirects
A/B testing
Geolocation
Bot blocking
Header injection
i18n routing
Limitations:

Runs on Edge Runtime (V8 isolates)
❌ Cannot use: fs, path, child_process, most Node.js built-ins
✅ Can use: Web APIs, fetch, crypto, jose
35. Rewrite vs Redirect
Q: What is the difference between redirect() and rewrite()?

A:

// REDIRECT: Browser URL changes
return NextResponse.redirect(new URL('/login', request.url));
// Browser shows: /login

// REWRITE: Browser URL stays same
return NextResponse.rewrite(new URL('/en/about', request.url));
// Browser still shows: /about
// Server serves: /en/about

redirect()	rewrite()
URL changes?	✅ Yes (307/308)	❌ No
User sees?	New URL	Original URL
Use case	Auth, 404s	i18n, A/B testing
HTTP status	307/308	200

i18n Example:

export function middleware(request: NextRequest) {
  const locale = request.cookies.get('locale')?.value || 'en';
  const { pathname } = request.nextUrl;

if (pathname.startsWith('/' + locale)) return NextResponse.next();

const url = request.nextUrl.clone();
  url.pathname = `/${locale}${pathname}`;
  return NextResponse.rewrite(url);
}

36. Edge Runtime
Q: What is the Edge Runtime?

A: A V8-based environment running at CDN edge locations (closer to users).

// Opt into Edge Runtime for a route handler
export const runtime = 'edge';

Feature	Node.js Runtime	Edge Runtime
Location	Single server	Global CDN (100+ locations)
Latency	Higher	Lower
APIs	Full Node.js	Web APIs only
fs, path	✅	❌
Cold starts	Slower	Near-zero
Use case	DB queries, heavy compute	Auth, redirects, i18n

Middleware always runs on Edge. Route Handlers default to Node.js. Server Components always on Node.js.

37. Internationalization (i18n)
Q: How do you implement i18n in Next.js?

A:

Option 1: Middleware-based (URL prefix)

// middleware.ts
import { NextRequest, NextResponse } from 'next/server';

const locales = ['en', 'hi', 'es'];

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const hasLocale = locales.some(l => pathname.startsWith(`/${l}`));
  if (hasLocale) return NextResponse.next();

const locale = request.cookies.get('locale')?.value
    || request.headers.get('accept-language')?.split(',')[0].slice(0, 2)
    || 'en';

const url = request.nextUrl.clone();
  url.pathname = `/${locale}${pathname}`;
  return NextResponse.rewrite(url);
}

export const config = {
  matcher: ['/((?!api|_next|.*\\..*).*)'],
};

Option 2: next-intl (recommended)

npm install next-intl

// middleware.ts
import createMiddleware from 'next-intl/middleware';
import { getRequestConfig } from './i18n/request';

export default createMiddleware(getRequestConfig);

export const config = {
  matcher: ['/((?!api|_next|.*\\..*).*)'],
};

Use useTranslations() in Client Components, getTranslations() in Server Components.

38. Google Login with Auth.js
Q: How do you add Google OAuth login using Auth.js (NextAuth v5)?

A:

npm install next-auth @auth/core

// auth.ts (root level)
import NextAuth from 'next-auth';
import Google from 'next-auth/providers/google';

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) token.id = user.id;
      return token;
    },
    session({ session, token }) {
      session.userId = token.id as string;
      return session;
    },
  },
});

// app/auth/[...nextauth]/route.ts
import { handlers } from '@/auth';
export const { GET, POST } = handlers;

// Sign in button
'use client';
import { signIn } from 'next-auth/react';

export default function GoogleButton() {
  return (
    <button onClick={() => signIn('google', { callbackUrl: '/dashboard' })}>
      Sign in with Google
    </button>
  );
}

Protect routes:

const session = await auth();
if (!session) redirect('/login');

Industry Level Setup
39. ESLint Deep Dive
Q: How do you configure ESLint with TypeScript in Next.js?

A:

Next.js 15+ uses ESLint 9 flat config:

// eslint.config.mjs
import { FlatCompat } from '@eslint/eslintrc';

const compat = new FlatCompat({
  baseDirectory: import.meta.dirname,
});

const eslintConfig = [
  ...compat.extends(
    'next/core-web-vitals',
    'next/typescript',
    'plugin:import/recommended',
    'plugin:import/typescript',
    'plugin:@typescript-eslint/recommended'
  ),
  {
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/no-explicit-any': 'warn',
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      'import/order': [
        'error',
        {
          groups: ['builtin', 'external', 'internal', 'parent', 'sibling', 'index'],
          'newlines-between': 'always',
          alphabetize: { order: 'asc' },
        },
      ],
    },
  },
];

export default eslintConfig;

Flat config (ESLint 9) replaces .eslintrc.json — single eslint.config.mjs file.

40. ESLint as Formatter
Q: Can ESLint replace Prettier as a formatter?

A: Yes, using fixable rules:

{
  rules: {
    'semi': ['error', 'always'],
    'quotes': ['error', 'single', { avoidEscape: true }],
    'indent': ['error', 2],
    'comma-dangle': ['error', 'always-multiline'],
    'arrow-parens': ['error', 'always'],
    'object-curly-spacing': ['error', 'always'],
    'space-before-function-paren': ['error', 'never'],
    'eol-last': ['error', 'always'],
    'no-multiple-empty-lines': ['error', { max: 1 }],
  }
}

{ "scripts": { "lint": "eslint . --fix" } }

Approach	Pros	Cons
ESLint only	One tool, no conflicts	Less powerful for complex formatting
ESLint + Prettier	Best of both	Two tools to maintain

Recommended: ESLint for linting + Prettier for formatting.

41. Prettier Setup
Q: How do you set up Prettier?

A:

npm install -D prettier eslint-config-prettier

// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80,
  "arrowParens": "always"
}

// .prettierignore
node_modules
.next
out
build

// package.json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}

Critical: Add eslint-config-prettier as the LAST entry in ESLint config:

// eslint.config.mjs
import prettier from 'eslint-config-prettier';

export default [
  // ...other configs
  prettier, // ← MUST be last
];

42. Lint-Staged
Q: How do you configure lint-staged?

A:

npm install -D lint-staged husky
npx husky init

// .lintstagedrc.json
{
  "*.{js,jsx,ts,tsx}": [
    "eslint --fix",
    "prettier --write"
  ],
  "*.{json,md,css}": [
    "prettier --write"
  ]
}

# .husky/pre-commit
npx lint-staged

Flow:

git add . → git commit → Husky triggers pre-commit
→ lint-staged runs ESLint + Prettier on STAGED FILES ONLY
→ Error? → Commit blocked
→ Pass? → Files updated, commit proceeds

Why? Running ESLint on entire project every commit is slow. Lint-staged only checks what you're committing.

Quick Reference
Section	Key Takeaway
API Routes	route.ts + export HTTP method. Next.js 15: await params
MongoDB	Cache in global. mongoose.models.X || for hot-reload
Auth	bcrypt + JWT in httpOnly cookie + verify in every route
Deployment	Vercel = zero-config. Custom domain = A + CNAME
Server Actions	'use server' + useActionState. No fetch. Built-in CSRF
Middleware	Edge Runtime. Auth, i18n, A/B. No Node.js APIs
ESLint + Prettier	ESLint = rules, Prettier = format, lint-staged = speed