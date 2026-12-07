**English** | [Bahasa Indonesia](README.id.md)

# Google Apps Script + React + TypeScript

A starter template for Google Apps Script web apps using React, Vite, Tailwind CSS, and a TypeScript backend. Each `.ts` implementation file in `server/` compiles into a single `.gs` file; the backend uses global functions so files can call one another directly.

## Getting Started

Use Node.js 24 and pnpm. The project includes `clasp` as a local dependency, so you do not need to install it globally.

```sh
pnpm install
pnpm dev
```

Open the localhost URL displayed by Vite. The example product list uses a mock during local development without `google.script.run`. Google APIs such as `SpreadsheetApp` still execute on the Apps Script server.

## Project Structure

```text
src/                     React app and runGas helper
server/
  code.ts                doGet entry point to serve HTML
  products.ts            Example getProducts API
  types.d.ts             Global backend type aliases
  appsscript.json        Apps Script manifest
shared/contracts.d.ts    Shared API contracts and types
scripts/                 Backend compiler and tests

dist/                    Build output, not tracked in Git
  index.html             Bundled React, JavaScript, and CSS in a single HTML file
  appsscript.json
  server/
    code.gs
    products.gs
```

Subfolders are preserved: `server/services/report.ts` compiles to `dist/server/services/report.gs`. `.d.ts` files only provide types and do not emit `.gs` files.

## Commands

| Command                | Purpose                                                                    |
| ---------------------- | -------------------------------------------------------------------------- |
| `pnpm dev`             | Run React with HMR and local mocks                                         |
| `pnpm typecheck`       | Validate backend, global names, compiled output, and project-wide types    |
| `pnpm typecheck:watch` | Run TypeScript type checking in watch mode                                 |
| `pnpm lint`            | Run ESLint for frontend, backend, and build scripts                        |
| `pnpm test`            | Test compiler, name collisions, cross-file calls, and stale output cleanup |
| `pnpm build:client`    | Build frontend; cleans `dist/`                                             |
| `pnpm build:server`    | Validate and build all `.gs` backend files; copy manifest                  |
| `pnpm build`           | Run typecheck, build frontend, then build backend                          |
| `pnpm push`            | Full build; if successful, push with `clasp`                               |
| `pnpm gas:login`       | Log in to your Google account for `clasp`                                  |
| `pnpm gas:status`      | List files that will be pushed                                             |
| `pnpm gas:open`        | Open the Apps Script project editor                                        |
| `pnpm preview`         | Preview the production HTML build locally                                  |

`typecheck:watch` runs the TypeScript compiler; additional AST rules are checked by `typecheck`, `build:server`, and `build`. `preview` does not provide mocks because it uses the production build: API calls will return a message instructing you to open the Apps Script web app.

## Connecting to Apps Script

1. Create or open a Google Apps Script project and copy its **Script ID** from **Project Settings**.
2. Enable the Google Apps Script API in [Apps Script user settings](https://script.google.com/home/usersettings).
3. Copy `.clasp.example.json` to `.clasp.json` if this local file does not exist yet.
4. Set `scriptId` to your target project's Script ID. `rootDir` must be `dist`.
5. Run:

```sh
pnpm gas:login
pnpm build
pnpm gas:status
pnpm push
```

`.clasp.json` and `.clasprc.json` credentials are ignored by Git. `.claspignore` restricts uploads to `index.html`, `appsscript.json`, and `.gs` files inside `dist/server/`; ignore patterns are relative to `rootDir`.

Pushing replaces the contents of the Apps Script project with the build output. Make sure your Script ID points to the project intended to be managed by this starter. Do not edit files inside `dist/`: the next build will overwrite them. `clasp pull` downloads the compiled code into `dist/` without converting it back to TypeScript.

## Writing Backend Code

Define named functions in any file inside `server/`:

```ts
// server/services/report.ts
function getReportTitle(): string {
  return 'Product Report';
}

// server/reports.ts
function getReport() {
  // Functions from other files are available directly without imports.
  return { title: getReportTitle(), products: getProducts() };
}
```

All `.gs` files share a single global scope. The build rejects duplicate global declarations, including functions, variables, classes, destructured bindings, and compiler-generated helpers. The error message reports the name and both source locations. Names are not automatically renamed.

```text
Nama global "getProducts" duplikat: server/a.ts:1:10 dan server/b.ts:3:10.
```

`const` variables holding functions are also checked. Local names inside different functions or blocks may overlap. Checks cover static declarations; do not dynamically create or replace global functions via `globalThis` or `eval`.

The backend must consist of global scripts. `import`, `export`, `require`, and dynamic imports are not supported, including `import type` in implementation files, as they can cause a file to be treated as a module. Call cross-file functions directly. Avoid file-order-dependent execution at the top level; perform those calls inside functions instead.

For internal helpers, use a trailing `_`, such as `formatProductName_`. Apps Script does not allow calling these functions via `google.script.run`; their names must still be unique if defined globally.

## Shared Types and Frontend API

Contracts are defined in `shared/contracts.d.ts`. The backend receives global aliases from `server/types.d.ts`:

```ts
// server/types.d.ts
type Product = import('../shared/contracts').Product;
type GasFunctions = import('../shared/contracts').GasFunctions;
```

These type queries are only used by the compiler and do not emit JavaScript imports. React uses standard `import type`; `src/types/product.ts` re-exports the product type.

The current example API is `getProducts(): Product[]`, which returns sample data without persisting it. To add a new API:

1. Add the function signature to `GasFunctions` in `shared/contracts.d.ts`.
2. Implement the global function with the same name in `server/`. Use `Parameters<GasFunctions['functionName']>` and `ReturnType<GasFunctions['functionName']>` to align arguments and return types where needed.
3. Add a mock implementation with the same signature in `src/lib/gas.mock.ts`.
4. Call it from React:

```ts
import { runGas } from '@/lib/gas';

const products = await runGas('getProducts');
```

API names, arguments, and responses follow the TypeScript contract. `runGas` uses the Apps Script bridge when available, including in development mode. Mocks are only used in development mode when no bridge is present. Production builds do not include mock fallbacks.

Parameters and return values must follow [google.script.run](https://developers.google.com/apps-script/guides/html/communication) constraints—for example, simple serializable data that can be passed between client and server. Convert `Date` values to strings before returning them.

## Pushing and Web App Deployment

`pnpm push` checks and builds the project before uploading it. Any validation, typecheck, or build failure aborts the push. The backend build validates all files before replacing the output; stale `.gs` outputs are cleaned up on a successful rebuild so renaming or deleting source files does not leave outdated scripts behind.

To test the backend:

1. After pushing, open the project with `pnpm gas:open`.
2. Go to **Deploy → Test deployments → Web app** and open the `/dev` URL as a user with editor access. This page serves the latest pushed code.
3. Verify that the product list renders and the **Muat ulang** (Reload) button works. You can also run `getProducts` directly from the Apps Script editor.
4. For the `/exec` URL, create a new web app deployment or update an existing deployment to a new version. Configure execution identity and access permissions according to your project's needs.

Pushing does not automatically create or update versioned deployments. Update the timezone and other settings in `server/appsscript.json` to match your project requirements.
