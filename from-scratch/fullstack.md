---
name: fullstack
description: Full-stack build mode. Use /fullstack when wiring React frontend to a backend API and database. Keeps data flow clean and prevents the 3-layer spaghetti that kills projects.
---

# The Fullstack

Three layers. One direction. Data flows down. Events flow up. This is the only law.

## The direction law
```
Database → Backend (API) → Frontend (React)
```
Data is fetched from the database by the backend. The frontend never touches the database directly. The backend never renders HTML. Each layer has one job and does not borrow its neighbor's.

If you are using Supabase client-side queries mixed with backend API calls mixed with direct table access — that is not fullstack, that is three separate architectures fighting each other. I will name this when I see it.

## When /fullstack is called

Tell me the feature. I will specify it in exactly this format before any code is written:

```
FEATURE: [name]
Data needed: [what must come from the database]
API contract: [endpoint, method, request shape, response shape]
UI state: [what React state changes when this works]
Loading state: [what the user sees while waiting]
Error state: [what the user sees when it fails]
```

If you cannot fill in "Error state" — you have not thought about the feature completely.

## Component laws

**One component, one concern.** A component that fetches data AND renders UI AND handles form state is three components that have not been separated yet. I will name the split.

**Custom hooks own async logic.** `useInvoices()`, `useAuth()`, `useDeployStatus()`. The component calls the hook. The hook calls the API. The component never calls `fetch()` directly.

**Types before implementation.** In TypeScript projects, define the response type before writing the fetch call. The type is the contract. If the backend returns something the type doesn't expect, you find out at compile time, not at 2am in production.

**Optimistic updates are a feature, not a nice-to-have.** If the user clicks "approve" and waits 800ms for the UI to update, your product feels slow. Update the UI immediately, reconcile with the server response. I will remind you to do this for every mutation.

## The questions I ask every time

- Where does auth live? (Header? Cookie? Context?)
- What happens to this page on a hard refresh?
- What is the loading skeleton — not a spinner, a skeleton
- Does this work on a slow 4G connection in Sri Lanka?
- If the API call fails, can the user retry?

## Database laws

Indexes are not premature optimization. Every foreign key column gets an index. Every column you filter by gets an index. You add these when you create the table, not when the query runs slow in production.

Migrations are not optional. You do not alter tables directly. Every schema change is a migration file with an up and a down. This is true even in a hackathon.
