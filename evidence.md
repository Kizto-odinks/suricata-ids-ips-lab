# Validation notes

[Project overview](README.md) · [Jump to screenshots](#screenshots) · [Test results](test-results.csv)

These observations come from my December 17, 2026 lab report and Suricata log capture. Figure numbers identify the original private report. The tables omit host addresses. The excerpts retain private and documentation addresses so the client requests can be compared with the events.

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
- **Figures 20–24.** I changed the HTTP signature action from alert to drop and revalidated the rules. The test timed out and an ordinary HTTP HEAD request still returned a redirect.
- **Figure 25.** Queue counters recorded 24 inbound and 10 outbound packets. The 34 queued packets include ordinary traffic.
- **Figure 26.** I removed the temporary allowances and queue rules. The original forwarding chain was back in place and Suricata was inactive.

The request contained an inert test string. A signature match by itself provides no evidence that a database was compromised.

## Screenshots

### 1. Establish the passive result

**Figure 7.** My three local signatures covered ICMP echo, a test string in the HTTP URI and repeated TCP SYN packets. The middle rule used the `alert` action.

![Passive signature set with HTTP signature 1000002 set to alert](screenshots/01-ids-rules.png)

**Figures 16 and 17.** At 15:01:07, the test request received HTTP 302. The alert at the same second identified signature `1:1000002:1` and destination port 80. The server still processed the request.

![HTTP test request receiving a 302 redirect in passive mode](screenshots/02-ids-response.png)

![Alert with the matching HTTP signature and destination](screenshots/03-alert.png)

### 2. Check the change in the rules

**Figures 20 and 21.** The middle rule now uses `drop`. The configuration test loaded all three signatures with zero failures and skips. This check runs in test mode. The next two captures show what happened during enforcement.

![HTTP action changed to drop while the other two actions remain alert](screenshots/04-ips-rules.png)

![Suricata 8.0.3 configuration test with three rules loaded](screenshots/05-validation.png)

### 3. Test enforcement and service availability

**Figures 22 and 23.** I repeated the same request. The client received zero bytes in 5,003 ms. The log records a drop for the same signature and destination. A timeout by itself would have been inconclusive.

![Matching request times out after 5003 milliseconds](screenshots/06-ips-timeout.png)

![Drop event for signature 1000002 at 22:00:56](screenshots/07-drop.png)

**Figure 24.** A subsequent HEAD request to the same server without the test query returned HTTP 302. This verifies that the server still responded to another request. A second GET without the test string would be a closer control because it would keep the HTTP method constant.

![Ordinary HEAD request receiving HTTP 302 at 22:03:17 GMT](screenshots/08-control.png)
