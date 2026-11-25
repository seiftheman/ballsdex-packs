# Configuration

Packs are created and edited from the Django admin panel. No separate configuration file
is required after the package is installed.

## Pack fields

| Field | Purpose |
| --- | --- |
| `name` | Display name shown in Discord. |
| `type` | Lowercase slug used by commands. Keep it short and stable. |
| `description` | Optional text shown with the pack. |
| `cooldown_seconds` | Free-claim cooldown. Leave blank to disable free claims and make the pack shop-only. |
| `price` | Shop price. Leave blank for a pack that is not sold. |
| `stock` | Total shop stock. Leave blank for unlimited stock. |
| `max_per_user` | Per-user purchase limit. Leave blank for no limit. |
| `min_rarity` / `max_rarity` | Rarity range used when no curated entries exist. |
| `allow_specials` | Whether special balls can be rolled from this pack. |
| `start_date` / `end_date` | Optional availability window. |
| `enabled` | Whether the pack is available to users. |

!!! note "Cooldown behaviour"
    New custom packs start with a blank cooldown. Set a positive cooldown explicitly if
    users should be able to claim the pack for free.

## Drop tables

A pack can use either a rarity range or a curated drop table.

### Rarity range

When no entries are configured, eligible balls are drawn from enabled balls inside the
pack's rarity range. Drops are weighted by rarity.

### Curated entries

Add `PackEntry` rows to define exact drops and relative weights. When at least one entry
exists, it overrides the rarity range.

- Each entry references a ball and a positive relative weight.
- A higher weight makes that ball more likely.
- Entries let you build themed packs without exposing every ball in a rarity range.

## Shop-only packs

Leaving `cooldown_seconds` blank disables free claims. Set `price` and optional stock or
purchase limits to sell the pack in `/pack shop`. This is the recommended way to create a
paid pack without accidentally allowing unlimited free claims.

## Availability

Use `start_date`, `end_date`, and `enabled` to control when a pack is visible and usable.
Expired, disabled, or out-of-stock packs cannot be claimed or purchased.

## Pack instances

Pack instances record how they were obtained:

- free claim;
- shop purchase;
- admin grant;
- migration.

They also store the original claimer or purchaser and acquisition/opening timestamps.
Deleting a pack is protected while pack instances still reference it.

## Admin workflow

1. Create the pack and set its `type`, `name`, and rarity range or entries.
2. Set a cooldown, or leave it blank for shop-only.
3. Set price, stock, and per-user limits if the pack is sold.
4. Set availability dates and `enabled`.
5. Save, then run `/pack info <type>` to verify the result.
