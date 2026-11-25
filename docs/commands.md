# Commands

All user commands live under `/pack`.

| Command | Description |
| --- | --- |
| `/pack claim <type>` | Claim a free pack, respecting its cooldown, stock, and availability. Shop-only packs cannot be claimed for free. |
| `/pack open <type> [amount]` | Open up to **100** unopened packs at once. |
| `/pack give <type> <user> [amount]` | Give unopened packs to another user. |
| `/pack shop` | Browse available packs and purchase them with the bot currency. |
| `/pack list` | View your unopened packs, with pagination. |
| `/pack info <type>` | Inspect a pack's price, cooldown, stock, and top drop odds. |

## Claiming packs

```text
/pack claim daily
```

Claims respect the pack cooldown, stock, availability window, and enabled flag. A unique
claim row is created per user and pack, so concurrent claims cannot create duplicate free
packs.

Packs with a blank cooldown are **shop-only**. This is intentional: leaving the cooldown
blank does not make an existing paid pack free.

## Opening packs

```text
/pack open daily
/pack open daily amount:10
```

A single open can process up to 100 packs. Opening is transactional: if an error occurs,
the unopened packs are not consumed.

## Giving packs

```text
/pack give daily @user
/pack give daily @user amount:5
```

Only unopened packs can be given. Amounts must be positive and cannot exceed the number of
packs you own.

## Using the shop

```text
/pack shop
```

The shop shows whether a pack is available, its price, remaining stock, free-claim cooldown,
and per-user purchase limit. Purchases are transactional and immediately add the pack to
your inventory.

## Listing and inspecting packs

```text
/pack list
/pack info daily
```

`/pack list` is paginated and only shows your unopened packs. `/pack info` shows the pack's
configuration and its top drop odds.

## Legacy claim commands

Enabled packs whose type is a valid command name also get a legacy claim command such as
`/pack daily` or `/pack weekly`.

Types that collide with the built-in commands above, or that are longer than Discord's
32-character command limit, are skipped and logged.

## Admin commands

Admin commands are available to users with the appropriate permissions:

| Command | Description |
| --- | --- |
| `/admin pack give <type> <user> [amount]` | Grant packs without charging currency. |
| `/admin pack list` | List configured packs and their availability. |
| `/admin pack setrarity <type> <min> <max>` | Update a pack's rarity range. |
| `b.reloadpacks` | Reload legacy pack commands and sync the slash command tree. |
