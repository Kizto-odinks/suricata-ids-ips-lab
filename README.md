# Testing Suricata detection and inline blocking

**Kizto Odinamkpa** · Essex County College · December 2026

I configured three custom Suricata signatures on an Ubuntu gateway. I wanted to know whether I could block a specific HTTP test request while preserving normal traffic to the same web server.

**Result:** In passive mode the matching request reached the server and returned HTTP 302. In inline mode the same request timed out, Suricata logged a drop and an ordinary request still returned HTTP 302.

[See the screenshots](evidence.md#screenshots) · [Review the evidence](evidence.md) · [Compare the test results](test-results.csv)

## The test path

```mermaid
flowchart LR
    A["Test client"] --> B["Ubuntu gateway"]
    B --> C["Apache lab server"]
    B -->|"Passive IDS"| D["Log a matching request"]
    B -->|"Inline IPS"| E["Drop a matching request"]
```

I used three isolated VMware virtual machines. The gateway ran iptables and Suricata 8.0.3. For inline inspection, I queued only the permitted HTTP test traffic in both directions. Management traffic stayed outside the queue.

## What changed between the tests

| Mode | Test | Client result | Suricata result |
| --- | --- | --- | --- |
| Passive IDS | Inert HTTP test string | HTTP 302 | Alert on signature 1000002 |
| Inline IPS | Same test string | Timeout after 5,003 ms, zero bytes received | Drop on signature 1000002 |
| Inline IPS | Ordinary HTTP request | HTTP 302 | The request reached the server |

The control request mattered because I had already seen an unrelated timeout during setup. The drop record and a working control request together supported the conclusion that the rule blocked the intended traffic.

![Suricata logs a drop for signature 1000002 on TCP port 80](screenshots/07-drop.png)

## Compare the rule files

[Passive IDS rules](local-ids.rules) · [Inline IPS rules](local-ips.rules)

I transcribed these two versions of `local.rules` from [Figure 7](screenshots/01-ids-rules.png) and [Figure 20](screenshots/04-ips-rules.png) in my report. They share the same signature IDs and represent separate tests. The [validation capture](screenshots/05-validation.png) documents the original lab configuration. The transcriptions have not been rerun in Suricata.

| Signature | What it looks for | Passive | Inline |
| --- | --- | --- | --- |
| 1000001 | ICMP echo request, type 8 | Alert | Alert |
| 1000002 | A specific test string in the normalized HTTP URI on TCP 80 | Alert | Drop |
| 1000003 | SYN packets from one source, with a threshold of 20 in 5 seconds | Alert | Alert |

Only the HTTP action changed. The SYN rule counts packets from a source, so a burst of connections to a single port can also trigger it. An alert alone cannot establish how many distinct ports were contacted.

## What I learned

- A firewall can prevent traffic from reaching the inspection point. I verified basic reachability before evaluating alerts.
- A passive IDS can log an event while leaving the request intact. I tested the same request after switching to inline enforcement.
- Traffic counters include permitted connections. I used the drop log to identify the blocked event.

I restored the original three forwarding rules and default drop policy after testing. This exercise covered specific lab signatures and a controlled request. It did not measure protection against every web attack.
