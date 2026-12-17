# VS Code Extension

IDE support for Orbit: snippets, decorator autocomplete, lightweight diagnostics and commands. The extension lives in the packages repo under `packages/vscode-snippets` (package name `orbit-vscode`, version `0.1.0`, publisher `orbit`, works with VS Code `^1.74.0`).

## Installation

The extension is currently installed from a local checkout / VSIX (not yet on the Marketplace):

```bash
cd packages/vscode-snippets
bun install
bun run compile
# then package or install the folder as a VSIX:
code --install-extension orbit-vscode-0.1.0.vsix
```

Alternatively copy the extension folder into `~/.vscode/extensions/` and reload VS Code. The extension activates on TypeScript files and when a workspace contains `orbit.config.ts`.

## Features

### Code Snippets

Type the prefix in a TypeScript file and press Tab:

| Prefix | Description |
|--------|-------------|
| `bgcontroller` | Orbit controller |
| `bgservice` | Orbit service |
| `bgmodule` | Orbit module |
| `bgguard` | Orbit guard |
| `bgpipe` | Orbit pipe |
| `bginterceptor` | Orbit interceptor |
| `bgmiddleware` | Orbit middleware |
| `bgfilter` | Orbit exception filter |
| `bgresolver` | GraphQL resolver |
| `bgobjecttype` | GraphQL ObjectType |
| `bginputtype` | GraphQL InputType |
| `bghandler` | Microservice handler |
| `bggateway` | WebSocket gateway |
| `bgcron` | Scheduled task |
| `bghealth` | Health check controller |
| `bgconfig` | Config service |
| `bgtest` | Unit test |
| `bge2e` | E2E test |
| `bgget` / `bgpost` / `bgput` / `bgdelete` | HTTP route decorators |

### Decorator Autocomplete

Typing `@` offers completion items for `Module`, `Controller`, `Injectable`, `Get`, `Post`, `Put`, `Delete`, `Patch`, `UseGuards`, `UsePipes`, `UseInterceptors`.

### Diagnostics

When `orbit.enableDiagnostics` is true the extension inspects open TypeScript documents:

- Adds a hint when a `@Module({ controllers: [...] })` block has `controllers` but no `providers`
- Collects `@Injectable()` class names for inline hints

Diagnostics are intentionally lightweight (regex-based); they are hints, not a compiler.

### Commands

Access via the Command Palette:

| Command | Palette title | Action |
|---|---|---|
| `orbit.generateModule` | Orbit: Generate Module | Prompts for a name and runs `orbit generate module <name>` in an integrated terminal |
| `orbit.generateController` | Orbit: Generate Controller | Runs `orbit generate controller <name>` |
| `orbit.generateService` | Orbit: Generate Service | Runs `orbit generate service <name>` |
| `orbit.showDiGraph` | Orbit: Show DI Graph | Opens a webview describing the DI graph (link to devtools) |
| `orbit.showRoutes` | Orbit: Show Routes | Opens a webview with the routes table |

The generate commands require the Orbit CLI on `PATH` (`bun add -g @galaxy-stack/orbit-cli`). The DI Graph and Routes webviews show guidance/sample tables rather than live data — for live data run the [Devtools dashboard](/ecosystem/devtools).

### Configuration

```json
{
  "orbit.enableDiagnostics": true,
  "orbit.showInlineHints": true,
  "orbit.formatOnSave": false
}
```

### Keyboard Shortcuts

No default keybindings are contributed by the manifest. Bind commands yourself via Keyboard Shortcuts (e.g. `Ctrl+Shift+G` / `Cmd+Shift+G` → `orbit.generateModule`).

## Tips

1. Use `bgcontroller` / `bgmodule` snippets to scaffold quickly, then run `orbit generate` for full resources.
2. For real route and DI introspection use the [Devtools dashboard](/ecosystem/devtools).
3. `bge2e` and `bgtest` snippets follow the `bun:test` + `@galaxy-stack/orbit-testing` style.
