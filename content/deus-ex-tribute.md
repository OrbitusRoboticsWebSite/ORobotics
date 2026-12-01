---
title: "Liberty Island on Mac"
url: "/guides/deus-ex-tribute/"
description: "Start the Deus Ex preservation tribute, meet Paul Denton on the dock, and choose your equipment."
draft: false
---

December 1, 2026 · macOS local development build · Version 0.1.0

## Meet Paul at the dock

1. Open **Deus Ex Tribute** and choose **New Game** from the title menu.

   ![Title panel with New Game as the first button](/guides/deus-ex-tribute/01-title.webp)

2. On **Start New Game**, keep JC Denton’s defaults or choose skills, then click **Start Game** at the bottom right. Watch the intro or press **Escape** to reach Liberty Island.

   ![Character setup with the Start Game button at the bottom right](/guides/deus-ex-tribute/02-new-game.webp)

3. Walk forward along the starting dock with **W** until Alex Jacobson calls. Stop on the dock and let his transmission finish. Paul then runs from his post to meet JC. In the automated dock run he reached speaking distance about 20 seconds after the call finished. If the call has not started, move farther along the dock. If Paul is already beside you, face him and press **E** to talk.

   ![Alex Jacobson’s radio panel tells JC that Paul is coming to the dock](/guides/deus-ex-tribute/03-dock.webp)

4. At **SELECT A RESPONSE**, press **1**, **2**, or **3** for the rifle, GEP gun, or crossbow. You can also use **Tab** to highlight a reply and **Return** to confirm. After the exchange Paul resumes his own orders. Friendly UNATCO troops keep their posts or patrols when they hear JC move nearby.

   ![Paul’s three responses with the second reply, requesting the GEP gun, highlighted](/guides/deus-ex-tribute/04-response.webp)

5. Press **I** to open **Inventory** and check the item you chose.

   ![Persona inventory containing the GEP gun awarded by Paul](/guides/deus-ex-tribute/05-inventory.webp)

## Reach the commander and return to HQ

1. Walk to the **North Dock** and speak to **Harley Filben** to get the key to the statue entrance. On the way, count the shots if an NSF guard fires a pistol at you. After six rounds, that guard pauses for about 2.8 seconds to reload. At the statue, face the entrance doors and press **E** to open them.
2. Climb the stairs inside the statue. When you reach the ladder, face it and hold **W** to climb. At the top, speak to the **NSF commander** to take his surrender.
3. Open **Inventory**, then select **Goals/Notes**. When the statue objective is crossed out and **Return to UNATCO HQ and report to Manderley** appears, descend the statue and head for UNATCO HQ. Walk through the blast doors and follow the tunnel underground to enter headquarters.

   ![Goals/Notes shows the statue and Filben objectives crossed out and the return to UNATCO HQ as the active objective](/guides/deus-ex-tribute/06-goals.webp)

### Continuing an older save

Use **Load Game** to open an existing island save. If an earlier build played the first radio line and left Paul standing at his post, the updated build can replay the unfinished call when his briefing and the statue mission are still outstanding. A save made during the repaired radio call resumes the transmission on load. If Paul previously stopped below the raised dock, wait on the dock while he comes around to you. In a copy of a save with this problem, Paul reached JC about 16 seconds after the call issued his approach order.

### What was tested

Automated runs on the retail map walked JC from the start, reloaded during Alex’s call, and waited for Paul. Both a new game and a copy of a previously stalled save awarded one rifle, one GEP gun, or one crossbow in separate runs of the three replies. Paul resumed his wandering order after each exchange. In a Mac game session, loading the old save played Alex’s radio with subtitles. Paul approached while JC stood still, and choosing the second reply awarded the GEP gun.

From checkpoints earned along the route, automated movement and combat took JC to Filben, through the locked statue doors, up the stairs and ladder to the commander, and back down to the underground HQ entrance. From there the Mac game session loaded UNATCO HQ with the surrender recorded and the goal to report to Manderley still active. A continuous keyboard-and-mouse playthrough in the live window remains unverified.

The illustrations are offscreen captures of the Mac UI. The first four show individual panels populated with default or retail dialogue data. The rebuilt application rendered Inventory from the dock save and Goals/Notes from the save made after the commander surrendered.
