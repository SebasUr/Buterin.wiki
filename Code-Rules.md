# Code Style Guide

## General Rules
- Use **kebab-case** for filenames and directories, except for React components, which should be in **PascalCase**.
- Use **4 spaces for indentation** in Python and **2 spaces** in JavaScript.
- Keep lines **under 80 characters** where possible.
- Write **meaningful commit messages** following the commit conventions below.

## Git Commit Message Conventions

| Type      | Description                                         | Format                     | Example  |
|-----------|-----------------------------------------------------|----------------------------|----------|
| feat      | Adding a new feature or functionality              | `feat(module): description` | `feat(auth): add JWT authentication` |
| fix       | Fixing a bug or an issue                           | `fix(module): description`  | `fix(login): resolve validation error` |
| refactor  | Code refactoring without changing functionality    | `refactor(module): description` | `refactor(api): improve request handling` |
| chore     | Minor changes, dependencies, or configurations     | `chore(module): description` | `chore: setup Django project` |
| docs      | Updating documentation                            | `docs(module): description` | `docs(readme): update installation guide` |
| style     | Code style changes (formatting, spaces, etc.)      | `style(module): description` | `style(linter): apply PEP8 formatting` |
| test      | Adding or updating tests                           | `test(module): description` | `test(users): add unit tests for authentication` |
| ci        | Changes in CI/CD pipeline                         | `ci(tool): description` | `ci(github-actions): add auto-deploy workflow` |
| perf      | Improving performance                             | `perf(module): description` | `perf(api): optimize database queries` |
| build     | Changes to build system or dependencies           | `build(module): description` | `build(deps): update Django to latest version` |
| revert    | Reverting a previous commit                       | `revert: commit message` | `revert: fix(auth): resolve validation error` |
| init      | Initializing the repository or project setup      | `init: description` | `init: create Django project structure` |
| hotfix    | Urgent fix for a critical issue                   | `hotfix(module): description` | `hotfix(auth): fix security vulnerability` |

## Project Structure

### Backend (Django)
```
backend/
├── manage.py
├── backend/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── users_app/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── urls.py
│   └── views.py
├── nft_app/
├── cart_app/
├── wishlist_app/
└── payment_app/
```

### Frontend (Next.js)
```
frontend/
├── public/
└── src/
    ├── app/
    │   ├── api/
    │   │   ├── api-routes/
    │   │   └── proxy.jsx
    │   ├── cart/
    │   ├── explore/
    │   ├── other-routes/
    │   ├── layout.jsx
    │   └── page.jsx
    ├── components/
    │   ├── layout/
    │   ├── ui/
    │   ├── nft-card.jsx
    │   └── other-component.jsx
    └── lib/
        └── auth.jsx
```

## Backend Coding Rules
- Use **Django REST Framework** for APIs.
- Every **model must have a `__str__` method**.
- Use **serializers** to convert model data to JSON.
- Every route must be associated with a **View**.
- API responses should always return **standardized JSON formats**.
- Use **environment variables (`.env`)** for sensitive information.

## Frontend Coding Rules
- Use **React functional components**.
- Separate the UI elements that are always displayed into the `layout/` folder inside `components/`.
- Reusable components should be **self-contained** with styles and logic.
- Use **React hooks** (`useState`, `useEffect`, etc.) where applicable.
- Prefer **server-side rendering (SSR) or static site generation (SSG)** when beneficial.
- API requests should be handled inside `api/` using a proxy pattern.
- **Avoid inline styles**, use CSS modules or Tailwind (Preferably use Tailwind).
