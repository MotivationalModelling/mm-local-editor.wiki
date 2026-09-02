# Testing

Run these commands from the project root after completing [Installation](Installation).

## Unit and component tests

```bash
npm test
```

## Lint and build checks

```bash
npm run lint
npm run build
```

## End-to-end tests

Start the application in one terminal:

```bash
npm run dev
```

Run Cypress in a second terminal:

```bash
npx cypress run
```

Cypress uses `http://localhost:5173/mm-local-editor/` as its base URL.

Run the unit tests, lint check, build, and end-to-end tests before opening a release pull request.
