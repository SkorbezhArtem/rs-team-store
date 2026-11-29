# Team Project Interview — Submission (`SkorbezhArtem`)

## Team Members

- **Candidate:** Artem — [SkorbezhArtem](https://github.com/SkorbezhArtem)
- **Teammate:** Kirill — [KirillOlesik](https://github.com/KirillOlesik)

## About the Application

**КотоПёс** is a team pet store web application built with TypeScript, Vite, and Vitest without UI frameworks (vanilla DOM, HTML, and modular CSS).

Key features:

- **About page:** start page introducing the store, its features, and the team members with their contributions;
- **Catalog:** 16 demo products across 4 categories with search, pet/category/price-range filters, and sorting;
- **Product page:** item details, SKU, related products recommendation block, and not-found handling;
- **Cart:** quantity controls, `SALE10` promo code (10% discount without stacking), `localStorage` persistence, and two-step cart clearing confirmation.

## Personal Contributions (`SkorbezhArtem`)

- **Project setup & infrastructure:** initialized the repository with TypeScript, Vite, Vitest, ESLint, Prettier, GitHub Actions CI checks on PRs, GitHub Pages deployment, and initial GitHub Projects board setup.
- **Routing & assets:** implemented hash-based routing (`src/main.ts`) and the `asset()` helper (`src/utils/asset.ts`) so static assets work reliably under `base: '/rs-team-store/'`.
- **Cart logic & state:** built pure cart operations (`src/cart/cartActions.ts`), order summary & `SALE10` promo calculations (`src/cart/cart.ts`), reactive `cartStore` with subscriptions and `localStorage` persistence (`src/cart/cartStore.ts`), and unit tests.
- **Product page:** implemented product details view (`src/pages/product.ts`), related items logic (`src/catalog/related.ts`), and unknown-ID not-found handling.
- **Cart UI & styling polish:** refined the cart page (`src/pages/cart.ts`) with two-step clear confirmation and keyboard focus restoration, modularized CSS with shared design tokens (`src/styles/tokens.css`), and adapted the layout down to `360 px`.
- **Team workflow:** conducted mutual PR code reviews (including requested changes and approvals) and maintained the task board.

## Links

- **Live deployment:** [КотоПёс Live Demo](https://skorbezhartem.github.io/rs-team-store/)
- **Repository:** [GitHub Repository](https://github.com/SkorbezhArtem/rs-team-store)
- **Task board (GitHub Projects):** [GitHub Projects Board](https://github.com/users/SkorbezhArtem/projects/1)
- **Interview recording (as candidate):** [Interview Video](https://drive.google.com/file/d/1gfgH2LhaiMS0un4mIGmejuMiGoeXoRd1/view?usp=sharing)

## Video Timestamps

- `00:00` - Self-introduction & project overview
- `02:42` - Live demo (About, Catalog, Product page, Cart)
- `08:28` - Architecture & code organization
- `11:18` - Team workflow, GitHub Projects board & PR #40 code review
- `16:29` - Project Q&A
- `26:37` - Live coding (`calculateTotal` & unit tests) + wrap-up
