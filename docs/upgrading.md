# Upgrading

!!! warning "Back up your database first"
    These steps use PostgreSQL migrations. Take a database backup before changing the
    package version.

## From 2.2.x to 2.4.0

1. Back up the PostgreSQL database.
2. Update the package pin in `config/extra.toml`:

    ```toml
    [[ballsdex.packages]]
    location = "git+https://github.com/seiftheman/ballsdex-packs.git@v2.4.0#main"
    path = "packs"
    enabled = true
    ```

3. Apply the package migrations:

    ```bash
    python manage.py migrate
    ```

4. Review the migration output, especially the `packs` migrations.
5. Restart BallsDex and verify the pack commands and shop.

## Migration safeguards

The `2.3.0` release added safeguards that remain in place for `2.4.0`:

| Migration | What it does |
| --- | --- |
| `0011` | Creates a fallback pack when no packs exist, so legacy installations with orphaned pack instances can reach the non-null `pack_id` migration. |
| `0015` | Backfills per-user claim state, fills empty pack names, disables free claims for existing paid packs, and adds indexes for owner/opened and purchase-history queries. |
| `0015` | Also enforces `Pack.name NOT NULL` and removes the redundant `packs_pack_type_key` unique constraint. |

## What changed in 2.3.0

- Negative or zero amounts can no longer open or give packs.
- Paid packs can no longer be claimed for free indefinitely.
- Opening, giving, and shop purchases are transactional.
- Free claims use a unique per-user/per-pack claim row.
- Claim interactions defer before database work.
- Currency formatting supports both BallsDex 3.0 and 3.1.
- Weekly packs default to a seven-day cooldown.
- Package startup no longer resets admin-configured pack names.

## After upgrading

Check the following before opening the system to users:

- `/pack info daily` shows the expected cooldown and drops.
- `/pack shop` lists the expected packs and prices.
- A test claim and a test purchase both complete successfully.
- Existing paid packs no longer offer free claims.
