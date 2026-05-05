# AI Client ImageGen WordPress Plugin - AGENTS.md

This WordPress plugin is a demo plugin for using the WordPress built-in AI Client launching in WordPress 7.0.

It allows generating and editing images in the WordPress media library.

## Workflow Commands

- `npm run build` — Build JS/TS packages with wp-scripts
- `npm run typecheck` — Run TypeScript type checking
- `npm run lint-js` — Lint JS/TS source files
- `npm run wp-env start` — Starts the built-in WordPress environment (requires Docker to be running)
- `npm run wp-env stop` — Stops the built-in WordPress environment (requires Docker to be running)
- `composer phpcs` — Run PHP_CodeSniffer to check code style
- `composer phpcbf` — Auto-fix code style issues
- `composer phpstan` — Run PHPStan static analysis

## Browser Usage & Debugging

You may have access to the `agent-browser` CLI tool, which allows you to access the browser. Run `which agent-browser` to verify. If so, you can use the plugin directly and debug any problems.

As long as the built-in WordPress environment is running, you can access the relevant local WordPress site with the plugin active at `http://localhost:8888`. Login credentials are `admin` and `password`.

Use the relevant `agent-browser` skill to learn how to use the CLI tool.

## Viewing 3P dependencies' source code

In many cases, the best way to understand how a dependency works is to look at its codebase. This is more accurate than reviewing documentation, which is usually not as precise and can get out of date. Use the `opensrc` package to fetch source code from a GitHub repo and see the local directory where you can find it in:

```bash
# Example: WordPress Core source code
npx opensrc path WordPress/wordpress-develop

# Example: PHP AI Client package source code
npx opensrc path WordPress/php-ai-client
```

This command will fetch the relevant source code if needed, and return the absolute path where to find it in your environment.
