# Team Project Interview — Submission (`KirillOlesik`)

## Team Members

- **Candidate:** Kirill — [KirillOlesik](https://github.com/KirillOlesik)
- **Teammate:** Artem — [SkorbezhArtem](https://github.com/SkorbezhArtem)

## About the Application

**КотоПёс** is a team pet store web application built with TypeScript, Vite, and Vitest without UI frameworks (vanilla DOM, HTML, and modular CSS).

Key features:

- **About page:** start page introducing the store, its features, and the team members with their contributions;
- **Catalog:** 16 demo products across 4 categories with search, pet/category/price-range filters, and sorting;
- **Product page:** item details, SKU, related products recommendation block, and not-found handling;
- **Cart:** quantity controls, `SALE10` promo code (10% discount without stacking), `localStorage` persistence, and two-step cart clearing confirmation.

## Personal Contributions (`KirillOlesik`)

- **Data & Types:** Defined the core `Product` and `CartItem` types (`src/types.ts`), created the mock data array of 16 products across 4 categories (`src/data/products.ts`), and implemented the async API service for fetching products (`src/api/products.ts`).
- **Filtering Logic & Tests:** Developed the complex pure function `filterProducts` (`src/catalog/filter.ts`) covering search, category, animal filtering (using arrays), price ranges, and sorting. Wrote comprehensive unit tests (`src/catalog/filter.test.ts`) covering edge cases and immutability.
- **Catalog UI:** Built the catalog page (`src/pages/catalog.ts`) and the reusable product card component (`src/components/productCard.ts`). Integrated UI controls (search, selects, buttons) with the filtering logic.
- **About Page:** Designed and implemented the About page UI (`src/pages/about.ts`), including store description, feature cards with custom SVG icons, and team member cards with GitHub avatars and contribution details.
- **Documentation:** Wrote the project READMEs and kept personal interview notes (`KirillOlesik.md`).
- **Team workflow:** Conducted mutual PR code reviews (reviewed cart logic, related products) and resolved complex merge conflicts during rebases.

## Links

- **Live deployment:** [КотоПёс Live Demo](https://skorbezhartem.github.io/rs-team-store/)
- **Repository:** [GitHub Repository](https://github.com/SkorbezhArtem/rs-team-store)
- **Task board (GitHub Projects):** [GitHub Projects Board](https://github.com/users/SkorbezhArtem/projects/1)
- **Interview recording (as candidate):** _[https://drive.google.com/file/d/1pnh9HuCSlxlMiCFKcl_ypxFcg9E7EN9R/view?usp=sharing]_
