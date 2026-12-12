# Deathtoll — End-User License Agreement

Version 1.0 — applies to Deathtoll 0.1.0 and later until replaced.

This End-User License Agreement ("Agreement") is between you (the person or organisation that installs or
uses the software, "you") and the author of Deathtoll ("the Licensor"). It covers the compiled plugin
`Deathtoll-<version>.jar` and its documentation as distributed through the official channels (the product
page https://coolapps.fyi/plugins/deathtoll and the download pages it links to), together "the Software". By
installing or using the Software you accept this Agreement. If you do not accept it, do not install or use the
Software.

The source code is not covered by this Agreement: it is not licensed to you (see `LICENSE`).

## 1. License grant

1.1. **Free tier.** The Licensor grants you a non-exclusive, non-transferable, revocable, royalty-free license to
install and use the Software in its Free tier on any number of Minecraft servers that you operate. In the Free tier,
the Software counts every player's kills and deaths, shows them in the tab list laid out as a scoreboard, keeps them
in a file on your server, offers them to other plugins as placeholders, answers `/deathtoll` and `/deathtoll top`,
and lets you choose what counts and the worlds where it counts.

1.2. **Pro tier.** A Pro license key, obtained by purchasing a subscription or, where the store offers one, a lifetime
license through the Licensor's official store (linked from the product page), unlocks the Pro tier on **one server per
license activation**. The Pro tier adds the clever deaths: when another player causes one of the kinds you turn on, the victim's
score is put back to zero, a line is sent to the chat, a sound is played, the killer is given the items and console
commands you set, and the victim's next clever deaths for the time you set count as ordinary deaths. A key may be active on only as many
servers as its activation limit allows. To move Pro to another server, deactivate the key on the old server first
(`/deathtoll license deactivate`) and then activate it on the new one.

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
Software falls back to the Free tier. Nothing is deleted: your configuration and every score already counted are
kept, and until a valid key is active again the Pro settings are skipped: a clever death is an ordinary death, with no
wiped score, no message, no sound and no reward.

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

## 4. The count

4.1. **What is counted.** A kill is a death the game credits to another player. A clever death is one of the kinds
listed in the configuration that the game, or the Software itself, can tie to another player: who placed the anvil or
broke what held it, who hit, pushed or hooked the victim in the seconds before, whose trident called the lightning,
who set off the bed, whose armour or mace it was. The Software cannot tie every death to a player: a trap, lava or
fire poured by a player, for example, name nobody, are not clever deaths and are counted as the configuration says a
death is counted. Players with the permission `deathtoll.bypass.cooldown` are never in the cooldown.

4.2. **Your rules.** The Software applies the rules in your configuration: what a death is, the worlds that count,
which clever deaths are on, what is wiped, what the message, the sound and the reward are. The console commands of the
reward are yours: the Software runs them as you wrote them, with the names filled in, and you are responsible for what
they do and for what the items given are worth on your server. A sound of a resource pack plays only in the games that
have that pack, which you offer and whose contents are yours.

4.3. **The tab list.** The Software lays the tab list out with the game's own text, measured in the pixels of the
game's default font. It does not promise that the columns line up for a name or a text the default font does not draw,
nor that another plugin that writes to the tab list, a proxy or a mod of a player leaves the layout as it is. With the
TAB plugin installed, the Software leaves the tab list to it.

4.4. **No guarantee.** The Software counts and shows what happens on your server. It is not a replacement for your
staff's judgement, and it does not promise that no player will cheat the count.

## 5. Updates and support

Unless you turn it off (`updates.check: false` in `config.yml`), the Software asks Modrinth for its newer versions
a minute after the server starts and then once a day, and tells your console and the players with `deathtoll.admin`
when one is out. Unless you also turn off `updates.download`, it downloads that version's jar from Modrinth, checks it
against the SHA-512 Modrinth publishes, and puts it in your server's update folder, where the server installs it at its
next restart. It never downloads anything else, and never from anywhere else. The Licensor is not obliged to publish
updates, new features or fixes, nor to keep any feature unchanged. Support is offered on a best-effort basis by e-mail
to support@coolapps.fyi.

## 6. Your data

The Software keeps these files on **your** server, in the `plugins/Deathtoll` folder: its configuration, its messages
and a small state file (a random identifier of the installation); and `stats.yml`, with, for every player it has seen,
the UUID the server gives them, the name they had last, their kills, deaths, kill streak, clever kills, clever deaths
and when their cooldown ends. `/deathtoll reset` puts a player's counters back to zero, and deleting their lines from
`stats.yml` with the server stopped removes them. With a Pro key, a copy of the key and the result of the last license check live in the `.coolapps/deathtoll`
folder of **your** server, so that a world reset does not take the license away. The rest (who hit, pushed or hooked whom in the
last seconds, who placed which anvil, who set off which bed) lives only in memory for a minute at most. The Licensor does not receive any of
these files. You are the controller of the data processed by the Software on your server and are responsible for
informing your players and for meeting the legal obligations that apply to you.

**Requests to other services.** The Software contacts Modrinth as described in section 5 and, with a Pro key, the
license provider as described in section 3.3. Like any web request, each request reaches its destination from your
server's IP address. The requests never contain anything about your players.

**Usage statistics.** Unless you turn it off, the Software sends the Licensor a small anonymous usage report about a
minute after the server starts and then once an hour (to `https://coolapps.fyi/api/telemetry`): a random
identifier created for the report, the name and version of the Software, the server software, the versions of
Minecraft and Java, the operating system, the server port, the number of players online, the player limit, the
number of different players who joined in the last 24 hours, the language, the license tier and provider, and the
uptime. It never contains player names, UUIDs or IP addresses, kills, deaths, or anything about your worlds. The
Licensor receives your server's IP address and country with each report and uses the reports only to know how many
servers run the Software and on which versions, to support it and plan its development, as described in the privacy
policy at https://coolapps.fyi/privacy/. You can see the last report with `/deathtoll telemetry` and turn the reports
off at any time with `telemetry.enabled: false` in `config.yml`.

## 7. Third-party software

The compiled plugin bundles no third-party libraries.

## 8. Disclaimer of warranty

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NON-INFRINGEMENT. THE SOFTWARE APPLIES THE RULES YOU CONFIGURE: WHICH PLAYERS ARE PROTECTED, WHICH KILLS COUNT AND
WHAT HAPPENS TO A KILLER REMAIN YOUR DECISION.

## 9. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, IN NO EVENT SHALL THE LICENSOR BE LIABLE FOR ANY INDIRECT,
INCIDENTAL, SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGES, OR FOR ANY LOSS OF DATA, WORLDS, ITEMS, PROFITS, PLAYERS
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
