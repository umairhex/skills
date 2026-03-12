---
name: nextjs-ssr-best-practices
description: >
  Use this skill whenever working with Next.js 16+ App Router rendering strategy,
  server/client component boundaries, SSR, SSG, ISR, streaming, React Server Components
  (RSC), Server Actions, or SEO metadata generation. Trigger on phrases like "server
  component", "use client", "App Router", "generateMetadata", "ISR", "revalidate",
  "server action", "next/cache", "getServerSideProps replacement", or any question about
  rendering strategy, data fetching patterns, or client/server code separation in a
  Next.js project. Also trigger when auditing, refactoring, or debugging a Next.js page
  for performance, bundle size, or SEO — even if the user doesn't use the word "SSR".
---

# Next.js 16+ SSR — Server/Client Separation & SEO

## The mental model that matters most

In the App Router, **every component is a Server Component by default**. The `'use client'`
directive creates a bundle boundary — everything in that file and everything it imports
ships to the browser. The goal is to keep that boundary as far down the tree as possible,
so the server does the heavy lifting (data fetching, auth, secrets) and the client only
handles interactivity.

This inverts the old Next.js model. When in doubt, don't add `'use client'`.

---

## Step 1 — Classify the page before writing any code

Getting the rendering mode right determines SEO, performance, and architecture. Use this
tree:

```
Is the content identical for every visitor?
├─ YES → Static (SSG) — default, no config needed
└─ NO ↓

Does the content change on a schedule (minutes to hours)?
├─ YES → ISR  →  export const revalidate = <seconds>
└─ NO ↓

Does it depend on the authenticated user or need real-time data?
├─ YES → Dynamic SSR  →  export const dynamic = 'force-dynamic'
└─ NO  → ISR with short interval (30–60s)
```

| Page type             | Mode    | Config                        |
|-----------------------|---------|-------------------------------|
| Homepage, docs        | Static  | *(none)*                      |
| Blog post, product    | ISR     | `revalidate = 60`–`3600`      |
| News feed, live data  | SSR     | `dynamic = 'force-dynamic'`   |
| User dashboard, cart  | SSR     | `dynamic = 'force-dynamic'`   |

A common mistake is defaulting everything to SSR "to be safe" — this removes CDN caching
entirely and puts load on your server for pages that don't need it.

---

## Step 2 — Structure files to enforce the boundary

Naming your folders `server/`, `client/`, and `shared/` makes the separation visible and
auditable. When a teammate opens a PR and sees a DB import in `client/`, they catch it
immediately.

```
src/
├── app/
│   ├── layout.tsx              ← Server Component — never add 'use client' here
│   ├── (public)/blog/[slug]/page.tsx
│   └── (auth)/dashboard/page.tsx
├── components/
│   ├── server/                 ← DB queries, auth checks, heavy computation
│   ├── client/                 ← useState, onClick, browser APIs
│   └── shared/                 ← Stateless UI primitives (Button, Card, etc.)
├── lib/
│   ├── db.ts                   ← starts with `import 'server-only'`
│   └── auth.ts                 ← starts with `import 'server-only'`
└── actions/                    ← Server Actions only ('use server' at module level)
    └── post.actions.ts
```

The `server-only` package causes a **build-time error** if a client component tries to
import a server lib — this is your safety net for secrets and DB credentials.

```bash
npm install server-only
```

---

## Step 3 — Implement server data + client interactivity as separate layers

The pattern is always: server component fetches, passes data as props to a client island.

```typescript
// app/blog/[slug]/page.tsx — Server Component (no 'use client')
import { LikeButton } from '@/components/client/LikeButton';
import { CommentForm } from '@/components/client/CommentForm';
import { getPost } from '@/lib/db';           // server-only, never touches the browser

export const revalidate = 60;

export async function generateStaticParams() {
  const posts = await getTopPosts(20);         // pre-generate at build time
  return posts.map(p => ({ slug: p.slug }));
}

export default async function BlogPost({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);     // runs only on the server
  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.html }} />
      <LikeButton initialCount={post.likes} /> {/* client island */}
      <CommentForm postId={post.id} />         {/* another client island */}
    </article>
  );
}
```

```typescript
// components/client/LikeButton.tsx — interactive island
'use client';
import { useState } from 'react';
import { likePost } from '@/actions/post.actions';  // Server Action

export function LikeButton({ initialCount }: { initialCount: number }) {
  const [count, setCount] = useState(initialCount);
  return (
    <button onClick={async () => { await likePost(); setCount(c => c + 1); }}>
      ❤ {count}
    </button>
  );
}
```

```typescript
// actions/post.actions.ts — mutations run on the server
'use server';
import 'server-only';
import { revalidatePath } from 'next/cache';

export async function likePost(postId: string) {
  await db.post.update({ where: { id: postId }, data: { likes: { increment: 1 } } });
  revalidatePath(`/blog/${postId}`);  // clears the ISR cache for this page
}
```

---

## Step 4 — Add streaming for pages with multiple slow fetches

Without Suspense, the slowest fetch blocks the entire page. Streaming lets fast sections
paint immediately while slow ones arrive independently — this directly improves LCP.

