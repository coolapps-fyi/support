# Skyfi — End-User License Agreement

Version 1.0 — applies to Skyfi 1.0.0 and later until replaced.

This End-User License Agreement ("Agreement") is between you (the person or organisation that installs or
uses the software, "you") and the author of Skyfi ("the Licensor"). It covers the compiled plugin
`Skyfi-<version>.jar`, the resource pack it carries and offers to your players, and its documentation as distributed
through the official channels (the product page https://coolapps.fyi/plugins/skyfi and the download pages it links
to), together "the Software". By installing or using the Software you accept this Agreement. If you do not accept it,
do not install or use the Software.

The source code is not covered by this Agreement: it is not licensed to you (see `LICENSE`).

## 1. License grant

1.1. **Free.** The Licensor grants you a non-exclusive, non-transferable, revocable, royalty-free license to install
and use the Software on any number of Minecraft servers that you operate. The Software has no paid tier and no license
key: every feature is included.

1.2. **Your players.** The players of your servers may use the resource pack the Software offers them, in their own
game and only while they play on a server that runs the Software.

## 2. Restrictions

You may not, and may not allow anyone else to:

1. redistribute, sell, rent, lease, sublicense or publish the Software, its resource pack or any modified copy of
   them, in whole or in part, through any channel other than linking to the official download pages, except that you
   may host the unmodified resource pack on your own web server for your own servers' players, as section 4.3
   describes;
2. remove or alter copyright notices, the credits, the EULA or the Software's identification of its author;
3. use the Software to collect, store or process personal data in breach of the law that applies to you
   (see section 6).

Nothing in this section restricts rights that applicable law grants you and that cannot be waived by
contract.

## 3. No payment

3.1. The Software is offered free of charge. No purchase, subscription or account is needed to use it, and nothing in
it can be bought.

3.2. If the Licensor ever offers paid features, they will come with a new version of the Software and a new version of
this Agreement, and will never take away from the features of a version you already installed.

## 4. The sky

4.1. **What it changes.** The Software offers each player who joins a resource pack. In the game of a player who
accepts it, the pack changes how the sky of worlds with a day and night cycle is drawn: the sky's colours, the sun,
the stars, the Milky Way, galaxies, shooting stars and the Moon. It changes no block, item, entity, sound or rule of
the game, and nothing on your server. A player who does not accept the pack sees the game's own sky.

4.2. **Which games.** The pack draws the sky in Minecraft Java Edition 1.21.11 and newer, up to the newest version
the release you install names on its product page. Other versions, Bedrock Edition and games with mods that replace
the game's shaders (such as shader packs) keep their own sky. A new version of Minecraft can change the game's
shaders; until a release of the Software supports it, that version keeps its own sky. How the sky looks also depends
on each player's graphics hardware and settings.

4.3. **Where the pack is downloaded from.** By default each player's game downloads the pack from the Licensor's site.
You may host the unmodified pack yourself, from the copy the Software leaves in its folder (`sky-pack.zip`), and set
its address in `pack.url`.

4.4. **The time of day.** So that the sky's sun and moon stand where the game puts them, the Software changes the game
time in the time updates your server sends to the games of players who have the pack. It does not change the time of
your worlds, and nothing of it leaves your server.

4.5. **The Moon.** The pictures of the Moon in the pack are made from a photo map of the Moon by NASA's Scientific
Visualization Studio, from Lunar Reconnaissance Orbiter data. NASA does not endorse the Software. Minecraft's art and
code belong to Mojang and Microsoft, and this Agreement grants no right to them.

## 5. Updates and support

Unless you turn it off (`updates.check: false` in `config.yml`), the Software asks Modrinth for its newer versions
a minute after the server starts and then once a day, and tells your console and the players with `skyfi.admin`
when one is out. Unless you also turn off `updates.download`, it downloads that version's jar from Modrinth, checks it
against the SHA-512 Modrinth publishes, and puts it in your server's update folder, where the server installs it at its
next restart. It never downloads anything else, and never from anywhere else. The Licensor is not obliged to publish
updates, new features or fixes, nor to keep any feature unchanged. Support is offered on a best-effort basis by e-mail
to support@coolapps.fyi.

## 6. Your data

The Software keeps only its configuration, its messages, a small state file (a random identifier of the installation)
and a copy of its resource pack in the `plugins/Skyfi` folder on **your** server. It stores nothing about your players:
which players have the pack, and whether they declined it, is kept in memory only while they are online. The Licensor
does not receive those files. You are the controller of the data processed by the Software on your server and are
responsible for informing your players and for meeting the legal obligations that apply to you.

**The resource pack.** The Software tells each player's game where to download the pack: from the Licensor's site
(`coolapps.fyi`), unless you put another address in `pack.url`. Your server sends nothing for it. The player's game
downloads the file, and like every resource pack download its request carries what the game adds to it (the player's
name and UUID and the version of their game) and reaches its destination from the player's IP address. The Licensor
serves the file as it serves the pages of its site and keeps nothing of those requests, as described in the privacy
policy. If you would rather your players' games did not contact the Licensor's site, host the file yourself (section
4.3) or set `pack.offer: false`.

**Requests to other services.** The Software contacts Modrinth as described in section 5. Like any web request, each
request reaches its destination from your server's IP address. The requests never contain anything about your players.
ViaVersion, Geyser and Floodgate, when you use them, are other authors' plugins running on your own server; the
Software only asks them which version of the game a player runs and whether they play Bedrock Edition, and nothing of
that leaves your server.

**Usage statistics.** Unless you turn it off, the Software sends the Licensor a small anonymous usage report about a
minute after the server starts and then once an hour (to `https://coolapps.fyi/api/telemetry`): a random
identifier created for the report, the name and version of the Software, the server software, the versions of
Minecraft and Java, the operating system, the server port, the number of players online, the player limit, the
number of different players who joined in the last 24 hours, the language, the tier (always free) and the uptime. It
never contains player names, UUIDs or IP addresses, or anything about your worlds. The Licensor receives your server's
IP address and country with each report and uses the reports only to know how many servers run the Software and on
which versions, to support it and plan its development, as described in the privacy policy at
https://coolapps.fyi/privacy/. You can see the last report with `/skyfi telemetry` and turn the reports off at any
time with `telemetry.enabled: false` in `config.yml`.

## 7. Third-party material

The compiled plugin bundles no third-party libraries. Its resource pack contains pictures made from NASA imagery
(section 4.5), which is not protected by copyright in the United States; the credit is kept in the pack and on the
product page.

## 8. Disclaimer of warranty

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NON-INFRINGEMENT. THE SKY IS AN ARTISTIC RENDERING: IT IS NOT AN ACCURATE MAP OF THE REAL SKY AND MUST NOT BE USED
FOR NAVIGATION OR ASTRONOMY.

## 9. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, IN NO EVENT SHALL THE LICENSOR BE LIABLE FOR ANY INDIRECT,
INCIDENTAL, SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGES, OR FOR ANY LOSS OF DATA, WORLDS, PROFITS, PLAYERS
OR REVENUE, ARISING OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THIS AGREEMENT. AS THE SOFTWARE IS FREE, THE
LICENSOR'S TOTAL LIABILITY SHALL NOT EXCEED TEN UNITED STATES DOLLARS (USD 10).

## 10. Termination

This Agreement ends automatically if you breach it. When it ends you must stop using the Software and
delete every copy. Sections 2, 6, 8, 9 and 11 survive termination.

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
