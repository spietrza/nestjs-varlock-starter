# nestjs-varlock-starter

Minimal NestJS 12 starter that uses [Varlock](https://varlock.dev) instead of `.env` files. Secrets come from a 1Password vault, and `.env.schema` validates every variable before the app boots.

Varlock is [joining Cloudflare](https://blog.cloudflare.com/varlock-joins-cloudflare) (announced December 2, 2026). The project stays MIT licensed and vendor neutral, so the 1Password setup here keeps working.

## Why

- Cursor, GitHub Copilot, and Claude Code read every file in your working directory, and that includes `.env`.
- With plain `process.env`, a missing or malformed variable only crashes the first request that needs it. Varlock checks the whole schema at startup.
- Rotating a secret by hand means SSH access and editing files on every server. Varlock fetches from 1Password on boot, so rotation is a vault update.

## Requirements

- Node.js 22.22.3+, 24.15+, or 26+ (the floor the NestJS 12 CLI sets)
- [1Password CLI](https://developer.1password.com/docs/cli/get-started/) with the desktop app integration turned on, for local development

## Setup

1. Install 1Password CLI:
   ```bash
   brew install --cask 1password-cli
   ```

2. Clone and install:
   ```bash
   git clone https://github.com/spietrza/nestjs-varlock-starter
   cd nestjs-varlock-starter
   npm install
   ```

3. Sign in to 1Password:
   ```bash
   op signin
   ```

4. Copy the example schema and update the vault paths:
   ```bash
   cp .env.schema.example .env.schema
   # replace YourVaultName with your actual vault name and item paths
   ```

   The app exits at startup until `.env.schema` points at real vault items.

5. Start:
   ```bash
   npm run start:dev
   ```

6. Check it:
   ```bash
   curl localhost:3000/health
   # {"status":"ok","env":"development"}
   ```

## How it works

`src/main.ts` has one extra line compared to a stock NestJS app:

```typescript
import 'varlock/auto-load'; // must be first
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module.js';
```

That import runs synchronously before NestJS boots. It reads `.env.schema`, fetches every `op://` reference from 1Password, validates types and required fields, and writes the results into `process.env`. All of this finishes before `NestFactory.create()` runs, so `ConfigService.getOrThrow()` works unchanged.

`@nestjs/platform-express` is the HTTP adapter NestFactory needs. Keep it in dependencies.

## Integration paths

- Development: keep `import 'varlock/auto-load'` as the first line of `main.ts`. Varlock uses your local 1Password desktop app session.
- Production containers: run `varlock run -- node dist/main.js` (`npm run start:varlock`) and remove the import from `main.ts`. The built app then has no runtime Varlock dependency.

## .env.schema

```ini
# @currentEnv=$APP_ENV
# @defaultSensitive=false
# @plugin(@varlock/1password-plugin)
# @initOp(token=$OP_TOKEN, allowAppAuth=forEnv(development))
# ---

# @type=enum(development, staging, production)
APP_ENV=development

# @type=opServiceAccountToken @sensitive @internal @optional
OP_TOKEN=

# @required @sensitive @type=string
JWT_SECRET=op(op://YourVaultName/JWT/secret)

# @required @sensitive @type=string(startsWith=postgresql://)
DATABASE_URL=op(op://YourVaultName/Database/url)

# @type=port
PORT=3000
```

What the decorators do:

- `@currentEnv=$APP_ENV` picks the environment flag. `forEnv(development)` reads it, so desktop app auth only works when `APP_ENV=development`. Varlock recommends a separate flag over `NODE_ENV`, which other tools often set for you.
- `@required` stops the app at startup if the value is missing or empty.
- `@sensitive` redacts the value in logs. `@defaultSensitive=false` keeps plain settings like `PORT` readable.
- `@internal` keeps `OP_TOKEN` out of `process.env`. Only the 1Password plugin reads it.
- `@type=string(startsWith=postgresql://)` validates the value format before the app starts.

To check the schema without starting the app:

```bash
npx varlock load
```

## Prevent secret leaks

Scan staged files for secrets before every commit:

```bash
npx varlock scan --install-hook
```

## CI/CD (GitHub Actions)

Create a [1Password service account](https://developer.1password.com/docs/service-accounts/), then store its token as `OP_TOKEN` in your repository secrets. Set `APP_ENV` to something other than `development` so Varlock uses the token instead of looking for a desktop app.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      APP_ENV: production
      OP_TOKEN: ${{ secrets.OP_TOKEN }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: '24'
      - run: npm ci
      - run: npm run build
      - run: npm run start:varlock
```

## License

MIT
