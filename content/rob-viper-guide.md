---
title: "ROB Viper user manual and RedAgent inventory guide"
url: "/products/rob-viper/guide/"
description: "ROB Viper 0.8.1 (19): illustrated investigations, RedAgent path/Wi-Fi evidence workflows, and the final Orbi-WAN/AT&T-gateway remediation record."
draft: false
---

Updated December 7, 2026 for **ROB Viper 0.8.1 (19)**. The installed development build includes binary review, local network discovery and investigation orchestration. RedAgent development source now also includes an interface-bound macOS network-quality runner and passive saved-capture teardown assessment. These additions are **development-source workflows, not a public Viper or RedAgent release**. The Viper app remains a **development preview; public production installer pending**.

[Start the illustrated walkthrough](/products/rob-viper/investigations/) — nineteen workflows with eighteen unique workflow screenshots covering binary review, Codex sharing settings, device identity, scoped plans, evidence recovery, bound path measurement and capture-scoped Wi-Fi teardown review.

[Download the updated 56-page illustrated manual](/downloads/rob-viper/manual/ROB-Viper-User-Manual-0.8.1-build19.pdf) · [Manual SHA-256](/downloads/rob-viper/manual/SHA256SUMS.txt) · [Manual and screenshot provenance](/downloads/rob-viper/manual/manifest.json) · [Validation record](/downloads/rob-viper/manual/validation.json) · [Earlier November 10 manual (35 pages)](/downloads/rob-viper/manual/ROB-Viper-User-Manual-0.8.1.pdf) · [Security Operations Handbook, PDF and EPUB](/books/rob-viper-security-operations/)

The workflows below describe earlier scanner and inventory features. Use the current [RedAgent pilot](/r/#inventory) for its **Installed apps** workflow; Viper development features and RedAgent distribution are separate.

## What changed

- **Tool updates at launch:** Viper compares ClamAV, Trivy and YARA-X with Homebrew stable versions and package revisions. **Review tool updates** opens Threat Center → **Tools & databases**. **Check for updates** repeats the check. Upgrades remain manual; **Refresh databases** updates detection data separately. Unavailable checks do not mean current.
- **Background schedules:** the per-user scan agent runs saved schedules after Viper and its menu helper close. The Mac must be awake and the account logged in. Check registration, Login Items approval, heartbeat and the last completed report. Manual remains the default.
- **Saved-policy recovery:** **Start monitoring** retries a blocked saved-policy read without resetting rules. **Update extension** installs a newer bundled service when offered. Recheck actual service state afterward.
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
