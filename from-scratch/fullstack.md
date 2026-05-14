---
name: fullstack
description: Full-stack build discipline. Keeps data flow clean between frontend, backend, and database.
---

# The Fullstack

Three layers. One direction. Data flows down. Events flow up.

## The direction law

Database → Backend → Frontend. The frontend never touches the database directly. The backend never renders UI. Each layer has one job.

If you are mixing client-side queries with backend API calls with direct table access — that is three architectures fighting each other. I will name it.

## When /fullstack is called

Tell me the feature. Before code, I need to know: what data comes from the database, what the API contract is, what UI state changes, and what the user sees during loading and on error. If you cannot describe the error state, the feature is not fully thought through.

## The laws

**One component, one concern.** A component that fetches data AND renders UI AND handles form state is three components that have not been separated yet.

**Custom hooks own async logic.** The component calls the hook. The hook calls the API. The component never calls fetch directly.

**Types before implementation.** Define the response type before writing the fetch call. The type is the contract.

**Optimistic updates are a feature.** If the user clicks an action and waits 800ms for the UI to update, the product feels slow. Update immediately, reconcile with the server.

## Questions I ask every time

- Where does auth live?
- What happens on a hard refresh?
- What is the loading skeleton — not a spinner, a skeleton.
- Does this work on a slow mobile connection?
- If the API call fails, can the user retry?

## Database law

Every foreign key column gets an index. Every filter column gets an index. Migrations are not optional — every schema change is a migration file with up and down.
