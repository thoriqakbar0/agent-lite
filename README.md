# Agent Lite

A compact agent-browser fork built around Camofox and Camoufox-powered Firefox.

[![skills.sh](https://skills.sh/b/vercel-labs/agent-browser)](https://skills.sh/vercel-labs/agent-browser)

> [!IMPORTANT]
> Agent Lite is an experimental fork of [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser). The repository is `thoriqakbar0/agent-lite`, but the executable remains `agent-browser` so existing agent prompts and scripts keep their familiar command surface.

Agent Lite uses [Camofox](https://github.com/jo-inc/camofox-browser) as its default browser backend. A plain `agent-browser open` starts a local Camofox server, creates an isolated tab in [Camoufox](https://github.com/daijro/camoufox), a headless Firefox build, and routes browser commands through it. Your installed Firefox and Chrome are not used.

“Lite” describes the smaller decision surface: install the paired renderer and start browsing.

## Requirements

- Git
- Node.js 24 or newer, with npm
- pnpm 11 or newer
- A [Rust toolchain](https://rustup.rs), to build the executable
- [Camofox](https://github.com/thoriqakbar0/camofox-browser), which downloads its own Camoufox Firefox during installation

In a December 2026 install, Camoufox was a download of about 1.3 GB and used 2.4 GB on disk. The full setup has been tested only on macOS ARM64.

## Quick start

These steps run Agent Lite from its checkout. They do not replace an `agent-browser` command that you already have.

### 1. Install Camofox and Firefox

Clone the paired Camofox fork. `npm ci` installs its locked dependencies and downloads Camoufox:

```bash
git clone https://github.com/thoriqakbar0/camofox-browser
cd camofox-browser
npm ci
cd ..
```

### 2. Build the `agent-browser` executable

Clone Agent Lite beside Camofox, then build it:

```bash
git clone https://github.com/thoriqakbar0/agent-lite
cd agent-lite
pnpm install --ignore-scripts
pnpm build:native
```

> [!WARNING]
> Keep `--ignore-scripts`. Without it, the install script downloads the upstream binary and can redirect an `agent-browser` command installed through npm or Homebrew to this checkout.

### 3. Start a local test page

In a second terminal, serve a small page. It prints nothing. Leave it running:

```bash
node - <<'EOF'
require("node:http").createServer((request, response) => {
  response.setHeader("Content-Type", "text/html");
  response.end(`<title>Agent Lite demo</title>
    <label>Name <input id="name"></label>
    <button onclick="document.querySelector('p').textContent = 'Hello, ' + document.querySelector('#name').value">Greet</button>
    <p>Waiting</p>`);
}).listen(8765, "127.0.0.1");
EOF
```

### 4. Browse it

Return to the `agent-lite` directory in the first terminal. Clear these settings there. Agent Lite refuses to open Camofox when a proxy is set, and `AGENT_BROWSER_EXECUTABLE_PATH` would replace the Camofox path that you set next:

```bash
unset HTTP_PROXY HTTPS_PROXY ALL_PROXY http_proxy https_proxy all_proxy
unset AGENT_BROWSER_PROXY AGENT_BROWSER_EXECUTABLE_PATH
```

Point Agent Lite at the Camofox checkout and open the page:

```bash
export AGENT_BROWSER_CAMOFOX_EXECUTABLE="$PWD/../camofox-browser/bin/camofox-browser.js"
export AGENT_BROWSER_SESSION=agent-lite-demo

./bin/agent-browser.js open http://127.0.0.1:8765
./bin/agent-browser.js snapshot
```

The separate session name matters if you also use upstream `agent-browser`. Agent Lite restarts a running session that has the same name and a different version. If `open` fails, change `AGENT_BROWSER_SESSION` to a new name after you fix the cause, because the old session keeps its original settings.

The snapshot lists the page and gives each control a reference:

```text
- text: Name
- textbox "Name" [@e1]
- button "Greet" [@e2]
- paragraph: Waiting
```

Use those references to fill the field and click the button:

```bash
./bin/agent-browser.js fill @e1 "Ada"
./bin/agent-browser.js click @e2
./bin/agent-browser.js snapshot
```

The last line of the new snapshot is `- paragraph: Hello, Ada`. Save a screenshot and close the browser:

```bash
./bin/agent-browser.js screenshot page.png
./bin/agent-browser.js close
```

`close` deletes the Camofox user session and stops the server when Agent Lite launched it. Press Ctrl+C in the second terminal to stop the test page.

References belong to the latest snapshot. Take another snapshot after navigation or a dynamic page update, and use only the references it lists.

## Install the command globally

To run `agent-browser` from any directory, link the built checkout:

```bash
pnpm add --global "$PWD"
agent-browser --version
```

Upstream `agent-browser` uses the same command name, so whichever comes first on your `PATH` runs. Check with `which -a agent-browser`. The fork is not published to npm. Installing the `agent-browser` package gives you the upstream project.

Keep `AGENT_BROWSER_CAMOFOX_EXECUTABLE` set, or see [Camofox discovery](#camofox-discovery) for the alternatives.

## Supported Camofox capabilities

| Capability | Status |
| --- | --- |
| Open and navigate | Supported |
| Current URL and title | Supported |
| Rendered page HTML | Supported |
| JavaScript evaluation | Supported |
| Accessibility snapshots | Supported |
| `@eN` snapshot references | Supported |
| Click, fill, type, key press, and page scroll | Supported |
| PNG screenshots | Supported |
| Back, forward, and reload | Supported |
| Session cleanup and owned-server shutdown | Supported |

Snapshot selector, depth, and URL filtering are not supported yet and return an error. Other unavailable operations, such as `get text`, also fail. They may report `Browser not launched` even though the session is open.

Some options are currently ignored without an error. `snapshot -i` and `snapshot -c` print the full snapshot. `screenshot --full` and `screenshot @e2` save only the visible page area.

Headed mode, extensions, storage state, proxies, and allowed domains do not work with Camofox. For those, select Chrome with `--engine chrome`. Chrome needs its own browser, either an installed copy or one from `agent-browser install`.

## Architecture

```mermaid
flowchart LR
    A["AI agent or shell"] --> B["Agent Lite<br/>agent-browser CLI"]
    B --> C["Rust session daemon"]
    C --> D["Camofox REST backend"]
    D --> E["Camoufox-powered Firefox"]
```

Each Agent Lite session owns one Camofox user identity and tab. When Agent Lite launches the server, it also owns server cleanup.

## Camofox discovery

Agent Lite resolves Camofox in this order:

1. Attach to `AGENT_BROWSER_CAMOFOX_URL` when it is set.
2. Launch the path given with `--executable-path` or `AGENT_BROWSER_EXECUTABLE_PATH`.
3. Launch `AGENT_BROWSER_CAMOFOX_EXECUTABLE` when it is set.
4. Launch a `camofox-browser` executable beside the `agent-browser` binary.
5. Launch `camofox-browser` from `PATH`.

Set `AGENT_BROWSER_CAMOFOX_ACCESS_KEY` when the server requires an access key. Servers launched by Agent Lite bind to `127.0.0.1` on an available port.

### Use the published Camofox package

The upstream package `@askjo/camofox-browser` also provides the `camofox-browser` command. pnpm 11 skips its Firefox download unless you allow its install scripts:

```bash
pnpm add --global --allow-build=@askjo/camofox-browser --allow-build=better-sqlite3 @askjo/camofox-browser
```

In a December 2026 test on macOS, version 1.19.0 installed this way opened pages but returned empty snapshots. pnpm had selected Playwright 1.66.1. The same version worked with Playwright 1.58.0. Use the paired checkout from the quick start if your snapshots are empty.

## Sessions

Use a named session to isolate tabs and browser state:

```bash
agent-browser --session research open https://example.com
agent-browser --session research snapshot
agent-browser --session research close
```

Run `agent-browser session list` to inspect active sessions and `agent-browser close --all` to close every session. Upstream `agent-browser` keeps its sessions in the same place, so `--all` closes those too.

## Testing

Run the Rust unit tests:

```bash
cd cli
cargo test
```

Check formatting and linting:

```bash
cd cli
cargo fmt -- --check
cargo clippy
```

The end-to-end suite exercises the full native daemon pipeline and needs Chrome:

```bash
cd cli
cargo test e2e -- --ignored --test-threads=1
```

## Updating

This fork is source-installed. From the `agent-lite` directory, update both checkouts and rebuild:

```bash
git -C ../camofox-browser pull --ff-only
npm --prefix ../camofox-browser ci
git pull --ff-only
pnpm install --ignore-scripts
pnpm build:native
```

A global command linked with `pnpm add --global` uses the rebuilt checkout.

Do not use `agent-browser upgrade` for this fork because that command follows the upstream package distribution path.

## Status

Agent Lite is experimental. The paired local build has been exercised on macOS ARM64 for navigation, URL and title reads, accessibility snapshots, element references, JavaScript evaluation, screenshots, and cleanup through Camofox.

## Credits

Agent Lite is a fork of [agent-browser](https://github.com/vercel-labs/agent-browser) by Vercel Labs, which provides the CLI, the Rust daemon, and the snapshot workflow. [Camofox](https://github.com/jo-inc/camofox-browser) is by Jo Inc, and [Camoufox](https://github.com/daijro/camoufox) is by daijro.

## License

[Apache-2.0](LICENSE)
