# Airlux frontend

Angular web application for Airlux in the Trivon organization.

## Stack

- Angular 22 and TypeScript 6.0
- Tailwind CSS 4, Spartan 1.9, and the [shared CSS-variable theme](src/app/core/styling/README.md)
- Firebase Web SDK for Google sign-in and SMS verification

## Development

Use Node.js 24.22.3 from `.nvmrc` and npm 11.21.2 from `package.json`.

```sh
npm ci
npm start
```

The development server runs on port 4200 and proxies `/api` to `http://localhost:5000`. Use `dev` for integration and `main` for releases.

## Checks and deployment

The frontend workflow on `dev` builds the application, runs Jasmine and Karma tests, and runs Playwright browser checks. The browser checks use synthetic API fixtures.

```sh
npm run build
npm test -- --watch=false --browsers=ChromeHeadless
npx playwright install chromium
npm run test:browser
```

The Vercel configuration runs `npm run build:deploy` and serves `dist/frontend/browser`. Set `AIRLUX_API_URL` to the HTTPS backend base URL ending in `/api`. The build uses this value for the public frontend configuration.

## UI status

The dispatch and logistics screens use Spartan buttons, inputs, badges, and dialogs. The inventory shell provides responsive mobile navigation.

[Desktop preview](docs/assets/dispatch-desktop.png) · [Dialog preview](docs/assets/dispatch-dialog.png) · [Mobile preview](docs/assets/dispatch-mobile.png)
