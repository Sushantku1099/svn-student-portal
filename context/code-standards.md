# Code standards

The app uses TypeScript with strict mode and the `@/` alias for `src/`. Use Node.js 24 and the npm lockfile for a reproducible install. Run `npm ci` and `npm run build`, then run `npm run type-check` against the generated Next.js route types. Smoke-check settings and public pages against a local MongoDB instance when changing server behavior.
