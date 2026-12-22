---
title: "ROB Viper user manual and RedAgent guide"
url: "/products/rob-viper/guide/"
description: "Test Internet speed on this Mac, read partial results, set up spoken outage alerts and verify event collection after a saved policy access error."
draft: false
---

Updated December 22, 2026 for **ROB Viper 0.8.1 (22)**. Learn to [test Internet speed](#test-internet-speed), [check automatic recovery](#recover-event-collection) or [set up spoken network alerts](#hear-network-alerts). This is a development preview. The public installer is pending.

[Open the illustrated walkthrough](/products/rob-viper/investigations/) for network monitoring, binary review, Codex sharing settings, device identity, investigation plans, recovery, interface-bound speed tests and Wi-Fi capture analysis.

[Download the illustrated manual](/downloads/rob-viper/manual/ROB-Viper-User-Manual-0.8.1-build22.pdf) · [Manual SHA-256](/downloads/rob-viper/manual/SHA256SUMS.txt) · [Manual and screenshot provenance](/downloads/rob-viper/manual/manifest.json) · [Validation record](/downloads/rob-viper/manual/validation.json) · [Build 21 manual (63 pages)](/downloads/rob-viper/manual/ROB-Viper-User-Manual-0.8.1-build21.pdf) · [Build 19 manual (60 pages)](/downloads/rob-viper/manual/ROB-Viper-User-Manual-0.8.1-build19.pdf) · [Earlier November 10 manual (35 pages)](/downloads/rob-viper/manual/ROB-Viper-User-Manual-0.8.1.pdf) · [Security Operations Handbook, PDF and EPUB](/books/rob-viper-security-operations/)

## Test Internet speed

**Wait until meetings and calls finish.** This test can transfer substantial data and slow other devices. Opening the panel and checking the interface use no speed test traffic. Network watch never runs the test automatically.

1. Press **Command–Shift–N** to open **Network Control…**. Click **Speed test…** in the header, which stays visible on **Local network**. You can also use [**Preferences… → Network watch → Speed test…**](/products/rob-viper/investigations/#network-watch).
2. [Check the interface beside **This Mac**](/products/rob-viper/investigations/#speed-ready). Viper uses the Mac’s default active IPv4 interface. If you see **No active path** or the wrong interface, check the Mac’s network connection and click **Refresh path**. A device selected in Local network is never the target.
3. Click **Run speed test** once you’re ready. Apple’s `networkQuality` measures download and upload in sequence for up to 20 seconds plus setup. Choose **Cancel** to stop early. A canceled test leaves no new measurement.
4. [Read the result](/products/rob-viper/investigations/#speed-result). **Download** and **Upload** show megabits per second (Mbps). **Idle latency** measures round-trip time in milliseconds (ms) before the transfer. Check the time next to **Completed**.
5. [Investigate an **Incomplete** result](/products/rob-viper/investigations/#speed-incomplete). A dash means a reading was unavailable. Never count it as zero. If the connection changes or the interface cannot be confirmed, Viper discards the result. Check the connection and refresh the path before retrying.

The result describes this Mac’s Internet connection at that time. It cannot establish another device’s speed, local transfer capacity or the cause of a slowdown. [Review what the test sends and keeps](/products/rob-viper/privacy/#internet-speed-test). For the same panel in a different Mac app, see the [SignalAtlas Workbench preview](/products/signalatlas/workbench/).

## Recover event collection

Open **ROB Viper → Preferences… → Current status**. Check that the installed **System extension** matches your app build. If offered, choose **Update extension** and follow the macOS prompts. The extension handles retries on the Mac, even when you close the app.

1. [Recognize a pending retry](/products/rob-viper/investigations/#policy-waiting). If the extension cannot read its saved policy at startup because access was denied, **Event collection** shows **Stopped** with **Automatic retry scheduled**. The interval increases after each failed attempt from 5 seconds to 15, 30, 60 and 120 seconds, then stays at 300 seconds while access remains denied. **Check blocked by saved policy** means Viper has yet to verify Full Disk Access.
2. [Wait, cancel or retry now](/products/rob-viper/investigations/#policy-stopped). Leave the Mac awake for automatic recovery. Choose **Cancel retry** to stop retries for this service session where management allows. **Start monitoring** tries the saved policy immediately. A missing file after a read error, invalid rules or unsafe file permissions need attention. Preserve the rules and contact your administrator if access stays blocked.
3. [Confirm live collection](/products/rob-viper/investigations/#policy-restored). Look for **Verified by active client**, **Collecting** and **Writing events**. Check that the logged count increases during normal activity and review queue drops and write failures. The screenshots use simulated events. The saved mode determines whether Viper audits or enforces rules on your Mac.

A successful retry restores monitoring going forward. Viper cannot reconstruct events missed while collection was stopped. [How recovery handles your data](/products/rob-viper/privacy/#saved-policy-access).

## Hear network alerts

Set up the robot Mac while you can see its display. Leave the account signed in and the Mac awake. Viper’s background agent keeps checking even when you quit both Viper and Cerebro. This development build requires Python 3.9 or later at `/usr/bin/python3`.

1. In **ROB Viper → Preferences… → Menu bar & background scanning**, look for a recent check-in. If needed, choose **Enable background components** and use **Open Login Items…** to approve the agent.
2. [Open **Preferences… → Network watch**](/products/rob-viper/investigations/#network-watch) and turn on **Monitor this Mac’s network**. Viper checks about every 10 seconds. Under **Confirm trouble after**, choose 2, 3 or 5 consecutive checks. The default is 3.
3. Enable **Speak status changes** and select **Outages** and **Recovery**. You can also select **DNS failures**, **Slow or partial connections** and **Monitor unavailable**. Choose **Test voice** and listen at the robot. If the panel says **Voice test finished** but you heard nothing, check the Mac’s sound output and volume. Recheck the output after disconnecting a display that carries audio.
4. [Read the failure state](/products/rob-viper/investigations/#network-failure). **Internet checks failed** means the gateway replied but neither public destination connected. **Network unreachable** means Viper could not confirm the gateway either. A failed name lookup with a working public connection indicates a separate DNS problem.
5. [Check recovery](/products/rob-viper/investigations/#network-recovery) after two consecutive healthy samples. Choose **Show history in Finder** and compare the recorded UTC times with a second device or router log. Gaps longer than 45 seconds indicate missing observations. A sleeping Mac or stopped agent cannot announce its own absence.
6. In Cerebro, open [System Services → Connections → ROB Viper → Show details](/products/rob-viper/investigations/#cerebro-viper) for a read-only view. A missing or stale report shows **Unknown**. [Compare the three Cerebro examples](/products/cerebro/#viper-companion) and return to Viper to check its agent and settings.

The monitor follows the Mac’s default IPv4 path, which can be Ethernet, Wi-Fi or a tunnel. An IPv6-only network falls outside these checks. A wired Mac may still depend on a mesh satellite’s wireless backhaul. Other clients can lose connectivity while this Mac stays online. Read [what the checks send and store](/products/rob-viper/privacy/#network-alert-privacy).

The workflows below describe earlier scanner and inventory features. Use the current [RedAgent pilot](/r/#inventory) for its **Installed apps** workflow; Viper development features and RedAgent distribution are separate.

## What changed

- **Tool updates at launch:** Viper compares ClamAV, Trivy and YARA-X with Homebrew stable versions and package revisions. **Review tool updates** opens Threat Center → **Tools & databases**. **Check for updates** repeats the check. Upgrades remain manual; **Refresh databases** updates detection data separately. Unavailable checks do not mean current.
- **Background schedules:** the per-user scan agent runs saved schedules after Viper and its menu helper close. The Mac must be awake and the account logged in. Check registration, Login Items approval, heartbeat and the last completed report. Manual remains the default.
- **Build 22** adds a [manual Internet speed test](#test-internet-speed) to Network Control and Network watch.
- **Build 21** adds automatic retries for denied access to saved rules at startup. [See the recovery walkthrough](/products/rob-viper/investigations/#policy-waiting).
- **Platform CVE library:** Command-Shift-V opens macOS, Linux and Windows records. Select 7, 30 or 90 days of modified records, distribution/release groups, reported-version text, severity and source filters.
- **Affected-product index:** search names, vendors, packages and aliases. Inspect reported ranges, mapped/unmapped coverage and original CVEs; export the selected scope or prepare a pinned RedAgent test.
- **Public tests and patches:** browse supported files referenced by the CVE as text, view per-file diffs or a full source file at its referenced commit, and save a copy with source/time/hash evidence. Browsing executes no tests and applies no patches.
- **One selected network path:** RedAgent can preview and run Apple `networkQuality` through one chosen macOS interface. It verifies that interface before and after traffic, checks any required local address for presence, and requires the returned interface name to match. `networkQuality` does not select or report the WAN source IP. Windows and Linux remain explicit unsupported-platform outcomes in this version.
- **Passive teardown review:** RedAgent saved-capture analysis retains deauthentication and disassociation events plus capture coverage. Burst, multi-client, broadcast and PMF-inconsistency indicators require review; they never establish an attack, transmitter identity or physical location.

## Measure one authorized network path

1. In RedAgent, open **Network tests** and scroll to **Measure one selected network path**.
2. Enter **Interface**, **Path label**, and—when known—**Required local address** and **Gateway IPv4**. The address field is a pre/post presence assertion, not a WAN source selector. Set **Maximum seconds** from 5 to 120 and choose a private **Evidence folder**.
3. Choose **Preview path test**. In **Evidence & results**, verify **execution: Not executed**, the selected `-I` interface and the expected platform adapter before sending traffic.
4. Choose **Run bound speed test** only on an authorized path. The run sends bounded upload and download traffic and can transfer hundreds of megabytes. A mismatched or unstable interface, or a missing required local address, fails closed.
5. Read WAN throughput, latency, raw output and binding evidence together. A requested **LAN reflector IP** is retained as **adapter-unavailable** because controlled `iperf3` execution is not implemented in this version. Run that LAN test separately; a gateway ping is not LAN throughput.

A completed WAN result cannot by itself separate the client link, mesh backhaul, router, ISP, test endpoint or transient congestion. It collects no 802.11 management frames and cannot establish deauthentication.

## Interpret the final routing-boundary A/B

The December 7 investigation used a controlled boundary intervention after the original failure. The AT&T gateway applied **DHCPS-fixed IP Passthrough to the Orbi WAN client only**, then restarted and flushed its prior connection/NAT state; AT&T firewall controls stayed **On** for devices using the AT&T gateway directly.

The two post-change runs measured **780/774 Mbit/s** and **804/766 Mbit/s** download/upload, with **33 ms** and **27 ms** base RTT respectively. Both retained **0% gateway loss** and reported no warnings. A persisted synchronized download then measured **803.87 Mbit/s** with **15.399 ms** base RTT. The Orbi gateway, AT&T gateway and public probe each returned 22 of 22 probes with 0% loss; their average/maximum latencies were **6.883/17.868 ms**, **7.664/23.849 ms** and **13.984/38.006 ms**. All commands exited successfully. This replaced the pre-change multi-second latency and **9.1% loss**.

The queue collapse disappeared after that combined change. Removing the prior second private-address NAT translation from the Orbi path, changing boundary handling and restarting/flushing gateway state strongly implicate the Orbi-WAN/AT&T-gateway state and forwarding/firewall boundary, including the former double-NAT condition. Because those actions occurred together, the evidence cannot separate passthrough semantics from the restart/NAT-state flush or establish a specific firewall code path, internal queue implementation or firmware exploit. No collected evidence supports deauthentication, RF jamming, a physical attacker or nation-state attribution. Read the [complete remediation, security-boundary and rollback record](/products/rob-viper/investigations/#controlled-orbi-and-att-remediation-record).

Passthrough is scoped to the Orbi. Keep the Orbi's own firewall, routing policy, firmware and restricted management boundary in place. To reverse the change, disable passthrough, remove the fixed Orbi selection, restore the prior routed configuration, renew the Orbi WAN connection, and repeat the same bounded measurements.

## Review teardown evidence from a saved capture

1. In **Wi-Fi audit**, select the intended access-point BSSID and choose **Analyze saved Wi-Fi capture…**.
2. In **Evidence & results**, verify the capture hash, selected BSSID, observation span, management-frame count and channel/radiotap coverage before reading the event count.
3. Review each retained deauthentication/disassociation event: subtype, reason, protected/retry state, sequence, addresses, timestamp and available RSSI/channel. Explicit retry copies remain visible but do not inflate unique-event windows.
4. Treat a suspicious outcome as a triage signal only. Ten unique teardown frames in one second, three clients in five seconds, broadcast teardown, or PMF-required plus an explicitly unprotected teardown are review heuristics—not attack definitions or attribution.
5. If the outcome is **visibility-not-established**, correct the capture adapter, monitor mode, BSSID, channel, duration or permissions and collect again. Repeat each mesh BSSID/channel separately and corroborate with synchronized router/client logs and preferably multiple receivers.

A no-teardown-observed outcome is capture-scoped; MAC addresses and RSSI can be spoofed. Passive analysis cannot prove a physical transmitter or distinguish missing management frames from RF jamming. RedAgent performs no active deauthentication or jamming.

## Run the local inventory test

1. In Viper, open **Vulnerabilities → Applications**. Choose the target platform, time window and any release group. Review mapping coverage.
2. Choose **Prepare RedAgent test**. Keep `plan.json`, `application-index.json` and `README.txt` together in the new test folder. Copy that folder to the intended host if needed.
3. Open a compatible RedAgent build **on that host**. Choose a private evidence folder, then **Installed apps → Choose test**. Select the folder containing `plan.json`.
4. Verify **Expected hostname**. An IP entered in Network tests is unrelated to local installed-app inventory.
5. Choose **Preview inventory test** and review the platform, scope and pinned index. Then choose **Run inventory test** for the reviewed host.
6. Read the outcome and coverage gaps. The unique evidence case contains inventory, report, pinned inputs and a SHA-256 receipt. Keep it together.
7. After restarting, choose **Open saved result** and select the case’s `report.json`.

The collector reads macOS bundle/OS metadata, Linux dpkg/rpm package databases or Windows uninstall registry entries using ordinary user access. It does not launch inventoried apps, run CVE tests, probe network targets, install software, apply patches or upload the inventory. Missing metadata and unsupported locations remain coverage limits.

## See the full application list

Choose **Show → All applications**. A findings count is not the inventory count. Search names, aliases, versions, publishers, paths or CVE IDs; combine **Show** and **Source** filters. Click column headings to sort, and use **Clear filters** to restore the full list. Enlarge the window to expand the list and details.

| Status | Meaning |
| --- | --- |
| Potential match | The installed name matched the pinned catalog. Review vendor, product, version and advisory conditions. |
| No index match | No name candidate was found in this catalog. This does not establish safety. |
| Not assessed | The entry remains visible without a completed assessment. Review report coverage. |

Catalog aliases are grouped into one row per installed entry. Separate installations remain separate rows. Saved results verify the sibling inventory against the recorded hash. If that file is missing or changed, RedAgent explicitly falls back to retained candidate entries; it cannot reconstruct the missing full list.

## Resolve common errors

- **Missing `plan.json`:** choose the exact exported folder again. Check date suffixes and avoid selecting its parent. Do not create an empty replacement plan.
- **Hash mismatch:** restore the original test package or prepare a fresh one. Do not change the expected digest to suppress the error.
- **Wrong host or platform:** review where the collector is running and which platform the plan declares.
- **Only a few results:** clear filters and select All applications. Compare the displayed count with the case’s inventory total. Candidate products are a smaller set.
- **Completed with gaps:** inspect missing metadata, access limits, unsupported collectors or cancellation. A completed result is not a clean security verdict.

## Interpret the evidence

The application index hashes normalized identity keys; it is not an executable-hash catalog. Keyword CVE feeds are not exhaustive. Reported OS version filtering matches source text, not numeric ranges. RedAgent retains installed versions but does not decide whether they fall inside affected ranges. A match requires review, and absence of a match never proves the host safe.

[Product and release status](/products/rob-viper/) · [Privacy and security scope](/products/rob-viper/privacy/) · [Free handbook](/books/rob-viper-security-operations/)
