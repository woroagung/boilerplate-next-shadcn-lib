# Next.js Agentic Boilerplate

Welcome to the **Next.js Agentic Boilerplate**. This is a scalable, feature-based frontend template designed to be built and maintained by Agentic AI.

This repository **only contains the frontend application**. The backend API is designed to be built separately (e.g., using Go).

## 🚀 Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) (App Router)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **UI Components**: [Shadcn UI](https://ui.shadcn.com/)
- **Forms & Validation**: `react-hook-form` + `zod`
- **Data Tables**: `@tanstack/react-table`
- **Date Handling**: `date-fns`
- **Internationalization**: `next-intl`
- **Charts**: `recharts`
- **Notifications**: `sonner`

---

## 🤖 Agentic AI Integrations

This project is optimized for an Agentic AI workflow. To ensure strict adherence to architecture and design decisions without constant prompt iteration, the project ships with `.agent/skills/`.

These **skills** guide the AI (and any new developers) on how to properly contribute to the codebase. If you are updating architecture, **update the agent skills first**.

### Available Skills Directory:
1. **Project Introduction**
   - Contains the core mission of the project, defining high-level features and rules.
   - Establishes the rule that this is a frontend-only repository.
   
2. **Frontend Technical Guidelines**
   - Outlines the directory structure, strictly adopting a `src/features/` domain-driven modular approach over a monolithic `components/` folder.
   - Enforces clean routing by hiding role paths (e.g., dynamically rendering UI in `/dashboard`).
   
3. **UI & Library Stack**
   - Mandates the use of Shadcn UI as the base design component foundation.
   - Enforces specific utility choices like `react-hook-form`, `zod`, `clsx`, and `tailwind-merge` (`cn()`) to maintain a consistent tech stack.

## 📁 Getting Started

### Prerequisites
- Node.js (v20+)
- npm / pnpm / yarn

### Installation
```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.
