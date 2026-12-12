# Blocktown — End-User License Agreement

Version 1.8 — applies to Blocktown 0.1.0 and later until replaced.

This End-User License Agreement ("Agreement") is between you (the person or organisation that installs or
uses the software, "you") and the author of Blocktown ("the Licensor"). It covers the compiled plugin
`Blocktown-<version>.jar` and its documentation as distributed through the official channels (the product page
https://coolapps.fyi/plugins/blocktown and the download pages it links to), together "the Software". By
installing or using the Software you accept this Agreement. If you do not accept it, do not install or use the
Software.

The source code is not covered by this Agreement: it is not licensed to you (see `LICENSE`).

## 1. License grant

1.1. **Free tier.** The Licensor grants you a non-exclusive, non-transferable, revocable, royalty-free
license to install and use the Software in its Free tier on any number of Minecraft servers that you
operate. The Free tier builds squares, rectangles and circles from 16 to 64 blocks a side, at one or two blocks a
metre, up to three builds a day per server.

1.2. **Pro tier.** A Pro license key, obtained by purchasing a subscription or a lifetime license through
the Licensor's official store (linked from the product page), unlocks the Pro tier on **one server per license
activation**. The Pro tier builds up to 1,024 blocks a side (in parts, one after the other, past 256) and up to five
blocks a metre, removes the daily limit on builds and adds
gradients of blocks, `/blocktown redo`, shaped roofs, detailed facades, more kinds of trees, furnished rooms inside
the buildings, and doors, balconies, awnings, street lamps and crossings. A key
may be active on only as many servers as its activation limit allows. To move Pro to another server, deactivate the
key on the old server first (`/blocktown license deactivate`) and then activate it on the new one.

1.3. A license key is personal to the purchaser. You may not share, publish, resell or transfer a license
key, except together with the server it is activated on when that server changes owner.

## 2. Restrictions

You may not, and may not allow anyone else to:

1. redistribute, sell, rent, lease, sublicense or publish the Software or any modified copy of it, in
   whole or in part, through any channel other than linking to the official download pages;
2. decompile, disassemble or reverse engineer the licensing or license validation mechanisms of the Software,
   or modify, patch, bypass or disable them or the limits of the Free tier, or use the Software in a way that gets
   around those limits or unlocks Pro features without a valid license key;
3. remove or alter copyright notices, the EULA, the map data credit, or the Software's identification of its
   author;
4. use the Software to collect, store or process personal data in breach of the law that applies to you
   (see section 7).

Nothing in this section restricts rights that applicable law grants you and that cannot be waived by
contract.

## 3. Map data

3.1. The Software builds from OpenStreetMap data, © OpenStreetMap contributors, available under the Open Database
License (https://www.openstreetmap.org/copyright). The Licensor does not own that data and grants you no rights to
it: your use of it, and of the builds made from it, is governed by the Open Database License. In particular,
when you show or share a build publicly (on a public server, in a video, a picture or a download), credit it
with "Map data © OpenStreetMap contributors" where people can see it.

3.2. For each build the Software reads the data of that place from the Licensor's world map file, a database made
from OpenStreetMap and served from `https://maps.coolapps.fyi` (the address in `map-data.file` of `config.yml`). The
Licensor offers that file as is: it is a copy of OpenStreetMap made on a given date, and the Licensor may update,
move or stop offering it. When the file cannot be read, or `map-data.file` is empty, the Software asks a map
server (an Overpass API server) instead: the servers listed in `map-data.servers` of `config.yml`, by default
public servers run by third parties. Those
servers are not the Licensor's, and the Licensor does not control or guarantee them: they may be slow, refuse a
request or stop working, and their own usage policies apply to the requests your server makes. You are
responsible for choosing servers whose policies allow your use.

3.3. OpenStreetMap is made by volunteers. The data may be incomplete, out of date or wrong, and a build shows
only what the data says.

3.4. Monuments. A build that reaches a famous statue of the Licensor's monument library builds that statue too: blocks
the Licensor made from a third-party 3D model published under a Creative Commons licence (CC BY 4.0 or CC0), served
from `https://maps.coolapps.fyi/monuments/` and, for some, included in the Software (`monuments` in `config.yml`;
`false` keeps only those included). The Licensor does not own those models: each one belongs to its author and is
used under its licence, which names the author, the model and the licence; the Software says them after a build that
has the statue. When you show or share such a build publicly, credit the model the same way where people can see it.
The Licensor offers the library as is and may update, change or remove any statue in it.

## 4. Pro subscriptions and lifetime licenses

4.1. **Subscription.** A Pro subscription is billed in advance for each billing period by the store.
The key stays valid while the subscription is active. When you cancel, the key stays valid until the end
of the period already paid. When the subscription ends or a payment fails, the key stops validating and the
Software falls back to the Free tier. Nothing is deleted: your worlds, the builds already made and your
configuration are kept, and new builds are made in the Free tier until a valid key is active again.

4.2. **Lifetime.** A lifetime license is a one-time purchase whose key does not expire. It includes all
future updates of the Software that are published while the Software is offered.

4.3. **Validation.** The Software contacts the license provider in the background to validate the key
(when it is activated, when the server starts and about every 12 hours). If the provider cannot be reached, the
Software keeps the last known tier for a grace period of 7 days, which never extends a subscription past the end
of the period already paid. For this purpose the Software sends the license key, the Licensor's organization
identifier at the license provider (which the provider requires) and, on activation, an instance label made of a
hash of the random identifier of the usage report, or, on later checks, the activation identifier the provider
assigned; no player data is sent.

4.4. **Prices.** Prices are those shown in the store at the time of purchase. The Licensor may change
prices for future purchases and renewals; changes never affect a billing period already paid.

4.5. **Refunds.** If the Software does not work on your server and support could not solve the problem,
you may ask for a full refund within 14 days of purchase, by e-mail to support@coolapps.fyi. Monthly
subscriptions can be cancelled at any time: cancelling stops future renewals, and the billing period in
progress is not refunded. Refunds are processed by Polar, the merchant of record, as described at
https://coolapps.fyi/refunds/. This does not limit any right you have under mandatory consumer-protection law.

## 5. Your world

The Software changes your world: a build replaces every block inside its square, rectangle or circle and its border,
from three blocks below the street level you choose up to the highest block above it. Before a build, the Software keeps a copy of
what it will replace, and `/blocktown undo` puts the last build of each world back. The blocks are kept in a file
until that undo or the next build in the same world; the contents of chests, signs and other block entities are
kept in memory only, so an undo after a server restart puts back the blocks but not those contents. Keep backups
of any world you care about before you build in it.

## 6. Updates and support

Unless you turn it off (`updates.check: false` in `config.yml`), the Software asks Modrinth for its newer versions
a minute after the server starts and then once a day, and tells your console and the players with `blocktown.admin`
when one is out. Unless you also turn off `updates.download`, it downloads that version's jar from Modrinth, checks it
against the SHA-512 Modrinth publishes, and puts it in your server's update folder, where the server installs it at its
next restart. It never downloads anything else, and never from anywhere else. The Licensor is not obliged to publish updates, new features or fixes, nor to keep any
feature unchanged. Support is offered on a best-effort basis by e-mail to support@coolapps.fyi.

## 7. Your data

The Software keeps only its configuration and small state files (the number of builds made today, the undo
copies, a random identifier of the installation, where its builds are and, for each player standing in one, the
player's UUID and the game mode they had before, to give it back when they leave) in the `plugins/Blocktown` folder on
**your** server and, with a Pro key, a copy of the key and the result of the last license check in the
`.coolapps/blocktown` folder of **your** server, so that a world reset does not take the license away. The
Licensor does not receive them. You are the controller of the data processed by the Software on your server and
are responsible for informing your players and for meeting the legal obligations that apply to you.

**Map requests.** Each build asks for the parts of the world map file described in section 3.2 that cover its
place, which shows roughly where the build is (to within a kilometre or two), with the name and version of the
Software. The file is served by Cloudflare, which processes these requests to deliver it; the Licensor does not
store them. When the Software asks a map server instead, it sends that server the coordinates of the corners of a
square a little bigger than the build, and the name and version of the Software. When a build is given a Google
Maps share link (`maps.app.goo.gl`), the Software opens that link to read where it leads, sending only the link and
the name and version of the Software. Unless `monuments` is `false`, the Software reads the list of the monument
library (section 3.4) from `maps.coolapps.fyi` at start and once a day, and each statue's file the first time a build
needs it, sending only the name and version of the Software. With a Pro key, the Software also contacts the license
provider as described in section 4.3. Like any web request, each request reaches its destination from your server's IP address. The
requests never contain anything about your players.

**Usage statistics.** Unless you turn it off, the Software sends the Licensor a small anonymous usage report about a
minute after the server starts and then once an hour (to `https://coolapps.fyi/api/telemetry`): a random
identifier created for the report, the name and version of the Software, the server software, the versions of
Minecraft and Java, the operating system, the server port, the number of players online, the player limit, the
number of different players who joined in the last 24 hours, the language, the license tier and provider, and the
uptime. It never contains player names, UUIDs or IP addresses, or the places you build. The Licensor receives
your server's IP address and country with each report and uses the reports only to know how many servers run the
Software and on which versions, to support it and plan its development, as described in the privacy policy at
https://coolapps.fyi/privacy/. You can see the last report with `/blocktown telemetry` and turn the reports off
at any time with `telemetry.enabled: false` in `config.yml`.

## 8. Third-party software

The compiled plugin bundles no third-party libraries. The map data credit is in `NOTICE.txt` in the jar.

## 9. Disclaimer of warranty

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NON-INFRINGEMENT. A build is made from map data that may be wrong or missing, and it replaces blocks in your
world: whether, where and when to build remains your decision.

## 10. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, IN NO EVENT SHALL THE LICENSOR BE LIABLE FOR ANY INDIRECT,
INCIDENTAL, SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGES, OR FOR ANY LOSS OF DATA, WORLDS, BUILDS, PROFITS,
PLAYERS OR REVENUE, ARISING OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THIS AGREEMENT. THE LICENSOR'S TOTAL
LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID FOR THE SOFTWARE IN THE TWELVE MONTHS BEFORE THE EVENT THAT
GAVE RISE TO THE CLAIM.

## 11. Termination

This Agreement ends automatically if you breach it. When it ends you must stop using the Software and
delete every copy. Sections 2, 3, 7, 9, 10 and 12 survive termination. A Pro license key used in breach of this
Agreement may be deactivated without refund.

## 12. General

12.1. This Agreement is the entire agreement between you and the Licensor about the Software and replaces
any earlier statement about it.

12.2. If a provision of this Agreement is held unenforceable, it is limited to the minimum extent necessary
and the rest of the Agreement stays in force.

12.3. The Licensor may publish a new version of this Agreement with a new release of the Software; the
version shipped with the release you install applies to that release.

12.4. Governing law and venue: this Agreement is governed by the laws of the Argentine Republic. Any dispute
arising out of or in connection with it is subject to the ordinary courts of the Autonomous City of Buenos
Aires (Capital Federal), Argentina, without prejudice to mandatory consumer-protection rules that apply to you.
