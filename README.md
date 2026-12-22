# bot-hosting.net vs sparked host: which is cheaper for one bot, which one includes backups, and what a second bot adds to the bill (full plan table)

Sparked Host has the lower entry price: **$1.00 a month for 512 MB of RAM, half a vCPU and 5 GB of storage**. Bot-hosting.net has the lower floor: a free 256 MB plan, no card required, with backups included.

Two questions settle the choice. How many bots will you run, and will you log in every four days to keep a free plan alive? One small bot and a dollar a month is a fair trade: Sparked Host. Two or more bots, or a bot you cannot run without automatic backups: bot-hosting.net.

## Quick pick: which host fits which bot

> **One small bot, cheapest possible bill:** Sparked Host Basic at $1.00/mo for 512 MB. Backups are not included, so add a slot from $1.00/mo if the bot matters, which puts you at roughly $24 a year.
>
> **Everything else:** bot-hosting.net. The free tier is $0 with hourly backups and a manual renewal every four days; Starter+ is **$3.39/mo, or $33.90 for a year**, for 2 GB of pooled RAM, 4 deployments and a backup every 15 minutes. 👉 [Compare every bot-hosting.net plan at current prices](https://bot-hosting.net/pricing?aff=vipgo)

## bot-hosting.net plans and prices

Bot-hosting.net sells pooled resources rather than a fixed slice per bot: the RAM, CPU and storage on your plan are shared across however many deployments the tier allows, so two small bots cost the same as one medium one.

| Plan | RAM / CPU | Storage / deployments | Backups | Price | Buy |
| --- | --- | --- | --- | --- | --- |
| Free | 256 MB / 25% | 512 MB / 1 | Hourly, 24 h history | $0, renew manually every 4 days | [Start on the free plan](https://bot-hosting.net/pricing?aff=vipgo) |
| Starter | 1 GB / 50% | 5 GB / 2 | 24 h history | $2.29/mo* | [Check the Starter tier](https://bot-hosting.net/pricing?aff=vipgo) |
| Starter+ | 2 GB / 100% | 8 GB / 4 | Every 15 min, 7 days | $3.39/mo or $33.90/yr | [See Starter+ monthly and yearly rates](https://bot-hosting.net/pricing?aff=vipgo) |
| Pro | 8 GB / 250% | 25 GB / 12 | Every 1 min, 30 days | $8.99/mo or $89.90/yr | [See Pro pricing](https://bot-hosting.net/pricing?aff=vipgo) |
| Enterprise / Custom | Up to 20 GB pooled | Custom | Up to 90 days | Extra memory priced per GB at the Enterprise rate, prorated | [Price a custom plan](https://bot-hosting.net/pricing?aff=vipgo) |

*Starter's monthly figure comes from a November 2026 comparison listing. The pricing page shows the live number, so confirm it before paying.

Three things about that table are worth knowing.

Prices are **excluding tax**, and the yearly option on Starter+ and Pro bills ten months for twelve. Paying yearly on Starter+ costs $33.90 against $40.68 month to month, a saving of $6.78. Pro at $89.90 a year against $107.88 saves $17.98.

The page lists seven tiers in all. Starter sits between Free and Starter+ at 1 GB; Enterprise tops the range at 20 GB of pooled RAM, and the Custom builder prices extra memory at the Enterprise per-GB rate, with CPU, storage and deployments added on top.

Every tier, including the free one, ships the same base feature set: isolated containers, no sleep mode, auto-restart on crash, a file manager with SFTP and GitHub pulls, one-click MySQL, PostgreSQL, MongoDB or Redis, environment variables, custom ports and a static IP. Supported runtimes run from Node, Python, Java and PHP to Go, Rust, C++, Lua and Bun, and there are one-click installs for Lavalink and Uptime Kuma.

## Sparked Host and bot-hosting.net side by side

Sparked Host is a game and bot host that sells one container per bot, with the language chosen at checkout and six locations in the US, Paris and Sydney.

|  | bot-hosting.net | Sparked Host |
| --- | --- | --- |
| Free option | Free plan, 256 MB, renewed by hand every 4 days | 24-hour trial, no free tier |
| Cheapest paid | Starter, 1 GB | Basic, $1.00/mo, 512 MB, 0.5 vCPU, 5 GB |
| Plan ladder | Shared pool, 1 to 12 deployments | Per-bot plans, 1 bot on Basic up to 13 on Ultimate ($10/mo, 7 GB) |
| Backups | Included on every tier, hourly up to every minute | None by default, slots from $1.00/mo |
| Databases | One-click MySQL, PostgreSQL, MongoDB, Redis | Not listed on the bot plans |
| Access | Panel, SFTP, GitHub, no SSH | Panel only, unmanaged, no root |
| Dedicated IP | Static IP listed as included | $7.00/mo add-on |

Sparked's Basic is unmanaged, which in practice means you debug your own code and open a ticket when the container misbehaves; basic bot management is a $5/mo extra.

## What each one costs over 12 months

The yearly totals below use the prices on each provider's own plan page, before tax, and assume you stay on the same plan.

| What you run | bot-hosting.net | Sparked Host |
| --- | --- | --- |
| One tiny bot, spend as little as possible | $0 on the free plan, renewal every 4 days | $12.00/yr (Basic, $1.00/mo) |
| One bot that must not lose data | $0 free plan with hourly backups, or $40.68/yr on Starter+ | $24.00/yr (Basic plus one backup slot from $1.00/mo) |
| Three small bots | $33.90/yr on Starter+ yearly, 2 GB pooled, 4 deployments | $36.00/yr (three Basic plans), no backups |
| A large bot or a dozen of them | $89.90/yr on Pro yearly, 8 GB, 12 deployments | $120.00/yr (Ultimate, 7 GB, 13 bots) |

The three-bot row is where the pooled model pays off. Three separate $1 containers buy you 1.5 GB of RAM and no backups; Starter+ bought yearly gives 2 GB to split as you like, four deployments, and a snapshot every 15 minutes, for $2.10 less per year.

👉 [See the Starter+ plan and the 12-month price](https://bot-hosting.net/pricing?aff=vipgo)

## The free plan's fine print

Bot-hosting.net's free tier is a real ongoing plan, not a trial: 256 MB of RAM, 25% CPU, 512 MB of disk, one deployment, hourly backups with 24 hours of history, and no card at signup.

The catch is the renewal. You re-up by hand from the dashboard **every four days**. Miss it and the bot you were testing goes away, which is fine for a hobby project and a bad idea for a bot your server depends on while you are on holiday. The provider's own line is that renewals keep resources with active projects rather than abandoned servers.

A 256 MB container is enough for a small discord.js or discord.py utility bot in a few hundred servers. It is not enough for a music bot, for anything holding a database of its own, or for a bot in thousands of servers.

## Where Sparked Host is the better buy

# or PHP while ordering, or take a prebuilt setup such as Lavalink or Bastion Music Bot, and the container is live without touching a config file.

It also publishes six locations (US east, central and west, Paris, Sydney) and runs a 24-hour trial, which is enough to check that your dependencies install and your bot connects to the gateway. Bot-hosting.net does not publish a region list, so if latency from a specific continent is your main concern, Sparked is the one with a stated answer.

The costs sit in the add-ons. Backups are off by default and slots start at $1.00/mo. A dedicated IP is $7.00/mo. Management is $5.00/mo. A $1 bot with backups and a dedicated IP is a $9 bot.

## Where bot-hosting.net is the better buy

Backups are the biggest difference. Bot-hosting.net includes them on the free tier and shortens the interval as you go up: hourly on Free, every 15 minutes on Starter+, every minute on Pro, with 30 days of history there and up to 90 days on the larger tiers. On Sparked, that same protection is an optional line item you have to remember to tick.

Multi-bot setups are the second. Sparked charges per bot container, so three bots means three plans and three invoices. Bot-hosting.net pools RAM and CPU across deployments, so one Starter+ covers four bots that are each small, and Pro covers twelve.

The runtime list is broader too: Go, Rust, C++, Lua and Bun alongside the usual Node, Python, Java and PHP. If your bot is not JavaScript or Python, that narrows the field quickly.

## Regional pricing changes the maths

Bot-hosting.net prices by zone, and the discount is large enough to move the decision on its own. Accounts in Latin America (except Argentina), Turkey, Egypt, the Maghreb, South-East Asia, Ukraine, the Balkans and Central Asia pay **20% below** the full price; South Asia, Indonesia and sub-Saharan Africa pay **40% below**. Everyone else, including the EU, UK, US and Canada, pays full price.

Two details matter. Your zone is set from the country you last signed in from, the country you are connecting from, and the countries of cards you have paid with, and the most expensive of those wins, so a VPN does not lower the price. Custom plans always sell at full price regardless of zone.

The billing docs also list 30% off the first payment for accounts that sign up through a referral link or enter a referral code before paying. Stack it against the zone discount and a first Starter+ payment in a 40% zone lands well under $2.50.

## What neither host gives you

Neither one is a VPS. Bot-hosting.net gives you SFTP, a browser file manager and GitHub pulls; Sparked gives you a panel and nothing underneath. No SSH, no root, no `apt install`.

If your bot needs system packages, a specific ffmpeg build, or a headless browser for scraping, budget €4-6 a month for a small KVM VPS and install it yourself. Both of these hosts are for bots that run inside a language runtime and nothing more.

## Which one should you buy

The rules, in the order most people hit them:

- **One bot, a few hundred servers, cost first:** Sparked Host Basic at $1.00/mo, plus a backup slot if the bot matters. Total around $24 a year.
- **No budget at all, or testing something new:** bot-hosting.net's free tier. Accept the four-day renewal or you will lose the container.
- **Two to four bots, or a bot with a real database:** Starter+ at $3.39/mo, or $33.90 yearly. Pooling and included backups are worth more than the dollar you save on Sparked.
- **A music bot or a sharded bot at 2,500+ servers:** Pro at $8.99/mo brings 8 GB and per-minute backups. Sparked's Ultimate gives 7 GB and 13 bot slots for $10.00/mo with no backups; pick on whether you need the bot count or the snapshots.
- **You need root or system packages:** neither, buy a VPS.

## FAQ

**Does Sparked Host have a free plan?**
No. It runs a 24-hour trial; the cheapest ongoing plan is Basic at $1.00/mo. The free 24/7 option in this comparison is bot-hosting.net's 256 MB tier.

**Is the bot-hosting.net free plan really 24/7?**
The container stays up with no sleep mode. The renewal does not renew itself, though: you confirm it from the dashboard every four days or the plan lapses.

**Can I run several bots on one plan at bot-hosting.net?**
Yes. Free allows one deployment, Starter two, Starter+ four and Pro twelve, with RAM shared between them. Sparked instead caps bots per plan, one on Basic up to thirteen on Ultimate.

**Which is cheaper over a year for a single small bot?**
Sparked Basic at $12.00 a year is the cheapest paid option. Bot-hosting.net's free plan is cheaper still at $0, provided you keep up the four-day renewal.

**Do these prices include tax?**
Bot-hosting.net quotes prices excluding tax and applies VAT or local tax at checkout according to your zone. Sparked does not state it on the plan page, so check the cart total before you pay.

## Before you click buy

Two things to confirm at checkout, whichever host you pick. On bot-hosting.net, check which price zone your account lands in before you compare it with anything else, because a 20% or 40% discount changes the ranking. On Sparked, add the backup slot to the cart and look at the real monthly figure, not the $1.00 headline.

If you are still deciding, start where the risk is lowest: a free 256 MB container costs nothing and tells you within an hour whether your bot runs on this kind of panel at all. 👉 [Open the bot-hosting.net pricing page and start on the free tier](https://bot-hosting.net/pricing?aff=vipgo)
