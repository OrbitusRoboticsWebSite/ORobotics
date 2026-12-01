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

5. Press **I** to open **Inventory** and check the item you chose. Continue toward the statue for the NSF commander objective. Harley Filben is at the north dock. After the commander surrenders, return to UNATCO HQ.

   ![Persona inventory containing the GEP gun awarded by Paul](/guides/deus-ex-tribute/05-inventory.webp)

### Continuing an older save

Use **Load Game** to open an existing island save. If an earlier build played the first radio line and left Paul standing at his post, the updated build can replay the unfinished call when his briefing and the statue mission are still outstanding. A save made during the repaired radio call resumes the transmission on load.

### What was tested

The automated dock run used the retail island map, its collision geometry, navigation network, dialogue and actors. It walked JC from the map start, reloaded during Alex’s transmission, waited for Paul, and verified the chosen weapon and his next order. Separate checkpoint tests used the actual Filben and commander interactions and the HQ exit. Continuous keyboard-and-mouse play from the dock through HQ remains unverified.

The illustrations are offscreen captures of the Mac UI. The first four show individual panels populated with default or retail dialogue data. The inventory was rendered by the rebuilt application using the save produced by the automated dock run.
