# Legality & Risks

Last Update: November 2nd, 2026 - All statements are checked on the day this document was last updated. [The EULA can change, and you accept the new version on your next access to the game](https://www.warframe.com/en/eula) (Section 17, EU and UK residents get 30 days notice under Schedule A-1). Detection can change with any game update.

## What Merframe does and does not do

Merframe reads game memory and the `EE.log` the game writes to your file system. This inherently sounds like a scary statement. To make a long story short: The same rules apply to every Warframe third-party app. [Since 2023, reading memory is not a specific clause](https://web.archive.org/web/20181230211511/https://www.warframe.com/eula) (2017 EULA, Section 2(h), names "areas of RAM") and generally falls under collecting information about the game by any means now.

**TL;DR If you are not comfortable with that, don't use any third-party app.** All further information seekers may find everything they need or are concerned with below.

### What it does not do

Merframe does not write to or inject into the process - [Windows Source](https://github.com/akshualy/Merframe/blob/main/crates/wf-mem/src/windows.rs) (only PROCESS_QUERY_INFORMATION and PROCESS_VM_READ is requested)/[Linux Source](https://github.com/akshualy/Merframe/blob/main/crates/wf-mem/src/linux.rs) (`/proc/<pid>/mem` is opened read-only). There is no input automation and no calls to DE's API except the public worldState. Merframe does not upload game or account data to third parties. All third parties are listed under [Privacy in the README](https://github.com/akshualy/Merframe#privacy).

Memory holds way more than the game shows to a user. Merframe only displays what a player could also work out by hand from what the game shows them. If it can be done with pen and paper, Merframe may show it.

## Warframe Terms of Use & EULA

The [current EULA (Last Update July 6th 2023)](https://www.warframe.com/en/eula) forbids among other things the following in Section 7:

> use, or provide, any unauthorized third-party programs that intercept, emulate, or redirect any communication between the Services and us or that collect information about the Game

and in the same list covers "third party program add-ons". Merframe reads the inventory the game just received and reads what the game displays. This falls under "intercept" and "collect information". "Provide" in the EULA also includes distributing Merframe, which applies to the maintainers.

This is virtually any Warframe third-party application. A public way to get authorized does not exist to our knowledge. The [2013](https://web.archive.org/web/20160107174356/https://warframe.com/eula) through [2017](https://web.archive.org/web/20181230211511/https://www.warframe.com/eula) to 2023 EULA had the statement "Digital Extremes may [...] allow the use of specified third party user interfaces". The 2023 rewrite no longer has this sentence.

Further clauses apply and have, to our knowledge, never been enforced against a tool:
- DE licenses you to "access and use the Services, including any Content, for your personal entertainment purposes leveraging only the functionality of the Game and Services" (EULA, Section 6, License Grant). Merframe and other companion apps fall outside of that since they are not a feature the game has.
- Reverse engineering is forbidden "except as otherwise permitted by applicable local law" (EULA, Section 7). Developing Merframe involved reverse engineering by a person residing in the European Union and was done through observing the running game. In the EU, observing a program you are licensed to run is [a statutory right that a contract can not remove](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32009L0024) (Directive 2009/24/EC, Art. 5(3) and Art. 8). This only covers the reverse-engineering clause for the developer and does not change anything about the "collect information" clause of the EULA. Contributors outside of the EU should check their own law or precedents before working on the memory aspects of Merframe.
- To "collect or store any information that could be used to identify an individual [...] from other users of the Services without their express permission" (EULA, Section 7) is forbidden. The trade log stores your trade partner's name. We ask you to not publish usernames alongside your trade history.

Regardless of any specific clause, [EULA Section 21](https://www.warframe.com/en/eula) (Termination) and [Terms of Use Section 11](https://www.warframe.com/en/terms) (Account Termination) both allow Digital Extremes to terminate your account at any time, for any reason or none at all. Termination means the loss of all of your purchases with no refund (EULA, Section 21: "Except to the extent required by law, all payments and fees are non-refundable under all circumstances"). Appeals are to be made through the official support ticket system. Disputes go to arbitration in Singapore (EULA, Section 22). Residents of the EU and UK may instead go to the English courts, and EU residents to the courts of their home country (EULA, Schedule A-1, Additional Terms for Residents of EU and UK). US residents have their own Schedule A-2.

DE's policy page ([Third-Party Software and You](https://support.warframe.com/hc/en-us/articles/360030014351-Third-Party-Software-and-You), last edited April 13th, 2026) refuses to publish an allowed or banned list of software on purpose. The stated rule is "If you use external software in conjunction with Warframe, then you do so at your own risk". "Hefty and final" bans apply to altering game files, cheating, exploiting and AFK farming. The EULA defines Cheating as granting one user an unfair advantage over other users (Section 8, Ownership of the Services). Merframe internalizes this with the "pen and paper" rule above.

## Anticheat

We found no code in the current game client that could lead to an automatic ban for running Merframe. This is an observational statement, not a guarantee and can change with any game update.

### Memory read detection

The game client has no observed kernel driver. On Windows the game does not use the functions that would list other processes reading its memory. On Linux the detection of what Merframe does is not practical and not observed. The game runs inside of Wine and thus has limited awareness of other processes on the machine.

### Process name detection

A [list of blacklisted process names exists on Windows](https://forums.warframe.com/topic/44016-the-anti-cheating-system-a-guide-support-and-information/) (community guide, 2013, may be outdated), but Merframe is not known to be on it. By DE's own description in the policy page above, a program lands on this list when it "is then discovered to be the source of a future exploit". Exposure to this grows with user count and is increased by the project being open-sourced (meaning that malicious forks that continue using the Merframe name may alter the memory actions taken and do something that will cause DE to ban the name for everyone).

In the worst case: [A false positive ban stays in place until the support ticket is processed](https://support.warframe.com/hc/en-us/articles/360030014351-Third-Party-Software-and-You).

## Who is risking what

- You, the users, risk your account under the clauses above
- We, the maintainers, risk the "provide" clause and DE's legal attention. DE's legal actions on record have all targeted copies of its code or server emulation, see what DE has enforced so far at the bottom. Merframe contains no game code or script content outside of publicly observable names.

## AlecaFrame

AlecaFrame uses Overwolf, which then in turn reads game memory. This is not officially documented, but independent analysis ([WFHelper FAQ](https://wfhelper.com/faq), [Deftera186's Aleca on Linux notes](https://gist.github.com/Deftera186/b589b9147694484e772ab7e164402d20)) and our own inspection of `gep_warframeext.dll` show that process memory is opened and scanned for inventory data. This is what Merframe does as well.

There is a commonly misquoted statement by DE in [their forum post on the 23rd August of 2022](https://forums.warframe.com/topic/1320042-third-party-software-and-you/). DE's involvement with Overwolf "is simply that we've had conversations to ensure that Warframe's EULA and ToS are not being breached in any way", and the "at your own risk" rule applies to Overwolf apps as to all other third-party software. This means that there is no publicly known special treatment for or cooperation with Overwolf developers.

The previous whitelist statement of the EULA confused people into misquoting it. There is no signature whitelist or other form of whitelist in the game client as of today.

All clauses that apply to AlecaFrame also apply to Merframe. A potential exception is the "for the benefit of any third party" (EULA, Section 7, First Bullet) clause. Overwolf and thus AlecaFrame run on an ad-funded platform. Treat this as an interpretation, not a fact.

## All other tools

[WFinfo](https://github.com/WFCD/WFinfo) or [Cephalon Cuda](https://www.nexusmods.com/warframe/mods/12) are lower in exposure/risk than Merframe, as they only screenshot and read `EE.log`.
[WFHelper](https://wfhelper.com/faq) is higher in exposure/risk as they read the current account session token (account id and nonce) from memory and then request the inventory from DE's API as the client would.

## What DE has enforced

This is a clearer indication of what DE allows and does than any speculation.

- [2017](https://www.pcgamesn.com/warframe/warframe-close-voidglitch-repository): Cease & Desist against VoiD_Glitch datamine, plus ~35 account bans for people who used the data for trade scams and item forgery
- [2024](https://github.com/github/dmca/blob/master/2024/07/2024-07-15-wargrame.md): DMCA takedown of a decrypted dump of the game's internal encrypted scripts
- [2025](https://github.com/github/dmca/blob/master/2025/01/2025-01-31-warframe.md): DMCA takedown of SpaceNinjaServer (also known as OpenWF), a server emulator. [Counter-noticed](https://github.com/github/dmca/blob/master/2025/02/2025-02-12-warframe-counternotice.md), not pursued by DE and [still online today](https://github.com/spaceninjaserver/SpaceNinjaServer).

Account bans for read-only tools are not documented. This is absence of evidence and should not be treated as proof of exemption. DE does not name programs in ban notices, so banned players cannot show which program banned them, nor which program did not.