# Legality & Risks

Last Update: October 15th, 2026 - All statements are true on the day this document was last updated.

## What Merframe does and does not do

Merframe reads game memory and the EE.log on your file system. This inherently sounds like a scary statement. To make a long story short: If you are very concerned, don't use it - but also don't use AlecaFrame or any other third-party apps.

Merframe does not write to or inject into the process. There is no input automation and no calls to DE's API except the public worldState. Merframe does not upload any data to third parties.

## Warframe Terms of Use & EULA

The current EULA (Last Update July 6th 2023) explicitly forbids the following in Section 7:

> [...] unauthorized third-party programs [...] that collect information about the Game [...]

This is virtually any Warframe third-party application, a public way to get authorized does not exist to our knowledge. The 2013 to 2023 EULA had the statement "Digital Extremes may [...] allow the use of specified third party user interfaces". The 2023 rewrite no longer does.

Regardless of this specific statement, TOS and EULA both carry clauses that allow DE to terminate your account for any reason they deem fit.

## Anticheat

There is no mechanism that exists in the current game client that allows an automatic ban by just using Merframe.

### Memory read detection

The game could but does not check for memory reading on Windows. On Linux the detection of what Merframe does is not possible because the game runs inside Wine and cannot see processes outside it.

### Process name detection

A list of blacklisted process names exists on Windows, but Merframe is unlikely to be on it due to being new.

In the worst case: A false positive ban stays in place until the support ticket is processed.

## AlecaFrame

AlecaFrame uses Overwolf, which then in turn reads game memory.

There is a commonly misquoted statement by DE. The correct statement is that there were "conversations to ensure the EULA is not breached", and that the app is to be used "at your own risk".

The previous whitelist statement of the EULA confused people into misquoting it. There is no signature whitelist or other form of whitelist in the game client as of today.

All clauses that apply to AlecaFrame also apply to Merframe, with the exception that AlecaFrame and Overwolf also run on an ad-funded platform and upload screen crops and account statistics to their own servers.

## All other tools

WFinfo or Cephalon Cuda are lower in exposure/risk than Merframe, as they only screenshot and read EE.log.
WFHelper is higher in exposure/risk as they read the current account session token from memory and then call DE's internal inventory snapshot endpoint as the client.

## What DE has enforced

This is a clearer indication of what DE allows and does than any speculation. DMCAs were issued against internal script dumps (in 2024) and a cease & desist was issued against a datamine project.

Account bans for read-only tools are not documented outside of anecdotes and people claiming they didn't use anything else.