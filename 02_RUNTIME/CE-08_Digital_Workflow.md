# CE-DOC-06: DIGITAL WORKFLOW
**Domain:** Thapelo (Architect)

## 1.0 The Stack (Digital Brutalism)
*   **Frontend:** Astro (Zero-JS default).
*   **Styling:** Tailwind CSS (Utility classes).
*   **Backend:** Supabase (PostgreSQL + RLS Security).
*   **Scripting:** Python (Data processing).

## 2.0 Code Standards
*   **Clean Architecture:** Separation of Content (Data) from Presentation (UI).
*   **Self-Documenting:** README files must exist for every repo.
*   **Commit Messages:** Use conventional commits (`feat:`, `fix:`, `chore:`).

## 3.0 Deployment
*   **Vercel:** For frontend hosting.
*   **GitHub:** For version control.
*   **Automated Pipelines:** CI/CD must be set up to deploy on push to `main`.