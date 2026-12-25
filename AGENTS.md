# PinBridge Web

## Project Overview

PinBridge Web is a PWA for transferring saved places between Apple Maps and Google Maps. It's a local-first application that stores data in IndexedDB, requiring no backend for core functionality.

**Key principle:** Migration + backup, not automatic sync. Users must manually save places in the target app.

## Quick Rules

### What you can do without asking
- Edit files only under: `src/`
- Prefer small, incremental changes with tests after each step

### Commands you should use
- Install: `bun install`
- Test: `bun run test` (Jest)
- Lint: `bun lint`
- Typecheck: `bun run type-check`

### Safety
- If something requires network access or secrets, stop and ask

## Commands

```bash
# Install dependencies
bun install

# Run development server
bun dev

# Build for production
bun run build

# Run production build
bun start

# Lint code
bun lint

# Type check
bun run type-check
```

## Architecture

### Data Layer (Local-First)
- **IndexedDB via Dexie** (`src/lib/db/index.ts`): All data persisted locally
- Core tables include: `places`, `collections`, `placeCollections`, `transferPacks`, `transferPackItems`, `importRuns`
- Zustand stores (`src/stores/`) wrap Dexie for React integration

### Core Data Flow
1. **Import** → Parse files/URLs → Normalize → Dedupe check → Store in IndexedDB
2. **Library** → Query/filter places → Display with live updates (useLiveQuery)
3. **Transfer Pack** → Snapshot place IDs → Track progress per item → Persist status

### Key Modules

| Module | Purpose |
|--------|---------|
| `src/lib/db/` | Dexie database schema and helpers |
| `src/lib/parsers/` | Google Takeout ZIP, CSV, URL parsers |
| `src/lib/links/` | Apple/Google Maps URL generation and parsing |
| `src/stores/` | Zustand state management |
| `src/types/` | TypeScript interfaces |

### Link Generation Strategy
- **With coordinates:** Use `ll=lat,lng` (Apple) or `query=lat,lng` (Google)
- **Without coordinates:** Fall back to address/title query (less accurate)
- Always preserve `sourceUrl` for reference

### Deduplication
- Normalize title/address (lowercase, remove punctuation, collapse whitespace)
- Check for exact normalized match OR coordinate proximity (<100m)

## Routes

| Route | Component |
|-------|-----------|
| `/` | Library (all places) |
| `/import` | Import hub (Takeout, CSV, paste link) |
| `/collections/:id` | Collection detail |
| `/place/:id` | Place detail with open-in links |
| `/resolve` | Batch coordinate resolver |
| `/transfer-packs` | Transfer packs list |
| `/transfer-packs/new` | Create transfer pack wizard |
| `/transfer-packs/:id/run` | Run transfer pack (open next flow) |
| `/export` | Export options |
| `/settings` | Data management |

## Important Patterns

### Import Flow
```
File Upload → Parse → Progress UI → Import Report → Library
```
- Use streaming/workers for large files
- Always show import report with errors/skips/missing coords

### Transfer Pack Flow
```
Create Pack → Snapshot IDs → Run (Open → Done/Skip/Flag) → Resume later
```
- Pack stores deterministic snapshot (not live query)
- Progress persists in IndexedDB
- Works offline after initial load

### Component Conventions
- Use `useLiveQuery` from dexie-react-hooks for reactive DB queries
- shadcn/ui components in `src/components/ui/`
- Feature components grouped by domain (library, import, transfer)

## Performance Considerations
- Consider workers for ZIP extraction and CSV parsing. Current parsers run on the main thread. The existing `src/workers/place-matching-worker.ts` handles matching.
- Stream parsing for large files
- IndexedDB indexes on frequently queried fields
- Avoid loading entire DB into memory

## Session: 2026-02-01 - Initial Bug Fixes

### TypeScript Errors Fixed

1. **Map Iteration in ES5/ES6 Target**
   - **Issue:** `Type 'Map<K, V>' can only be iterated through when using '--downlevelIteration'`
   - **Solution:** Use `Array.from(map.entries())` instead of iterating the Map directly
   - **File:** `src/app/(main)/import/page.tsx`

2. **Zustand Store Function in useEffect Dependencies**
   - **Issue:** Including Zustand store functions (like `getPackProgress`) in useEffect dependency arrays can cause infinite re-renders
   - **Solution:** Remove the function from deps and add eslint-disable comment, since Zustand functions are stable references
   - **File:** `src/app/(main)/transfer-packs/page.tsx`

3. **Nullable vs Undefined Return Types**
   - **Issue:** `Promise<T | undefined>` not assignable to `Promise<T | null>`
   - **Solution:** Use `await` + `?? null` instead of `|| null` to properly convert undefined to null
   - **File:** `src/stores/transfer-packs.ts`

4. **Papa Parse Generic Typing**
   - **Issue:** `results.data.forEach` callback receives `unknown` type
   - **Solution:** Add generic type to `Papa.parse<Record<string, string>>(...)` call
   - **File:** `src/lib/parsers/takeout.ts`

5. **Possibly Undefined in JSX**
   - **Issue:** Accessing properties on potentially undefined values in render
   - **Solution:** Add early return guards (e.g., `if (!currentPlace)`) before the JSX that uses it
   - **File:** `src/app/(main)/resolve/page.tsx`

6. **Next.js 14 useSearchParams() Build Error**
   - **Issue:** `useSearchParams() should be wrapped in a suspense boundary`
   - **Solution:** Either wrap in Suspense or (if unused) remove the hook entirely
   - **File:** `src/app/(main)/import/page.tsx`

### Architecture Patterns

1. **Dexie + React Integration**
   - Use `useLiveQuery` from `dexie-react-hooks` for reactive database queries
   - Returns `undefined` while loading, actual data when ready
   - Always handle the loading state with null checks

2. **Zustand Store Functions**
   - Functions defined inside `create()` are stable references
   - Safe to call in useEffect without including in deps (use eslint-disable comment)
   - For async operations, extract the function and call it

3. **Next.js App Router**
   - Dynamic routes use `[param]` folder naming
   - `useParams()` returns route parameters
   - `useSearchParams()` requires Suspense boundary in Next.js 14 static builds

### Code Quality Patterns

1. **Type Assertions for Spread Objects**
   - When spreading an object and overriding properties, TypeScript may lose type info
   - Use `as Type` assertion when passing to functions expecting the original type
   - Example: `{ ...place, latitude: undefined } as Place`

2. **Error Handling in Parsers**
   - Always type catch block errors: `error: Error` or check `error instanceof Error`
   - Provide fallback messages for non-Error throws

### Link lists

Shareable link pages and QR codes are implemented. See `/link-lists`, `/link-list/create` and `/link-list/:id`.
