# Deployment

AMMBER is deployed to GitHub Pages from the `dist` directory.

## Automatic deployment

- Pushing to `develop` runs the CI/CD workflow. After everything passes, it deploys with `npm run deploy`.
- Pushing to `main` runs the deployment workflow. It automatically builds the project and publishes it to GitHub Pages.

Access the deployed site here: [https://motivationalmodelling.github.io/mm-local-editor/](https://motivationalmodelling.github.io/mm-local-editor/).

# Manual deployment
Do not use this unless for some reason it needs to be published manually.

```bash
npm ci
npm run deploy
```

The `deploy` script builds the project first, then publishes `dist` to the `gh-pages` branch.