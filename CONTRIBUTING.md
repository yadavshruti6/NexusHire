## Contributing to NexusHire

Thank you for your interest in contributing to NexusHire — a recruiter-grade recruitment operations platform.

This document explains how to contribute in ways that are helpful, efficient, and aligned with the project's goals.

Getting started

- Fork the repository and create a feature branch from `main`:

```bash
git checkout -b feat/my-change
```

- Keep changes focused and incremental. One PR should address a single feature, bugfix, or documentation improvement.

Code style and quality

- NexusHire uses TypeScript, Tailwind CSS and follows a component-driven approach.
- Run the linter and TypeScript check locally before opening a PR:

```bash
npm run lint
npm run build
```

- Write clear commit messages and a descriptive PR title and description. Link any relevant issue.

Testing and validation

- There are no automated unit tests in this repo yet; confirm visual and functional behavior by running the dev server:

```bash
npm install
npm run dev
```

- Verify that pages build and render correctly with `npm run build`.

Pull request process

- Open a pull request against `main`.
- The PR should include a short summary of changes, screenshots if applicable, and any migration notes.
- PRs will be reviewed for code quality, design consistency, and recruiter-facing clarity.

Security

- Do not commit secrets, API keys, or credentials. Use environment variables for sensitive values.

Code of conduct

Be respectful and collaborative. This repository aims to maintain a professional and inclusive environment.

Thank you — contributions that improve clarity for recruiters and engineers are especially welcome.
