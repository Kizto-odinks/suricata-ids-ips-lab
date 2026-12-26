# Validation notes

[Project overview](README.md) · [Test results](test-results.csv)

These observations come from my December 17, 2026 lab report and Suricata log capture. Figure numbers identify the original private report. I omitted host addresses and session information.

## Troubleshooting before the test

| Symptom | Finding | Response |
| --- | --- | --- |
| HTTP failed on the server’s loopback address | Apache listened on the DMZ interface. | I checked the bound address and received the expected 302 redirect. |
| The test client timed out | The gateway still had forwarding rules for an earlier proxy. | I scoped temporary permissions to the test path and verified baseline connectivity. |
| Suricata failed to start | It referenced an interface that did not exist and a missing default rules file. | I selected the actual capture interface and loaded the local signature file. Validation reported three loaded, zero failed and zero skipped. |

## Why the two timeouts had different causes

The first failure occurred before I tested prevention. The gateway and the server could reach the page, but the client could not. I addressed the forwarding policy and recorded a successful client response before proceeding.

The second timeout occurred after inline inspection was enabled. The matching request returned zero bytes. A subsequent ordinary request reached the same endpoint. The event below comes from the drop log, with addresses removed.

| Field | Recorded value |
| --- | --- |
| Timestamp as logged | 2026-12-17 22:00:56.605804 |
| Action | Drop |
| Generator, signature and revision | `1:1000002:1` |
| Message | LAB SQLi test string |
| Protocol and destination port | TCP 80 |

## Cross-checks

- **Figures 14–19.** Two ICMP requests generated two alerts. A controlled HTTP request triggered the URI rule and rapid SYN traffic generated repeated alerts.
- **Figures 20–24.** I changed the HTTP signature action from alert to drop and revalidated the rules. The test timed out and the ordinary HTTP request still returned a redirect.
- **Figure 25.** Queue counters recorded 24 inbound and 10 outbound packets. The 34 queued packets include ordinary traffic.
- **Figure 26.** I removed the temporary allowances and queue rules. The original forwarding chain was back in place and Suricata was inactive.

The request contained an inert test string. A signature match by itself provides no evidence that a database was compromised.
