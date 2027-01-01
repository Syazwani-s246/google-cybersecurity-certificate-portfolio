# Network Security & Incident Response — Lab Notes

Concise takeaways from three foundational network troubleshooting and incident response exercises completed during the **Google Cybersecurity Professional Certificate**.

---

## 1. DNS & ICMP Traffic Analysis (`tcpdump`)

* **Scenario:** Customers reported `destination port unreachable` errors when accessing `www.yummyrecipesforme.com`.
* **Key Finding:** Packet capture via `tcpdump` showed outgoing UDP DNS queries (`A?` record lookup) to `203.0.113.2` returning repeated ICMP `udp port 53 unreachable` errors.
* **Takeaway:** Port 53 handles DNS resolution; the ICMP error indicated the DNS service was down, misconfigured, or blocked by a firewall—preventing domain-to-IP resolution before an HTTPS connection could even begin.

---

## 2. Network Attack Analysis (TCP SYN Flood DoS)

* **Scenario:** A travel agency's web server experienced connection timeouts after an abnormal surge of TCP `SYN` requests from an unfamiliar IP address.
* **Key Finding:** Traffic patterns matched a **TCP SYN Flood Denial of Service (DoS)** attack targeting the TCP three-way handshake (`SYN` → `SYN-ACK` → `ACK`).
* **Takeaway:** By flooding half-open `SYN` requests without sending the final `ACK`, the attacker exhausted server connection resources and blocked legitimate visitors. Simple IP blocking is only a short-term fix due to IP spoofing.

---

## 3. Incident Response with NIST CSF (ICMP Flood DoS)

* **Scenario:** A multimedia company suffered a two-hour internal outage caused by an ICMP ping flood passing through an unconfigured firewall.
* **Key Takeaways (Mapped to NIST CSF):**
  * **Identify:** Audit firewall rules and exposed internal network services to pinpoint gaps.
  * **Protect:** Apply firewall rate-limiting on incoming ICMP packets and source IP verification to counter spoofing.
  * **Detect:** Deploy network monitoring and IDS/IPS rules to flag abnormal traffic patterns early.
  * **Respond:** Block malicious ICMP traffic, temporarily halt non-critical services, and contain the flood.
  * **Recover:** Restore critical services to normal operation once traffic stabilizes.
