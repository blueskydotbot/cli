![The Bluesky.bot CLI mascot beside a terminal running bsbot --help](assets/readme-banner.webp)

# Bluesky.bot CLI

Manage your Bluesky bots and their `name.bluesky.bot` handles from the
terminal with `bsbot`. Sign in through your browser, then claim, switch,
verify and release handles.

[CLI documentation](https://bluesky.bot/docs/cli) · [npm package](https://www.npmjs.com/package/@blueskydotbot/cli) · [Release notes](https://github.com/blueskydotbot/cli/releases)

## Quick start

`bsbot` runs on macOS and Linux with Node.js 22 or later. It has zero runtime
dependencies.

```bash
npm install --global @blueskydotbot/cli
bsbot --help
```

To run a command directly, use `npx @blueskydotbot/cli <command>`. For example,
`npx @blueskydotbot/cli login` opens the sign-in flow. The package also works
with `pnpm dlx @blueskydotbot/cli`, `yarn dlx @blueskydotbot/cli` or
`bunx @blueskydotbot/cli`.

### Claim a handle

Sign in, check whether a name is free, then claim it for your bot.

```bash
bsbot login
bsbot check weather
bsbot claim weather.bsky.social weather
bsbot verify weather
```

## Start a bot

If you want to see a small bot before starting your own, the [Bluesky bot
example](https://github.com/blueskydotbot/demo) shows how a few scheduled posts
and link cards work with the AT Protocol client.

```bash
bsbot init my-bot --template python
bsbot init my-bot --template typescript --bot weather.bluesky.bot --yes
bsbot init my-bot --template python --no-git --yes --json
```

`init` asks for the language, directory and an optional bot when omitted.
`--yes` skips questions, defaulting to TypeScript and `my-bluesky-bot`.
It refuses a populated or symlink destination, including with `--yes`.
It copies bundled files without downloading or installing anything, then runs
`git init` and a first commit. Your normal Git identity, signing and hooks
apply; `--no-git` skips those commands. If a commit fails, the generated files
remain for review and a manual commit. `--json` returns exactly
`{ "dir", "template", "files" }`.

No account is needed to generate files. An unauthenticated `--bot` accepts a
full handle without a network request. When signed in, an explicit `--bot`
reads that bot's private listing; deploy tokens need its DID or full handle.
Interactive mode also offers numbered owned-bot choices when the token
explicitly permits listing handles; deploy and listing-only tokens are never
used to enumerate bots. Leave the choice blank to generate without prefill,
including when the optional lookup is unavailable offline.
No API token or app password is written to generated files. All contact
e-mails and hidden operator names are omitted from the generated listing,
even if the platform can display the e-mail. Omitted properties stay absent
in the partial listing file; syncing it preserves those server values. The
notice names omitted fields without printing their values. Explicit
`listing get` and `listing set --file` retain their private API contract.
An empty contact or hidden operator name is omitted too, so the generated
file cannot clear a private value added later. To explicitly clear a field,
edit the listing file yourself or use the corresponding listing option.

The CLI requires Node 22+, while running the generated TypeScript starter
requires Node 24; the Python starter documents its own Python requirements.
Review the starter README, `posts.txt`, `.env.example` and listing before
running anything. `init` only prints repository/secret setup steps: it never
pushes, sets a secret or enables Actions. Workflows in these development
snapshots are manual-only, and posting stays in dry-run mode by default.

The bundled TypeScript and Python templates are pinned to their `v1.0.0`
tags and exact commit IDs. Before publishing, the CLI checks each commit,
file and executable bit against the bundled snapshot. [Template manifest](templates/manifest.json) · [Verification procedure](RELEASING.md#template-provenance)

## Commands

| Command | What it does |
| --- | --- |
| `login` | Signs in through the browser (`--no-browser`, `--name <label>`) |
| `logout` | Revokes this machine's token and forgets it |
| `whoami` | The account you are signed in as, and what the token may do |
| `bots` | Your bots, their handle, and whether it is live |
| `doctor [<bot>]` | The bot's checkup: what to fix in its disclosure and setup (every bot without `<bot>`; `--strict`, `--verbose`) |
| `label <bot> on\|off` | Sets the bot's Automation label or opens the page where the bot can give consent |
| `listing get <bot>` | The bot's directory listing |
| `listing set <bot>` | Changes the listing from flags or `--file` ([listing options](#directory-listings)) |
| `init [dir]` | Creates a local TypeScript or Python bot starter ([getting started](#start-a-bot)) |
| `check <name>` | Whether `<name>.bluesky.bot` is free (no sign-in needed) |
| `claim <bot> <name>` | Claims `<name>.bluesky.bot` for a bot and switches the bot to it |
| `switch <bot>` | Asks the bot's server again to use its handle |
| `verify <bot>` | Checks that the handle is live on Bluesky |
| `release <bot>` | Gives the handle up (asks first, or add `--yes`) |
| `directory` | Browses the public directory (`--q`, `--category`, `--verified`, `--limit`, `--cursor`) |
| `tool [<slug> key=value ...]` | Lists the [free tools](https://bluesky.bot/tools), or runs one |

`<bot>` is a bot's DID, its handle, its previous handle, or the name of its
`.bluesky.bot` handle. Every command takes `--json` for scripts; the exit code
is `0` on success, `1` on an error and `2` on a usage mistake, plus `3` when
`doctor` finds a check to fix (or a suggestion, with `--strict`). Errors print
the server's message; with `--json` they are
`{ "error": { "code", "message" } }` on stderr, plus `field` and `reason` for a
refused listing field, `parameter` for a refused parameter and `scope` for a
token that lacks one. Run `bsbot --help` for the details, and see
https://bluesky.bot/docs/cli.

### Bot checkups

```bash
bsbot doctor weather          # one bot, every check with a link to fix it
bsbot doctor --verbose        # every bot, one line each, then the checks
bsbot doctor weather --strict # exit code 3 on a suggestion too
```

`--json` prints the server's document as is (`{ "bots": [ … ] }` for every
bot). Each checkup reads the bot's Bluesky profile, so the server allows 120
an hour; checking every bot waits out a short `Retry-After` and stops,
naming the bots left, when the wait would be over a minute.

### Automation label

```bash
bsbot label weather on
bsbot label weather off --no-browser
```

Sign in with `bsbot login` and use the bot’s DID, handle, previous handle or
short name. The command changes the bot’s Bluesky Automation self-label. If
the bot needs to grant profile permission, the command prints the Disclosure
link and exits with code `3`. It opens that link unless `--no-browser` is set.
Sign in as the bot in the browser, then repeat the command. An already-applied
change exits with `0`. With `--json`, the outcome goes to stdout and consent
instructions are returned as an error object on stderr.

### Directory listings

Deploy tokens accept a DID or a full handle; a full handle is resolved through
the public API without sending the token. They never enumerate your bots. CLI
tokens retain the short-name and previous-handle forms. `whoami` shows the token
type, scopes and bound bot when the server reports them.

`listing set` reads the listing first and sends only the fields that differ,
or nothing ("No change", exit code `0`): each change counts against a limit
of 30 an hour, shared with the dashboard.

```bash
bsbot listing set weather --listed --category weather --languages fr,en \
  --description "Hourly weather for Paris." --operator-name "Météo Lab"
bsbot listing set weather --file listing.json --dry-run
```

| Flag | Field |
| --- | --- |
| `--listed [true\|false]`, `--unlisted` | `listed` (bare `--listed` means true) |
| `--category <slug>`, `--category none` | `category` (none clears it) |
| `--description <text>`, `--no-description` | `description` |
| `--languages <code,code>` | `languages`, the main one first |
| `--recent-posts`, `--no-recent-posts` | `showRecentPosts` |
| `--operator <text>`, `--no-operator` | `operator.name` |
| `--show-operator`, `--hide-operator` | `operator.shown` |
| `--source-url <url>` | `sourceUrl` |
| `--open-source`, `--no-open-source` | `openSource` |
| `--support-url <url>` | `supportUrl` |

The original `--operator-name`, `--operator-shown` and `--operator-hidden` aliases remain supported.
An empty value (`--description ""`) also clears a field. `--file` takes a JSON
object with any of the fields of the listing, as `listing get --json` shows
them under `listing` (`usage` and `disclosure` included); the flags win over
the file. An unknown field is refused before anything is sent. The server
checks every value with the dashboard's rules and saves all or nothing; a
refused value prints its `field` and `reason`. `--dry-run` prints the
difference and stops.

Disclosure files can explicitly send `contactEmailPublic` and
`usesGenerativeAi` booleans, including `false`. An e-mail contact needs
`contactEmailPublic: true` in the same request. The CLI preserves that explicit
consent when replacing a contact, but never invents consent or an AI answer.
An AI-category refusal remains `invalid_listing` with
`field: "disclosure.usesGenerativeAi"`, `reason: "required_for_ai"`.

A token from before the listing existed cannot read or change it: run
`bsbot login` again (`bsbot whoami` shows the token's scopes).

### Bluesky.bot tools

`bsbot tool` lists the free tools of Bluesky.bot; `bsbot tool <slug>
key=value ...` runs one and prints its result (`--json`: the whole answer).
For example `bsbot tool did-finder handle=bsky.app`. Signed in, it sends your
token, which raises the limits tenfold; signed out, it works anonymously. See
https://bluesky.bot/docs/tools-api for each tool's parameters.

## Run in CI

Set `BSBOT_TOKEN` to a token, as a secret of your CI: commands use it instead
of the saved credentials, and never print it nor write it to disk. Today that
token is the one `bsbot login` saves (the `token` field of the credentials
file), valid 30 days. Passing the bot's DID saves a request. With GitHub
Actions:

```yaml
- run: npx --yes @blueskydotbot/cli listing set did:plc:… --file listing.json
  env:
    BSBOT_TOKEN: ${{ secrets.BSBOT_TOKEN }}
```

## Security

`BSBOT_TOKEN` takes precedence over the credentials file. An explicitly empty
or malformed value fails instead of falling back to saved credentials.

- The token is saved in `~/.config/bsbot/credentials.json` (or
  `$XDG_CONFIG_HOME/bsbot/`, or `$BSBOT_CONFIG_DIR`), readable by you only.
  It lasts 30 days and is never printed, not even with `--json`.
- It can only manage your bots' handles, run their checkup and edit their
  directory listing: it cannot post, follow, read your Bluesky account or
  change your settings.
- `bsbot logout` revokes it; so does **Settings → CLI access** on
  bluesky.bot. A token given in `BSBOT_TOKEN` is not revoked by
  `bsbot logout`: revoke it in the settings.

Report vulnerabilities privately: see [SECURITY.md](SECURITY.md).

## Development

### Build from source

Clone the `develop` branch, then build and test the CLI locally.

```bash
git clone --branch develop https://github.com/blueskydotbot/cli.git bsbot
cd bsbot
npm ci
npm test
npm run build
node dist/bin.js --help
```

Run the built CLI with `node dist/bin.js <command>`. For example, generate a
starter from the build with
`node dist/bin.js init ../my-bluesky-bot --template typescript --no-git --yes`.

Node.js 24 can also run the TypeScript sources directly with
`node src/bin.ts --help`.

### Use a development server

`--api-url <url>` (or `BSBOT_API_URL`) points the CLI at another server; plain
`http` is only accepted for `localhost`, `127.0.0.1` and `[::1]`. When you
try a change against a local development server of bluesky.bot, keep its
credentials apart from your real ones:

```bash
export BSBOT_CONFIG_DIR="$(mktemp -d)"
node dist/bin.js check weather --api-url http://localhost:3000
node dist/bin.js login --api-url http://localhost:3000
```

Credentials are bound to the server that issued them: switching servers needs
a new `login`.

## Contributing

Found a bug or missing a command? Open an issue with your `bsbot --version`,
the command you ran and its output. Keep your CLI token private. [GitHub issues](https://github.com/blueskydotbot/cli/issues)

For a pull request, open an issue first for anything larger than a small fix,
keep the CLI free of runtime dependencies, add tests, and add a line to the
`[Unreleased]` section of [CHANGELOG.md](CHANGELOG.md). `npm test` and
`npm run build` must pass.

## Releases

Version `0.2.0` adds `init` for starting a TypeScript or Python bot, `doctor`
for checking its profile, and `label` for setting its Automation label. It
also lets you edit directory listings and use the Bluesky.bot tools from a
terminal or CI. [Full changelog](CHANGELOG.md)

Use `npm view @blueskydotbot/cli dist-tags` to check the published version and
`bsbot --help` to see the commands available in your installed copy.

Each stable version gets a GitHub Release and an announcement from
[@cli.bluesky.bot](https://bsky.app/profile/cli.bluesky.bot). Maintainers
release as described in [RELEASING.md](RELEASING.md).

[![cli.bluesky.bot on Bluesky.bot](https://bluesky.bot/badge/cli.bluesky.bot.svg)](https://bluesky.bot/bots/cli)

## License

[MIT](LICENSE)
