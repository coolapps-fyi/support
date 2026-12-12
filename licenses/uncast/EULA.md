# Uncast — End-User License Agreement

Version 1.0 — applies to Uncast 0.1.0 and later until replaced.

This End-User License Agreement ("Agreement") is between you (the person or organisation that installs or
uses the software, "you") and the author of Uncast ("the Licensor"). It covers the compiled plugin
`Uncast-<version>.jar` and its documentation as distributed through the official channels (the product
page https://coolapps.fyi/plugins/uncast and the download pages it links to), together "the Software". By
installing or using the Software you accept this Agreement. If you do not accept it, do not install or use the
Software.

The source code is not covered by this Agreement: it is not licensed to you (see `LICENSE`).

## 1. License grant

1.1. **Free tier.** The Licensor grants you a non-exclusive, non-transferable, revocable, royalty-free license to
install and use the Software in its Free tier on any number of Minecraft servers that you operate. In the Free tier,
the lava every player pours from a bucket follows the same limits (section 4).

1.2. **Pro tier.** A Pro license key, obtained by purchasing a subscription or, where the store offers one, a lifetime
license through the Licensor's official store (linked from the product page), unlocks the Pro tier on **one server per
license activation**. The Pro tier uses different limits for each rank of the player who pours the lava (a LuckPerms group,
or the permission `uncast.rank.<rank>`), and runs the commands you configure after repeated tries. A key may be active
on only as many servers as its activation limit allows. To move Pro to another server, deactivate the key on the old
server first (`/uncast license deactivate`) and then activate it on the new one.

1.3. A license key is personal to the purchaser. You may not share, publish, resell or transfer a license
key, except together with the server it is activated on when that server changes owner.

## 2. Restrictions

You may not, and may not allow anyone else to:

1. redistribute, sell, rent, lease, sublicense or publish the Software or any modified copy of it, in
   whole or in part, through any channel other than linking to the official download pages;
2. decompile, disassemble or reverse engineer the licensing or license validation mechanisms of the Software,
   or modify, patch, bypass or disable them or the limits of the Free tier, or use the Software in a way that gets
   around those limits or unlocks Pro features without a valid license key;
3. remove or alter copyright notices, the EULA or the Software's identification of its author;
4. use the Software to collect, store or process personal data in breach of the law that applies to you
   (see section 6).

Nothing in this section restricts rights that applicable law grants you and that cannot be waived by
contract.

## 3. Pro subscriptions and lifetime licenses

3.1. **Subscription.** A Pro subscription is billed in advance for each billing period by the store.
The key stays valid while the subscription is active. When you cancel, the key stays valid until the end
of the period already paid. When the subscription ends or a payment fails, the key stops validating and the
Software falls back to the Free tier. Nothing is deleted: your configuration is kept, and until a valid key is active
again every player's lava follows the general limits and no command of `actions` runs.

3.2. **Lifetime.** A lifetime license, where the store offers one, is a one-time purchase whose key does not
expire. It includes all future updates of the Software that are published while the Software is offered.

3.3. **Validation.** The Software contacts the license provider in the background to validate the key
(when it is activated, when the server starts and about every 12 hours). If the provider cannot be reached, the
Software keeps the last known tier for a grace period of 7 days, which never extends a subscription past the end
of the period already paid. For this purpose the Software sends the license key, the Licensor's organization
identifier at the license provider (which the provider requires) and, on activation, an instance label made of a
hash of the random identifier of the usage report, or, on later checks, the activation identifier the provider
assigned; no player data is sent.

3.4. **Prices.** Prices are those shown in the store at the time of purchase. The Licensor may change
prices for future purchases and renewals; changes never affect a billing period already paid.

3.5. **Refunds.** If the Software does not work on your server and support could not solve the problem,
you may ask for a full refund within 14 days of purchase, by e-mail to support@coolapps.fyi. Subscriptions can be
cancelled at any time: cancelling stops future renewals, and the billing period in progress is not refunded.
Refunds are processed by Polar, the merchant of record, as described at https://coolapps.fyi/refunds/. This does
not limit any right you have under mandatory consumer-protection law.

## 4. What the Software stops

4.1. **Lava from buckets.** The Software watches the lava that a player or a dispenser pours from a bucket. It stops
that lava from falling further than the configured number of blocks below where it was poured (a chain of buckets
poured next to each other counts from the highest one), and from covering more than the configured number of blocks;
a bucket emptied where its lava would fall further than that stays full. Lava the world made, and lava placed by
commands, other plugins or world editors, is never touched.

4.2. **No guarantee.** The Software makes lava casts harder; it does not promise to stop every one, nor every other
way of damaging a build. Lava poured while the Software was not running, or forgotten because `lava.dat` was deleted,
counts as natural. The limits may also stop lava you meant to pour: that is what `uncast.bypass` and, in the Pro tier,
the ranks are for. You choose the limits and are responsible for them.

4.3. **Alerts and actions.** When lava is stopped, the Software tells the console and your staff, through ChatShield's
staff alerts when ChatShield is installed on your server, or to the players with `uncast.alerts`. The alerts name the
player and the place. In the Pro tier, the commands you set under `actions` run from your server's console after
repeated tries; you are responsible for those commands and their effects.

## 5. Updates and support

Unless you turn it off (`updates.check: false` in `config.yml`), the Software asks Modrinth for its newer versions
a minute after the server starts and then once a day, and tells your console and the players with `uncast.admin`
when one is out. Unless you also turn off `updates.download`, it downloads that version's jar from Modrinth, checks it
against the SHA-512 Modrinth publishes, and puts it in your server's update folder, where the server installs it at its
next restart. It never downloads anything else, and never from anywhere else. The Licensor is not obliged to publish
updates, new features or fixes, nor to keep any feature unchanged. Support is offered on a best-effort basis by e-mail
to support@coolapps.fyi.

## 6. Your data

The Software keeps its configuration, its messages, a small state file (a random identifier of the installation)
and `lava.dat` in the `plugins/Uncast` folder on **your** server and, with a Pro key, a copy of the key and the result
of the last license check in the `.coolapps/uncast` folder of **your** server, so that a world reset does not take the
license away. `lava.dat` lists the lava poured from buckets that is still in your worlds: for each bucket, the world,
the blocks, when it was poured and the name and UUID of the player who poured it; a block is forgotten when it is no
longer lava. The alerts (section 4.3) write the player's name and the place in your server's console log. The
Licensor does not receive those files. You are the controller of the data processed by the Software on your server and
are responsible for informing your players and for meeting the legal obligations that apply to you.

**Requests to other services.** The Software contacts Modrinth as described in section 5 and, with a Pro key, the
license provider as described in section 3.3. Like any web request, each request reaches its destination from your
server's IP address. The requests never contain anything about your players. LuckPerms, when you use it, is another
author's plugin running on your own server; the Software only asks it for the groups of the player who pours lava, to
pick that rank's limits. ChatShield, when you use it, is another plugin of the Licensor running on your own server; the
Software hands it the text of each alert, with the player's name and UUID. Nothing of that leaves your server.

**Usage statistics.** Unless you turn it off, the Software sends the Licensor a small anonymous usage report about a
minute after the server starts and then once an hour (to `https://coolapps.fyi/api/telemetry`): a random
identifier created for the report, the name and version of the Software, the server software, the versions of
Minecraft and Java, the operating system, the server port, the number of players online, the player limit, the
number of different players who joined in the last 24 hours, the language, the license tier and provider, and the
uptime. It never contains player names, UUIDs or IP addresses, or anything about your worlds or the lava in them. The Licensor receives your server's IP address and country with each report and uses the reports only to know how many
servers run the Software and on which versions, to support it and plan its development, as described in the privacy
policy at https://coolapps.fyi/privacy/. You can see the last report with `/uncast telemetry` and turn the reports
off at any time with `telemetry.enabled: false` in `config.yml`.

## 7. Third-party software

The compiled plugin bundles no third-party libraries.

## 8. Disclaimer of warranty

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NON-INFRINGEMENT. THE SOFTWARE PLAYS THE EFFECTS AND SOUNDS YOU CONFIGURE: WHICH ONES, AND TO WHOM, REMAINS YOUR
DECISION.

## 9. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, IN NO EVENT SHALL THE LICENSOR BE LIABLE FOR ANY INDIRECT,
INCIDENTAL, SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGES, OR FOR ANY LOSS OF DATA, WORLDS, PROFITS, PLAYERS
OR REVENUE, ARISING OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THIS AGREEMENT. THE LICENSOR'S TOTAL
LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID FOR THE SOFTWARE IN THE TWELVE MONTHS BEFORE THE EVENT THAT
GAVE RISE TO THE CLAIM.

## 10. Termination

This Agreement ends automatically if you breach it. When it ends you must stop using the Software and
delete every copy. Sections 2, 6, 8, 9 and 11 survive termination. A Pro license key used in breach of this
Agreement may be deactivated without refund.

## 11. General

11.1. This Agreement is the entire agreement between you and the Licensor about the Software and replaces
any earlier statement about it.

11.2. If a provision of this Agreement is held unenforceable, it is limited to the minimum extent necessary
and the rest of the Agreement stays in force.

11.3. The Licensor may publish a new version of this Agreement with a new release of the Software; the
version shipped with the release you install applies to that release.

11.4. Governing law and venue: this Agreement is governed by the laws of the Argentine Republic. Any dispute
arising out of or in connection with it is subject to the ordinary courts of the Autonomous City of Buenos
Aires (Capital Federal), Argentina, without prejudice to mandatory consumer-protection rules that apply to you.
