---
title: "SignalAtlas Workbench Internet speed test"
url: "/products/signalatlas/workbench/"
type: "signalatlas-workbench"
description: "Check this Mac’s Internet speed in the SignalAtlas Workbench development preview. See how to read download, upload and idle latency or retry a missing result."
edition: "0.5.1 (5)"
edition_date: "December 22, 2026"
supplement: "SignalAtlas-Workbench-Speed-Test-0.5.1.pdf"
steps:
  - key: ready
    title: "Check the interface first"
    image: "workbench-52-speed-ready.png"
    alt: "Internet speed test ready on the example interface en0. Refresh path is at the top right and Run speed test is at the bottom right."
    caption: "The panel shows an example interface. Opening it sends no speed test traffic."
    actions:
      - "Open **SignalAtlas Workbench** on your Mac. Choose **Speed test…** beside **Network tools** in the toolbar. You can also open **Network tools** and select the **Speed test** tab."
      - "Read the interface beside **This Mac**. If you see **No active path** or you just changed connections, check the Mac’s network settings and choose **Refresh path**."
      - "When calls have ended, choose **Run speed test**. Apple’s `networkQuality` measures download and upload in sequence for up to 20 seconds plus setup. Choose **Cancel** to stop early."
  - key: result
    title: "Read a completed test"
    image: "workbench-53-speed-result.png"
    alt: "Synthetic Completed result on en0 with 314.2 Mbps download, 76.3 Mbps upload and 18.6 ms idle latency."
    caption: "Example values and timestamp. Real results depend on the Mac, its connection and other network traffic."
    actions:
      - "Check **Completed**, the time and the interface. In this example, **Download** reached 314.2 megabits per second (Mbps) and **Upload** reached 76.3 Mbps."
      - "**Idle latency** is the round-trip time before the connection is busy. Here it is 18.6 milliseconds (ms). A call under load can experience more delay."
      - "Note the figures before you choose **Done**. Compare runs on the same interface under similar conditions. This test cannot tell you the speed of a nearby device or identify the cause of an earlier outage."
  - key: incomplete
    title: "Handle a missing result"
    image: "workbench-54-speed-incomplete.png"
    alt: "Synthetic Incomplete result with a download reading, a dash for upload and an explanation that macOS did not report a valid upload speed."
    caption: "The example has a download speed but no usable upload measurement. A dash never counts as zero."
    actions:
      - "Read the **Incomplete** warning to see which direction is missing. A canceled test or an error can leave you without a measurement."
      - "If Workbench detects that the connection changed or cannot verify the measured interface, it discards the result. Reconnect, then choose **Refresh path** and check **This Mac** again."
      - "When the connection is stable and calls have ended, choose **Run speed test**. If the same issue returns, record the message and time for support."
---
