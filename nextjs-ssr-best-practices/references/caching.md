# Next.js 16+ — Caching Deep Reference

## The four cache layers

Next.js 16 has four distinct cache layers that interact with each other. Understanding
all four prevents both stale data and unnecessary re-fetches.

### 1. Request Memoization (automatic, per-render)

Deduplicates identical `fetch()` calls within a single render tree. If `generateMetadata`
and the page component both call `getPost(slug)`, only one network request fires.

- **Scope:** Single server render pass
- **Invalidation:** Automatic — resets on every request
- **Action needed:** None. Works transparently.

### 2. Data Cache (persistent, server-side)

Stores `fetch()` response bodies on the server. Survives across requests and deployments
until explicitly invalidated or timed out.

```typescript
// Cached indefinitely (static pages)
const res = await fetch('https://api.example.com/config');

// Never cached — always fresh (dynamic SSR pages)
const res = await fetch('https://api.example.com/user', {
  cache: 'no-store',
});

// Time-based revalidation (ISR pages)
const res = await fetch('https://api.example.com/posts', {
  next: { revalidate: 3600 },
});

// Tag-based revalidation (on-demand purge via webhook)
const res = await fetch('https://api.example.com/posts/1', {
  next: { tags: ['post-1', 'posts'] },
});
```

**Invalidation functions (call from Server Actions or Route Handlers):**
```typescript
import { revalidateTag, revalidatePath } from 'next/cache';

revalidateTag('posts');            // purge all fetches tagged 'posts'
revalidatePath('/blog');           // purge full route cache for /blog
revalidatePath('/blog', 'layout'); // purge layout + all children
```

**For non-fetch data sources (Prisma, Redis, etc.), use `unstable_cache`:**
```typescript
import { unstable_cache } from 'next/cache';

const getCachedUser = unstable_cache(
  async (id: string) => prisma.user.findUnique({ where: { id } }),
  ['user'],                                   // cache key prefix
  { tags: ['user'], revalidate: 300 }
);
```

### 3. Full Route Cache (persistent, CDN-compatible)

Stores the rendered HTML and RSC payload for static/ISR routes. Only applies to pages
that show `○` or `◐` in `next build` output — dynamic pages (`λ`) are never stored here.

- **Invalidation:** Redeploy (always), `revalidatePath()` for ISR routes

### 4. Router Cache (browser session)

Client-side cache of prefetched page segments. Duration: 30s for dynamic routes,
5 minutes for static. Resets on full page reload.

```typescript
// Force-refresh from a client component without a full reload:
'use client';
import { useRouter } from 'next/navigation';
const router = useRouter();
router.refresh(); // re-fetches current page from server, keeps browser state
```

---

## Cache interaction matrix

| Action                          | Data Cache     | Full Route Cache | Router Cache     |
|---------------------------------|----------------|------------------|------------------|
| `revalidateTag()`               | ✓ Purged       | ✓ Purged         | Next navigation  |
| `revalidatePath()`              | ✓ Purged       | ✓ Purged         | Next navigation  |
| `router.refresh()`              | ✗ Unchanged    | ✗ Unchanged      | ✓ Purged         |
| Redeploy                        | ✓ Purged       | ✓ Purged         | ✗ User session   |
| `cache: 'no-store'` on fetch    | ✓ Bypassed     | N/A              | N/A              |

---

## CMS webhook → on-demand ISR invalidation

This is the most common production ISR pattern. When an editor publishes content in a
CMS, the CMS calls your revalidation endpoint, which purges only the affected pages.

**1. Tag your fetches:**
```typescript
const res = await fetch(`https://cms.example.com/posts/${slug}`, {
  next: { tags: [`post-${slug}`, 'posts'] },
});
```

**2. Create the revalidation endpoint:**
```typescript
// app/api/revalidate/route.ts
import { revalidateTag, revalidatePath } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  const { tag, path, secret } = await req.json();

  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  if (tag) revalidateTag(tag);
  if (path) revalidatePath(path);

  return NextResponse.json({ revalidated: true, timestamp: Date.now() });
}
```

**3. Configure the CMS webhook** to POST to `/api/revalidate` with your secret whenever
content changes. This way individual posts are invalidated without triggering a full
redeploy.

---

## Authenticated SSR — no caching needed

Accessing `cookies()` or `headers()` automatically opts the page out of caching.
You don't need `export const dynamic = 'force-dynamic'` — Next.js detects the signal.

```typescript
import { cookies } from 'next/headers';
import { getUser } from '@/lib/auth';

// This page is automatically SSR because it reads cookies
export default async function Dashboard() {
  const token = cookies().get('session')?.value;
  const user = await getUser(token);
  return <main>Welcome, {user.name}</main>;
}
```

If you want to be explicit (for clarity in large codebases):
```typescript
export const dynamic = 'force-dynamic'; // makes the intent obvious to readers
```