# Peek-a-shulker — End-User License Agreement

Version 1.0 — applies to Peek-a-shulker 1.0.0 and later until replaced.

This End-User License Agreement ("Agreement") is between you (the person or organisation that installs or
uses the software, "you") and the author of Peek-a-shulker ("the Licensor"). It covers the compiled plugin
`PeekAShulker-<version>.jar` and its documentation as distributed through the official channels (the product
page https://coolapps.fyi/plugins/peekashulker and the download pages it links to), together "the Software". By
installing or using the Software you accept this Agreement. If you do not accept it, do not install or use the
Software.

The source code is not covered by this Agreement: it is not licensed to you (see `LICENSE`).

## 1. License grant

1.1. **Free tier.** The Licensor grants you a non-exclusive, non-transferable, revocable, royalty-free license to
install and use the Software in its Free tier on any number of Minecraft servers that you operate. In the Free tier,
the tooltip of a shulker box shows everything the box holds, for the players and in the worlds your configuration
chooses.

1.2. **Pro tier.** A Pro license key, obtained by purchasing a subscription or, where the store offers one, a lifetime
license through the Licensor's official store (linked from the product page), unlocks the Pro tier on **one server per
license activation**. The Pro tier also draws a box's real window in its tooltip (the window style, section 4.6),
shows a player their own ender chest on ender chest items, opens a full preview of a box with a click, previews the other containers that carry their contents as an item, and says which
enchantments an enchanted book holds. A key may be active
on only as many servers as its activation limit allows. To move Pro to another server, deactivate the key on the old
server first (`/peekashulker license deactivate`) and then activate it on the new one.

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
again shulker boxes keep their preview and what the Pro tier adds stops showing.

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

## 4. The previews

4.1. **Nothing is written to your items.** The preview is added to the copy of an item that a player's game is sent, on
its way out of your server; the item itself, in the player's inventory, in a chest or anywhere else on your server, is
never changed. To do that the Software adds a handler of its own to each player's connection and reads the server's
own item packets, which are not part of the public plugin API and can change with a new version of Minecraft or of
your server software. Where it cannot do so, the console says it and the tooltips stay as the game shows them.

4.2. **Creative mode.** A creative-mode game sends the items of its own inventory back to the server as it sees them,
preview included. The Software takes its lines off those items before the server reads them. If your server stops
without warning, or the Software is removed, while a creative-mode player holds a box, that box can keep the lines as
ordinary lore; the Software takes them off the next time it runs and that player joins.

4.3. **What a preview shows, and to whom.** A preview shows what an item holds to every player whose game is sent that item
and who has the permission: their own boxes, the boxes in a chest they open, and the boxes another plugin shows them in
a menu. A box whose item hides its contents on purpose stays hidden unless you turn that setting off. Who sees the
previews, where, and of what, is your configuration and your decision.

4.4. **The full preview.** The preview window holds copies of what the box holds. The Software cancels every click and
drag while it is open and closes it before it stops, so that nothing can be taken from it. Another plugin that moves
items out of an open window by itself is outside the Software's control.

4.5. **Each player's game.** The names of the items are written by each player's own game, in its language, on Paper
and the servers made from it; on plain Spigot they are written in English. A Bedrock Edition game (through Geyser)
lists a box's contents its own way, and by default the Software leaves those players' tooltips alone. Where the Software shows pictures of the items, they are sprites of each player's own game, named by a table made from the game's files: the Software contains none of the game's textures, and how a picture looks is each player's game's doing.

4.6. **The window style.** With `style: window`, which is part of Pro, the Software offers each player's game a resource pack: a font. Most of its characters are files of that player's own game. The rest are pictures of blocks, and of other items the game draws with code, as Minecraft shows them in an inventory slot with its default textures. The pack changes no texture, sound or model. Minecraft's art belongs to Mojang and Microsoft, and this Agreement grants no right to it. A player's game uses the pack only if the player accepts it; a player who does not gets another style. How the parts drawn from a player's own game look is that game's doing.

## 5. Updates and support

Unless you turn it off (`updates.check: false` in `config.yml`), the Software asks Modrinth for its newer versions
a minute after the server starts and then once a day, and tells your console and the players with `peekashulker.admin`
when one is out. Unless you also turn off `updates.download`, it downloads that version's jar from Modrinth, checks it
against the SHA-512 Modrinth publishes, and puts it in your server's update folder, where the server installs it at its
next restart. It never downloads anything else, and never from anywhere else. The Licensor is not obliged to publish
updates, new features or fixes, nor to keep any feature unchanged. Support is offered on a best-effort basis by e-mail
to support@coolapps.fyi.

## 6. Your data

The Software keeps only its configuration, its messages and a small state file (a random identifier of the
installation) in the `plugins/PeekAShulker` folder on **your** server and, with a Pro key, a copy of the key and the
result of the last license check in the `.coolapps/peekashulker` folder of **your** server, so that a world reset
does not take the license away. About your players it stores one thing: for a player who turned their own previews
off with `/peekashulker toggle`, a mark that says so, kept with that player's own data on your server. It keeps no
record of what any box or ender chest holds. The Licensor does not receive any of this. You are the controller of the data processed by the Software on your server and
are responsible for informing your players and for meeting the legal obligations that apply to you.

**Requests to other services.** The Software contacts Modrinth as described in section 5 and, with a Pro key, the
license provider as described in section 3.3. Like any web request, each request reaches its destination from your
server's IP address. The requests never contain anything about your players. LuckPerms, Geyser and
Floodgate, when you use them, are other authors' plugins running on your own server: the Software only asks whether a
player has its permissions and whether they play on Bedrock Edition, and nothing of that leaves your server.

**The window style's pack.** With Pro and `style: window`, the Software tells each player's game where to download that
style's resource pack: from the Licensor's site (`coolapps.fyi`), unless you put another address in
`window.pack-url`. Your server sends nothing for it. The player's game downloads the file, and like every resource
pack download its request carries what the game adds to it (the player's name and UUID and the version of their
game) and reaches its destination from the player's IP address. The Licensor serves the file as it serves the pages
of its site and keeps nothing of those requests, as described in the privacy policy. If you would rather your
players' games did not contact the Licensor's site, host the file yourself (a copy is in the `plugins/PeekAShulker`
folder as `window-pack.zip`) or use another style.

**Usage statistics.** Unless you turn it off, the Software sends the Licensor a small anonymous usage report about a
minute after the server starts and then once an hour (to `https://coolapps.fyi/api/telemetry`): a random
identifier created for the report, the name and version of the Software, the server software, the versions of
Minecraft and Java, the operating system, the server port, the number of players online, the player limit, the
number of different players who joined in the last 24 hours, the language, the license tier and provider, and the
uptime. It never contains player names, UUIDs or IP addresses, or anything about your worlds. The Licensor receives your server's IP address and country with each report and uses the reports only to know how many
servers run the Software and on which versions, to support it and plan its development, as described in the privacy
policy at https://coolapps.fyi/privacy/. You can see the last report with `/peekashulker telemetry` and turn the reports
off at any time with `telemetry.enabled: false` in `config.yml`.

## 7. Third-party software

The compiled plugin bundles no third-party libraries.

## 8. Disclaimer of warranty

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NON-INFRINGEMENT. THE SOFTWARE SHOWS YOUR PLAYERS WHAT THE ITEMS THEY ARE SENT HOLD: TO WHOM, AND WHERE, REMAINS YOUR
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
