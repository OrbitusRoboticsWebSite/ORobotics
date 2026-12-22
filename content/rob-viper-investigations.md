---
title: "ROB Viper and RedAgent evidence walkthrough"
url: "/products/rob-viper/investigations/"
type: "viper-walkthrough"
description: "Follow illustrated ROB Viper and RedAgent workflows to restore event collection, check saved policy access, set up spoken alerts and investigate network problems."
draft: false
---

## Controlled Orbi and AT&T remediation record

On December 7, 2026, the network investigation changed the Orbi-WAN/AT&T-gateway boundary with a combined intervention: the gateway assigned **DHCPS-fixed IP Passthrough to the Orbi WAN client only**, then restarted and flushed its prior connection/NAT state. AT&T firewall controls remained **On** for devices that connect directly to the AT&T gateway. This was not a network-wide firewall disable.

Two post-change measurements were symmetric and repeatable:

- **Run 1:** 780 Mbit/s download, 774 Mbit/s upload, 33 ms base RTT, 0% gateway loss, and no tool warnings.
- **Run 2:** 804 Mbit/s download, 766 Mbit/s upload, 27 ms base RTT, 0% gateway loss, and no tool warnings.
- **Persisted synchronized download:** 803.87 Mbit/s with 15.399 ms base RTT. The Orbi gateway, AT&T gateway and public probe each returned 22 of 22 probes with 0% loss. Their latency averages/maxima were 6.883/17.868 ms, 7.664/23.849 ms and 13.984/38.006 ms respectively; every command exited successfully. Before the change, the same investigation observed multi-second latency and 9.1% loss under load.

### Scientific conclusion and limits

The queue collapse disappeared after the combined intervention, which removed the prior second private-address NAT translation from the Orbi path, changed boundary handling, and restarted/flushed gateway state. This strongly implicates **state and forwarding/firewall handling at the Orbi-WAN/AT&T-gateway boundary**, including the former double-NAT condition, as the causal boundary in this tested topology.

Because passthrough and the gateway restart/state flush occurred together, the evidence cannot separate passthrough semantics from cleared NAT/connection state or prove a specific firewall code path. The measurements do not expose the gateway's internal queue implementation and do not prove a particular firmware exploit.

No collected evidence supports Wi-Fi deauthentication, RF jamming, a nearby physical attacker, or nation-state attribution. The original symptoms were real, but the reproducible remediation points to the local forwarding boundary rather than an attack. A future suspicious result still needs capture-scoped 802.11 management-frame evidence and independent corroboration.

### Security boundary and rollback

Passthrough changes address handling for the Orbi, which remains responsible for its own firewall and routing policy, current firmware and restricted management access. The AT&T gateway remains an upstream service boundary. Devices that intentionally use that gateway directly remain behind the AT&T firewall controls that were left On.

To roll back, disable IP Passthrough, remove the DHCPS-fixed Orbi selection, restore the prior routed gateway configuration, renew or restart the Orbi WAN connection, and repeat the same download, upload, gateway-loss, and synchronized-latency checks. Preserve before/after records so a rollback result is compared with the same test boundaries.
