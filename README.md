# kp-run

Stop your AI coding assistant from reading your `.env` secrets, by harnessing KeePassXC's cli tool.

`kp-run` is a small bash script that keeps your real API keys and secrets inside a local KeePassXC database, and replaces them in your `.env` file with harmless placeholder references. When you start your app, `kp-run` resolves the references and injects the real values — your app never knows the difference, and your AI assistant never sees anything useful.

## How it works

Your `.env` goes from this:

```env
SOMESERVICE_API_SECRET=supersecretkeyvalue
```

To this:

```env
SOMESERVICE_API_SECRET=kp://my-project/Someservice/api-secret
```

The real value lives in KeePassXC, unlocked by a key file that sits outside your project directory. Your AI assistant can read the `.env` all it wants — `kp://` references are worthless without the database and key file.

## Requirements

- Linux (Ubuntu/Debian/Mint)
- KeePassXC installed via **apt** (not Snap — Snap's sandboxing breaks file access)
- A KeePassXC database protected by a key file (no password required on the secrets DB — see setup below)

## Installation

```bash
sudo cp kp-run /usr/local/bin/kp-run
sudo chmod +x /usr/local/bin/kp-run
```

## One-time setup

**1. Create a dedicated secrets database** (separate from your main KeePassXC database — your personal passwords are untouched):

```bash
keepassxc-cli db-create \
    --set-key-file "$HOME/Secure/EnvSecrets.keyx" \
    "$HOME/Secure/EnvSecrets.kdbx"
chmod 600 "$HOME/Secure/EnvSecrets.keyx" "$HOME/Secure/EnvSecrets.kdbx"
```

This creates both the database and the key file in one shot. Keep both files outside your project directories.

**2. Add shell functions** to your `~/.bashrc` as necessary to incorporate 'serve' or other such commands, to allow injection. For example, Laravel's `php artisan` command:

```bash
unalias artisan 2>/dev/null
artisan() {
    local kp_cmds=" serve tinker queue:work queue:listen schedule:work "
    if [[ -f .env ]] && grep -q '=kp://' .env && \
       [[ "$kp_cmds" == *" ${1:-} "* ]]; then
        kp-run -- php artisan "$@"
    else
        php artisan "$@"
    fi
}
```

Then: `source ~/.bashrc`

## Marking up your `.env`

Wrap the secrets you want vaulted in marker comments:

```env
APP_NAME=MyApp
APP_ENV=local

# keepass vars
VIMEO_CLIENT_ID=your-actual-value
MUX_TOKEN_SECRET=your-actual-value
AWS_SECRET_ACCESS_KEY=your-actual-value
# end keepass vars
```

Comments and blank lines inside the block are fine — they're ignored and passed through untouched.

## Importing secrets into KeePassXC

From your project directory:

```bash
cd ~/code/my-project
kp-run import
```

The script will:
- Read every `KEY=VALUE` inside the `# keepass vars` block
- Store each value in KeePassXC under `my-project/Service/key-name`
- Record the original env key name (e.g. `MUX_TOKEN_SECRET`) in the entry's Notes field for reference
- Read each value back and verify it matches before continuing
- Write a new `.env.kp` file with `kp://` references replacing the real values
- Print step-by-step instructions for what to do next

It **never modifies your original `.env`**.

## Configuration

Override defaults via environment variables:

| Variable | Default | Description |
|---|---|---|
| `KP_RUN_DB` | `~/Secure/EnvSecrets.kdbx` | Path to secrets database |
| `KP_RUN_KEYFILE` | `~/Secure/EnvSecrets.keyx` | Path to key file |
| `KP_RUN_ENV` | `.env` | Path to env file |

## Usage

```bash
# Import secrets from .env into KeePassXC (one-time per project)
kp-run import

# Run a command with secrets injected
kp-run -- php artisan serve

# Or just use the artisan function (handles it automatically with the .bashrc addition above)
artisan serve
artisan tinker
```

## Key naming convention

`FIRST_REST_OF_KEY` maps to `kp://project/First/rest-of-key`:

| `.env` key | KeePassXC path |
|---|---|
| `MUX_TOKEN_SECRET` | `project/Mux/token-secret` |
| `AWS_SECRET_ACCESS_KEY` | `project/Aws/secret-access-key` |
| `VIMEO_CLIENT_ID` | `project/Vimeo/client-id` |

## License

MIT