```typescript
import { Suspense } from 'react';
import { ProductSkeleton, ReviewsSkeleton } from '@/components/shared/Skeletons';

export default function ProductPage({ params }: { params: { id: string } }) {
  return (
    <main>
      <Suspense fallback={<ProductSkeleton />}>
        <ProductDetails id={params.id} />    {/* fast — cached product data */}
      </Suspense>

      <Suspense fallback={<ReviewsSkeleton />}>
        <UserReviews productId={params.id} />  {/* slow — user-generated content */}
      </Suspense>
    </main>
  );
}
```

Each Suspense boundary is independent. The page shell and fast sections arrive in the
first chunk; slow sections stream in as their data resolves.

---

## Step 5 — Add SEO metadata on the server

Metadata generated server-side is in the HTML before any JS runs, making it immediately
readable by all crawlers. The `generateMetadata` function shares the same `fetch()` call
as the page component — Next.js deduplicates it, so there's no extra request.

```typescript
// Static metadata (site-wide defaults in layout.tsx)
export const metadata: Metadata = {
  title: { template: '%s | MySite', default: 'MySite' },
  description: 'The best platform for ...',
  metadataBase: new URL('https://mysite.com'),
  openGraph: { type: 'website', siteName: 'MySite' },
  twitter: { card: 'summary_large_image' },
  robots: { index: true, follow: true },
};

// Dynamic metadata for content pages (blog/[slug]/page.tsx)
export async function generateMetadata(
  { params }: { params: { slug: string } }
): Promise<Metadata> {
  const post = await getPost(params.slug);  // deduplicated with page fetch
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      images: [{ url: post.coverImage, width: 1200, height: 630 }],
      type: 'article',
      publishedTime: post.createdAt,
    },
    alternates: { canonical: `https://mysite.com/blog/${params.slug}` },
  };
}
```

**Always set `alternates.canonical`** on dynamic-route pages — without it, query-string
variants (`?ref=twitter`) can get indexed as separate pages, diluting link equity.

### JSON-LD for rich snippets

Embed schema markup as a server-rendered `<script>` tag so it's available without JS:

```typescript
// components/server/JsonLd.tsx — no 'use client', always server-rendered
export function JsonLd({ data }: { data: Record<string, unknown> }) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
    />
  );
}

// In your page:
<JsonLd data={{
  '@context': 'https://schema.org',
  '@type': 'Article',
  headline: post.title,
  datePublished: post.createdAt,
  author: { '@type': 'Person', name: post.author.name },
}} />
```

### Sitemap and robots (auto-generated via file conventions)

```typescript
// app/sitemap.ts  →  served at /sitemap.xml
export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getAllPosts();
  return [
    { url: 'https://mysite.com', priority: 1.0, changeFrequency: 'weekly' },
    ...posts.map(p => ({
      url: `https://mysite.com/blog/${p.slug}`,
      lastModified: p.updatedAt,
      changeFrequency: 'weekly' as const,
      priority: 0.8,
    })),
  ];
}

// app/robots.ts  →  served at /robots.txt
export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: '*', allow: '/', disallow: ['/api/', '/dashboard/'] }],
    sitemap: 'https://mysite.com/sitemap.xml',
  };
}
```

---

## Step 6 — Validate before shipping

**Architecture:**
- [ ] `'use client'` appears only on leaf components, never on layouts or pages
- [ ] All `lib/` files that touch DB or secrets start with `import 'server-only'`
- [ ] Server Actions live in `actions/` with `'use server'` at module top, never inline
- [ ] Slow data fetches are wrapped in `<Suspense>` boundaries
- [ ] `next build` confirms target pages show `○` (static) or `λ` (dynamic) as intended

**SEO:**
- [ ] Every public page has a unique `<title>` and `<description>`
- [ ] Open Graph tags on all shareable pages
- [ ] `alternates.canonical` on all dynamic-route pages
- [ ] JSON-LD on articles, products, and breadcrumb paths
- [ ] `robots.ts` blocks `/api/`, `/dashboard/`, and other non-indexable paths
- [ ] `sitemap.ts` covers all public pages with accurate `lastModified`

---

## Common mistakes and why they happen

| Mistake | Root cause | Fix |
|---|---|---|
| `'use client'` on a layout | Needed one interactive child, added it to the parent | Move `'use client'` to just that child component |
| `cookies()` in layout forces whole subtree to SSR | Auth check placed too high | Move auth to middleware or the specific page that needs it |
| Server Action defined inline in a client file | Convenience — but Next.js forbids it | Move to `actions/` with `'use server'` at file top, then import |
| Slow fetch blocks the whole page | No Suspense boundary | Wrap the slow component in `<Suspense fallback={...}>` |
| Pages stay unexpectedly dynamic | Stray `cookies()`, `headers()`, or `cache: 'no-store'` call | Audit with `next build` — dynamic pages show `λ` |
| Missing canonical causes duplicate indexing | `generateMetadata` skips `alternates` | Always include `alternates: { canonical: '...' }` |

---

## Caching deep-dive

For the full four-layer cache model (Request Memoization, Data Cache, Full Route Cache,
Router Cache), including `unstable_cache` for non-fetch data sources and CMS webhook
patterns, see `references/caching.md`.