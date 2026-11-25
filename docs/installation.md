# Installation

`ballsdex-packs` is a BallsDex extension package. It runs inside your existing bot and
uses the same database and currency settings.

!!! warning "PostgreSQL is required"
    The migrations use PostgreSQL-specific operations. SQLite is not supported.
    Back up your database before installing or upgrading.

## Requirements

- BallsDex **3.0 or newer**.
- **PostgreSQL**.
- A working BallsDex installation with its normal dependencies.

## Add the package

Add the following to your BallsDex `config/extra.toml` file:

```toml
[[ballsdex.packages]]
location = "git+https://github.com/seiftheman/ballsdex-packs.git@v2.4.0#main"
path = "packs"
enabled = true
```

The `location` pins the release. The `path` points at the package directory inside the
repository, and `enabled` loads it on startup.

## Start the bot

Restart BallsDex once so Django discovers the package and applies its migrations. The
`daily` and `weekly` packs are created automatically if they do not already exist.

If your deployment applies migrations separately, run them before starting the bot:

```bash
python manage.py migrate
```

## Configure packs

Packs are managed from the Django admin panel. You can set:

- display names, descriptions, and lowercase command names;
- free-claim cooldowns, or leave the cooldown blank for shop-only packs;
- rarity ranges or curated drop tables;
- prices, stock, purchase limits, and availability dates;
- special-ball rolls and the enabled flag.

See [Configuration](configuration.md) for the full field reference.

## Verify the install

1. Check that the `packs` package appears in the bot's loaded packages.
2. Open the Django admin panel and confirm the pack tables exist.
3. Run `/pack list` and `/pack info daily` in Discord.
4. Claim or open a test pack before opening the system to users.

## Updating

Change the pinned version in `config/extra.toml`, then restart the bot:

```toml
[[ballsdex.packages]]
location = "git+https://github.com/seiftheman/ballsdex-packs.git@v2.4.0#main"
path = "packs"
enabled = true
```

Run the migrations if your deployment does not apply them automatically. Review the
[upgrade notes](upgrading.md) before moving an existing installation from `2.2.x`.

## Troubleshooting

### The commands are missing

Make sure the package is enabled, restart the bot, and sync the slash command tree. The
legacy `b.reloadpacks` command reloads legacy pack commands and syncs the command tree.

### Currency is disabled

`/pack shop` and purchases require BallsDex currency to be configured. The command still
registers, but it reports that the shop is unavailable when currency is disabled.

### A paid pack can be claimed for free

Blank cooldowns are treated as shop-only. Set a positive cooldown if a pack should also
support free claims.
