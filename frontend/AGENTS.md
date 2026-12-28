# Vue frontend

Run npm commands in `frontend/`. Use `npm ci` after checkout or lockfile changes. The `@` import alias points to `src/`.

## Develop a page

- Start the Go backend from the repository root. Set `frontend_url` under `[auth]` to `"http://localhost:5173/#/"` for Vite and run `npm run dev`. Use `localhost` consistently for cookies. Vite proxies `/api`, `/auth` and `/website` to port 2005. The OAuth callback stays on the backend.
- Follow the existing Vue single-file components with `<script setup lang="ts">`. Add page views in `src/views/`, lazy routes in `src/router/index.ts` and navigation links in `src/components/SidebarContent.vue`. The app uses hash routing and checks sessions by default.
- Shared layout lives in `src/components/AppShell.vue` and global styles in `src/assets/main.css`. Check navigation with the sidebar expanded, collapsed and on mobile when changing the shell.

## Work with the API

- Use `apiFetch` from `src/lib/auth.ts` for private requests. It adds the CSRF header for writes and handles expired sessions. Reuse `ordersRequest` and `websiteRequest` in their respective modules. Keep role-dependent controls aligned with server permissions.
- Preserve the current `version` on edits. A conflict should let the user reload the latest data. Avoid silently overwriting another user's changes.
- Use `src/lib/orderPrices.ts` for EUR input and display. Unit prices support five EUR decimal places. For example, €0.00001 is `0.001` in `unitPriceCents`.
- Website entries carry both `de` and `en` values. Keep raw HTML and inline Markdown images disabled in `src/lib/website.ts`. Use the image and gallery blocks for managed images.

## Check changes

```sh
npx eslint .
npx oxlint .
npm test
npm run build
```

The lint commands above check without fixing. `npm run lint` and `npm run format` rewrite files. The build runs Vue type-checking and Vite together. Node runs `src/lib/__tests__/*.test.ts` directly, so use relative imports with explicit `.ts` extensions for those tests. For UI changes, exercise the affected view in the browser as well.
