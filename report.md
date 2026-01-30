# Network Scanning & Enumeration Report  
**Task 9 – Nmap Scanning**

---

## Target Information
- Target Type: Local Network Host
- Environment: Controlled Lab Setup
- Purpose: Educational Security Testing

---

## Tool Used
- Nmap (Network Mapper)

---

## Scan Performed

### 1. Host Discovery Scan
A basic Nmap scan was executed to confirm whether the target system was online.

**Result:**
- The host was found to be active and reachable on the network.
- Latency was minimal, indicating a local network environment.

---

### 2. Port Scanning
A full TCP port scan was conducted to identify open or filtered ports.

**Observations:**
- All scanned ports appeared in a filtered state.
- No direct open ports were exposed during the initial scan.
- The results indicate the presence of firewall rules or security filtering.

---

### 3. Firewall Evasion Scan
Additional scanning techniques were used to bypass basic filtering behavior.

**Result:**
- Some ports responded as open or open|filtered.
- Common Windows-related services were observed depending on firewall state.

---

## Analysis
- The target system employs firewall protection that restricts unsolicited
  inbound connections.
- Filtered ports suggest that packets are being dropped silently rather than
  rejected.
- This behavior is common in secured enterprise and home networks.

---

## Security Impact
- While no critical services were exposed, the scan confirms that security
  controls are actively protecting the host.
- Proper firewall configuration significantly reduces attack surface.

---

## Conclusion
The Nmap scans successfully demonstrated how network enumeration works in
real-world environments. Even when ports are filtered, valuable information
about host availability and security posture can be gathered.

This task highlights the importance of firewalls and reinforces the need for
defensive network security measures.
