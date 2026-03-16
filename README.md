# 🏗️ MyProject Monorepo

Welcome to the **MyProject** monorepo, powered by [Nx](https://nx.dev) and [Angular](https://angular.io). This workspace is designed for high-scale development, separation of concerns, and maximum code reuse.

## 📂 Repository Structure

This monorepo follows the **Integrated Repo** pattern:

* **`apps/`**: Contains our deployable applications.
* `storefront`: Our customer-facing web application.
* `admin-panel`: Internal dashboard for management.


* **`libs/`**: The heart of the project. All business logic, UI components, and data services live here to be shared across apps.
* `shared/ui`: Reusable Angular components (buttons, cards, etc.).
* `shared/data-access`: Services and State Management.



---

## 🚀 Getting Started

### 1. Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed (v18+ recommended) and the Nx CLI globally:

```bash
npm install -g nx

```

### 2. Installation

```bash
npm install

```

---

## 🛠️ Development Workflow

Nx allows us to run commands from the root without navigating into subfolders.

### Serving Applications

To start a local development server:

```bash
# Serve the Storefront
nx serve storefront

# Serve the Admin Panel
nx serve admin-panel

```

### Building for Production

```bash
nx build storefront --prod

```

### Running Tests

We use Vitest/Jest for unit testing and Cypress for E2E.

```bash
# Test a specific app
nx test storefront

# Test everything that changed in your current branch
nx affected:test

```

---

## 📊 Dependency Graph

One of the most powerful features of this repo is the ability to visualize how apps and libraries interact. To see the graph, run:

```bash
nx graph

```

---

## 🤝 Contribution Guide

1. **Create a Lib, not a Folder:** If you are building a new feature, generate a library in `libs/` instead of adding code directly to `apps/`.
2. **Linting:** Always run `nx lint <project-name>` before pushing.
3. **Naming Convention:** Use kebab-case for project names (e.g., `user-profile-feature`).
