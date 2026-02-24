---
name: Frontend UI & Library Stack Guidelines
description: Best practices for using the approved UI component library (Shadcn UI) and the core package ecosystem for forms, tables, and styling.
---

# UI & Core Library Guidelines

Welcome to the **UI & Library Stack** skill. This document defines the exact suite of frontend libraries approved for the Advanced HR Application and the standardized ways they should be used together.

## The Core Stack

### 1. The Design System: Shadcn UI
We strictly use **Shadcn UI** for our base component library.
- **Why:** It provides accessible, customizable components where we own the code (via copy-paste methodology rather than npm installs of black-boxed components).
- **Styling Utility:** All Shadcn components use **Tailwind CSS**.
- **Class Merging:** Always use the `cn()` utility (which combines `clsx` and `tailwind-merge`) when conditionally merging Tailwind classes to prevent style conflicts.

### 2. Forms & Validation
- **Form State:** `react-hook-form` is the mandatory library for handling form state, validation, and submission. Avoid using uncontrolled inputs or basic React state for complex forms.
- **Schema Validation:** `zod` is the exclusive library for defining validation schemas.
- **Integration:** Always pass the Zod schema to `react-hook-form` using the `@hookform/resolvers/zod` package.

### 3. Data Presentation & Tables
- **Tables:** We use `@tanstack/react-table` for highly interactive, complex data grids (like the Employee List or Leave Request approvals).
- **Styling the Table:** The TanStack table is headless. We will strictly use the **Shadcn UI style** wrappers to render the physical `<table>`, `<thead>`, and `<tbody>` elements.
- **Select Dropdowns:** Use `react-select` for complex asynchronous or multi-select dropdowns, heavily styled to match the Shadcn UI aesthetic using the `unstyled` prop or custom components.

### 4. Notifications & Feedback
- **Toasts:** Use `sonner` for all non-blocking user notifications (success, error, warning). Utilize the Shadcn UI wrapper/style for Sonner to ensure it matches the application's aesthetic perfectly.

### 5. Internationalization & Dates
- **Dates:** `date-fns` is the chosen library for parsing, validating, manipulating, and formatting dates (critical for Attendance and Leave modules). Avoid `moment.js`.
- **i18n:** We use `next-intl` for all internationalization and localization needs. Always wrap hardcoded strings in translation functions (e.g., `t('leave_request')`) even if the app starts as single-language.

### 6. Data Visualization & Logging
- **Charts:** Use `recharts` for rendering all dashboard analytics and reports.
- **Logging:** Use `loglevel` for structured console logging. Do not use raw `console.log()` in production components. Configure `loglevel` to silence debug messages in production environments.

## Instructions for the Agent
1. **Forms:** Whenever asked to build a form (e.g., "Create a Leave Request form"), immediately set up a `zod` schema and bind it to a `react-hook-form` instance. Wrap the inputs in Shadcn UI `<Form />` components.
2. **Components:** Never `npm install` generic UI libraries like Material UI or Ant Design. If a basic component is missing, generate it using the Shadcn CLI or build it using Tailwind + Radix UI primitives.
3. **Styling:** Whenever you add a dynamic class based on state, you *must* wrap the className string in the `cn()` utility function.
