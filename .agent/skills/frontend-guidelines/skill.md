---
name: Frontend Technical Guidelines & Best Practices
description: Standardized directory structure and architectural patterns for the React/Next.js frontend to ensure maintainability and scalability.
---

# Technical Guidelines: Architecture & Best Practices

Welcome to the **Technical Guidelines** skill. This document defines the prescribed architectural folder structure and code maintainability standards for the Next.js frontend boilerplate. 

It is designed to be highly maintainable, predictable, and fully capable of supporting comprehensive application features.

## Central Philosophy
1. **Feature-Based Cohesion:** Overarching features should generally group their logic, components, and state together, rather than scattering them across global 'components', 'hooks', and 'utils' folders.
2. **Separation of Concerns:** Keep Presentational Components strictly separate from Container/Logic components.
3. **Frontend Only:** This application is strictly a client/frontend application consuming a separate Go backend API.

## Recommended Folder Structure (Next.js App Router)

```text
src/
├── app/                  # Next.js App Router root (Pages & API routes)
│   ├── (auth)/           # Route group for authentication pages
│   ├── (dashboard)/      # Route group for authenticated user views
│   │   ├── [feature]/    # e.g., users, products (protected by RBAC)
│   │   ├── layout.tsx    # Dashboard layout (contains Sidebar, Navbar, RBAC checks)
│   │   └── page.tsx      # Main dashboard - dynamically renders views based on user role
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Root page (e.g., Landing or redirect to login)
│
├── features/             # Feature-based modular logic (Heart of the app)
│   ├── users/            # Example: Users feature module
│   │   ├── components/   # Scope-specific UI components (e.g., UserCard.tsx)
│   │   ├── hooks/        # Scope-specific hooks (e.g., useUserData.ts)
│   │   ├── api/          # API call wrappers addressing the backend
│   │   ├── types/        # TypeScript definitions for the feature
│   │   └── utils/        # Helper functions specific to this feature
│   ├── products/         # Products module
│   ├── billing/          # Billing module
│   └── settings/         # Settings module
│
├── components/           # Generic, globally shared UI components
│   ├── ui/               # Base design system components (Buttons, Inputs, Modals)
│   ├── layouts/          # Reusable layouts (Sidebar, Header, PageContainer)
│   └── providers/        # Global context providers (Theme, AuthProvider)
│
├── lib/                  # Third-party library initializations & core utilities
│   ├── api-client.ts     # Configured Axios/Fetch client with interceptors
│   ├── constants.ts      # Global app constants
│   └── utils.ts          # Truly generic utility functions (e.g., date formatters)
│
├── hooks/                # Globally shared React hooks (e.g., useWindowSize)
├── store/                # Global State Management (Zustand, Redux, or Context)
├── types/                # Global TypeScript definitions (e.g., API response structures)
└── styles/               # Global CSS / Tailwind configurations
```

## Maintainability & Scalability Tactics

### 1. The `features` Directory Approach
Instead of polluting a global `components` folder, bundle everything that makes up a specific business domain (like `users` or `products`) into a single folder within `src/features/`.
- **Benefit:** When a developer works on "Billing", they only need to open the `src/features/billing` folder. Everything required is localized there.

#### Example: How `features/users` works together

Imagine we need to display a user profile on the dashboard. Instead of scattering logic everywhere, we keep it localized in `src/features/users`:

1. **`api/getUser.ts`**: Handles the Fetch/Axios call to the backend `GET /api/v1/users/:id`. Returns typed data.
2. **`types/index.ts`**: Defines the `UserProfile` TypeScript interface matching the backend response.
3. **`hooks/useUserProfile.ts`**: A custom React hook (perhaps wrapping React Query or SWR) that calls `getUser` and manages loading/error states.
4. **`components/UserCard.tsx`**: A pure UI component that accepts `UserProfile` as a prop and renders the data.
5. **`components/UserContainer.tsx`**: A "Smart" component that calls `useUserProfile()` and passes the resulting data down to the `<UserCard />`.

Finally, the main page at `src/app/(dashboard)/users/page.tsx` simply imports `<UserContainer />` from `src/features/users/components/UserContainer.tsx`. The page file itself remains incredibly clean.

### 2. API Communication Strategy
- **Centralized Client:** Use a centralized API client instance (e.g., Axios inside `lib/api-client.ts`) configured to handle JWT injections, refresh tokens, and global error handling.
- **Service Abstraction:** Never make raw `<fetch>` calls directly inside UI components. Abstract them into `features/[name]/api/` files.

### 3. Component Design
- **Dumb Components:** Components in `src/components/ui/` should be completely stateless and unaware of business logic. They accept props and emit events.
- **Smart Components:** Components inside the `app/` router or `features/[name]/components/` handle the data fetching, state management, and orchestrate the Dumb components.

### 4. Role-Based Access Control (RBAC) Management & Dynamic Content
- **Hide Roles from URLs:** Never expose the user's role in the path (e.g., avoid `/admin` or `/manager` paths). Use regular paths like `/dashboard` and dynamically render the appropriate UI view (Admin Dashboard, Standard Dashboard, etc.) based on the user's role stored in the application state.
- **Route Guards:** Implement a dedicated Higher Order Component (HOC) or route guard within the `app/(dashboard)/layout.tsx` that reads the user's role and redirects them if they access unauthorized feature paths.

## Instructions for the Agent
- When asked to create a new module (e.g., "Billing Dashboard"), immediately scaffold it within the `src/features/` directory following the established structure.
- Before modifying a shared component in `src/components/`, ensure the change won't negatively impact other features using it. If a change is highly specific, copy the component into the specific `features/` directory instead.
