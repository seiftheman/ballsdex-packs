---
hide:
  - navigation
  - toc
---

<div class="home-page">

  <section class="hero reveal-section">
    <div class="hero-grid">
      <div class="hero-copy">
        <p class="hero-eyebrow reveal-item">BallsDex 3.0+ · PostgreSQL</p>
        <h1 class="reveal-item">Packs worth<br><span class="gradient-text">collecting.</span></h1>
        <p class="hero-lede reveal-item">
          A complete pack collection and opening system for BallsDex.
          <strong>Claim free packs, run a currency shop, curate drop tables,</strong>
          and trade unopened packs — all with transactional, race-safe operations.
        </p>
        <div class="hero-actions reveal-item">
          <a class="md-button md-button--primary" href="installation/">Install v2.4.0</a>
          <a class="md-button" href="https://github.com/seiftheman/ballsdex-packs/releases">View releases</a>
        </div>
        <div class="hero-stats reveal-item">
          <div class="hero-stat"><strong>6</strong><span>Pack commands</span></div>
          <div class="hero-stat"><strong>100</strong><span>Packs per open</span></div>
          <div class="hero-stat"><strong>v2.4.0</strong><span>Current release</span></div>
        </div>
      </div>

      <div class="shop-scene" aria-hidden="true">
        <div class="floating-tag one">PostgreSQL only</div>
        <div class="shop-preview">
          <div class="shop-topline">
            <div class="shop-label"><img src="assets/logo-256.png" alt="">Pack shop</div>
            <span class="live-badge">Open</span>
          </div>
          <div class="shop-card">
            <div class="shop-eyebrow">Available now</div>
            <h3>Starter Pack</h3>
            <p>A balanced starter pack with a chance at rare collectibles from around the world.</p>
            <div class="shop-row"><span>Price</span><span class="price">1,250 coins</span></div>
            <div class="shop-row"><span>Stock</span><span>12 available</span></div>
            <div class="shop-row"><span>Free claims</span><span>Every 1 day</span></div>
            <div class="shop-row"><span>Purchase limit</span><span>3 per user</span></div>
            <div class="stock-meter"><span></span></div>
            <div class="stock-note"><span>12 remaining</span><span>68%</span></div>
          </div>
          <div class="shop-actions">
            <div class="shop-button ghost">Previous</div>
            <div class="shop-button buy">Buy Pack</div>
            <div class="shop-button ghost">Next</div>
          </div>
        </div>
        <div class="floating-tag two">Race-safe claims</div>
      </div>
    </div>

    <div class="scroll-cue" aria-hidden="true">
      <span>Scroll to explore</span>
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 4v14m-6-6 6 6 6-6"/></svg>
    </div>
  </section>

  <div class="feature-strip reveal-section">
    <span>Free claims</span>
    <span>Currency shop</span>
    <span>Curated pools</span>
    <span>Stock controls</span>
    <span>Special rolls</span>
    <span>PostgreSQL backed</span>
  </div>

  <section class="home-section reveal-section">
    <p class="section-kicker reveal-item">Feature set</p>
    <h2 class="reveal-item">Everything a pack system needs.</h2>
    <p class="section-lede reveal-item">From simple daily claims to a full currency marketplace, the system stays flexible without sacrificing data integrity.</p>

    <div class="feature-grid">
      <article class="feature-card reveal-item">
        <div class="feature-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
        </div>
        <h3>Free claims &amp; cooldowns</h3>
        <p>Daily, weekly, or custom cooldowns. Leave the cooldown blank to make a pack shop-only, without breaking existing paid packs.</p>
        <span class="card-tag">Blank = shop-only</span>
      </article>

      <article class="feature-card reveal-item">
        <div class="feature-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7h18l-1.5 11.5a2 2 0 0 1-2 1.5h-11a2 2 0 0 1-2-1.5L3 7Z"/><path d="M8 7a4 4 0 0 1 8 0"/></svg>
        </div>
        <h3>Currency shop</h3>
        <p>A polished shop UI with stock, per-user purchase limits, price ordering, and immediate inventory delivery.</p>
        <span class="card-tag">Stock &amp; limits</span>
      </article>

      <article class="feature-card reveal-item">
        <div class="feature-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3 8 4.5v9L12 21l-8-4.5v-9L12 3Z"/><path d="m4 7.5 8 4.5 8-4.5M12 21v-9"/></svg>
        </div>
        <h3>Curated drop tables</h3>
        <p>Use rarity ranges or define exact pack entries with relative weights. Curated entries override the rarity pool cleanly.</p>
        <span class="card-tag">Weighted pools</span>
      </article>

      <article class="feature-card reveal-item">
        <div class="feature-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3 4.5 6v5.5c0 4.7 3.2 8.1 7.5 9.5 4.3-1.4 7.5-4.8 7.5-9.5V6L12 3Z"/><path d="m9 12 2 2 4-4"/></svg>
        </div>
        <h3>Transactional by design</h3>
        <p>Claims, opens, gifts, and purchases run in database transactions. Unique claim rows close check-then-create races.</p>
        <span class="card-tag">Race-safe</span>
      </article>

      <article class="feature-card reveal-item">
        <div class="feature-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="m12 3 2.2 6.8H21l-5.5 4 2.1 6.7-5.6-4.1L6.4 20.5l2.1-6.7-5.5-4h6.8L12 3Z"/></svg>
        </div>
        <h3>Specials &amp; availability</h3>
        <p>Optional special-ball rolls, start and end dates, descriptions, and an enabled flag give admins precise control.</p>
        <span class="card-tag">Admin controlled</span>
      </article>

      <article class="feature-card reveal-item">
        <div class="feature-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M4 6h16M4 12h16M4 18h16"/><circle cx="8" cy="6" r="2" fill="currentColor" stroke="none"/><circle cx="16" cy="12" r="2" fill="currentColor" stroke="none"/><circle cx="10" cy="18" r="2" fill="currentColor" stroke="none"/></svg>
        </div>
        <h3>BallsDex 3.0 / 3.1</h3>
        <p>Compatible currency formatting, legacy claim commands, Django admin management, and PostgreSQL migrations.</p>
        <span class="card-tag">PostgreSQL only</span>
      </article>
    </div>

    <div class="release-band reveal-item">
      <div>
        <h3>New in v2.4.0</h3>
        <p>A refreshed shop layout, clearer pack details, stable pagination, and the new ballsdex-packs identity.</p>
      </div>
      <a class="md-button" href="https://github.com/seiftheman/ballsdex-packs/releases/tag/v2.4.0">Read release notes</a>
    </div>
  </section>

</div>

<div class="home-section home-quickstart reveal-section" markdown>

## Quick start { .reveal-item }

Add the package to your BallsDex `config/extra.toml`: { .reveal-item }

```toml
[[ballsdex.packages]]
location = "git+https://github.com/seiftheman/ballsdex-packs.git@v2.4.0#main"
path = "packs"
enabled = true
```

Restart the bot once so Django applies the package migrations. The `daily` and `weekly`
packs are created automatically if they do not already exist.

[Installation guide](installation.md){ .md-button .md-button--primary }
[Command reference](commands.md){ .md-button }
[Upgrade from 2.2.x](upgrading.md){ .md-button }

</div>
