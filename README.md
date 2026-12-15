# Aegis Phase 2: Bare-Metal Swarm Governance Engine (Evaluation Kit)

**PAGMA Dimensions Private Limited | B2B Public Evaluation Repository**  
**Chief Architect:** Minakshi Aggarwal

Welcome to the Aegis Phase 2 Evaluation Kit. This repository provides the 72-hour time-locked evaluation binaries, synthetic swarm simulator, and reference forensic log required to evaluate the industry's first zero-trust, bare-metal C++ governance firewall for AI agent swarms.

---

## Package Contents

| File | Platform | Description |
| :--- | :--- | :--- |
| `aegis2_trial_linux` | Linux (`x86_64`) | 72-hour time-locked standalone governance firewall binary |
| `aegis2_trial_mac` | macOS (`arm64` / Apple Silicon) | 72-hour time-locked standalone governance firewall binary |
| `aegis_synthetic_swarm.py` | All (Python 3) | Sample external agent simulator & UDP override script |
| `aegis_telemetry.log` | All | **Reference sample log** showing expected forensic output format |
| `LICENSE.md` | All | Proprietary evaluation license |

---

## 1. The Swarm Governance Crisis

The industry is scaling AI agentic flows without bare-metal governance. Standard API gateways blindly route traffic, failing to comprehend context hemorrhages, oscillation streaks, or swarm deadlocks. When an agent hallucinates, thousands of logs flood into a central database, creating a "needle in a haystack" crisis that takes engineers hours to debug while system memory crashes.

---

## 2. The Architectural Solution

Aegis Phase 2 operates physically orthogonal to your AI models. It natively monitors up to **65,536 concurrent agents** at sub-millisecond speeds.

### The Tri-Array Memory Layout
To achieve extreme density without CPU drag, Aegis decouples memory into three strict arrays:
* **The Hot Core:** A half-cache-line array tracking active math and the 3-strike LLM counter. 65,536 agents consume just 2.09 MB of L1 cache.
* **The Cold Governance Pool:** A dormant background array holding 30-minute timers and IP addresses, accessed only when an agent is paused.
* **The Flight Data Recorder:** The write-only Black Box history.

### The Lock-Free Clutch
When an anomaly trips, Aegis pauses the specific TCP socket in RAM without halting the CPU thread or affecting the other 65,535 agents.

---

## 3. Precision Telemetry (The "Rolling Pin")

Aegis solves the observability crisis by isolating a 16-event history for every single agent in RAM:
* **The Rolling Pin:** Each agent (e.g., Agent 402) constantly overwrites its own oldest memory in a 16-slot ring buffer.
* **The Precision Dump:** When an agent hallucinates, Aegis disengages the clutch and executes a direct $O(1)$ memory read. The human operator sees the exact 16 steps the rogue agent took right before tripping, with zero noise from the other 65,535 agents.

---

## 4. 24/7 Human-In-The-Loop (HITL) Governance

The core differentiator is the mathematically enforced **Dual-Authorization SLA Pipeline**:
* **The 30-Minute Watchdog:** If an agent is paused awaiting human input and 30 minutes expire, Aegis executes a terminal kill to prevent permanent memory hangs.
* **Anti-Collusion Physical Gate (No Double-Dipping):** Aegis mandates two human signatures and rejects incoming UDP override packets if both signatures originate from the same physical IP machine (Sybil attack prevention).
* **Cryptographic Replay Protection:** Remote UDP override packets must contain the 64-bit secret token and a monotonic timestamp, rendering network sniffing ineffective.

---

## 5. Global Network Shields

* **5-Second Circuit Breaker with Jitter:** If the upstream LLM crashes, Aegis blocks outgoing TLS handshakes and serves agents a synthetic HTTP 429 from RAM with a microsecond-randomized `Retry-After` header for smooth recovery.
* **3-Strike Upstream Failsafe:** If an agent bounces against a broken LLM three times, Aegis executes a hard kill to preserve system resources.

---

## 6. Running the Evaluation Simulator

### Step 1: Boot the Aegis Phase 2 Firewall (Terminal 1)

**Linux (`x86_64`):**
```bash
chmod +x aegis2_trial_linux
./aegis2_trial_linux
```

**macOS (`arm64` / Apple Silicon):**
```bash
chmod +x aegis2_trial_mac
./aegis2_trial_mac
```

### Step 2: Run the Synthetic Swarm (Terminal 2)
```bash
python3 aegis_synthetic_swarm.py
```

Observe Terminal 1 and Terminal 2 as Aegis intercepts the rogue agent payload, freezes the socket, and processes the remote UDP Dual-Authorization override.

### Step 3: Verify Output Against Reference Log
Compare your generated `aegis_telemetry.log` against the reference `aegis_telemetry.log` included in this repository to confirm expected formatting and anomaly capture on your system.

---

## 7. Connecting Your Own Agent (Replacing `aegis_synthetic_swarm.py`)

Because Aegis Phase 2 runs as a standalone out-of-band network governance daemon, **you do not need to write or compile C++ to test your own agents.** Any agent written in Python, Node.js, Go, Java, or C++ can replace `aegis_synthetic_swarm.py` using two local endpoints:

| Channel | Endpoint | Protocol & Required Format |
| :--- | :--- | :--- |
| **Agent Traffic** | `http://127.0.0.1:8080` | `POST` request with header `X-Aegis-Token: <AGENT_TOKEN>` and your agent's payload in the request body |
| **Human Override** | `127.0.0.1:8081` | UDP packet formatted as: `AUTH_OVERRIDE_ONCE:<AGENT_TOKEN>:<UNIX_TIMESTAMP>:<ADMIN_ID>` |

1. Start `./aegis2_trial_linux` or `./aegis2_trial_mac` in Terminal 1.
2. Point your agent's outbound HTTP calls to `http://127.0.0.1:8080` and attach the `X-Aegis-Token` header.
3. When your agent trips an anomaly, Aegis halts the socket and writes the forensic trail to `aegis_telemetry.log`.
4. Send the formatted UDP override packet to `127.0.0.1:8081` to authorize release.

---

## 8. Evaluation Terms & Commercial Enterprise Licensing

### Evaluation Trial Policy
* **Free 72-Hour Evaluation Binaries** are strictly limited to **3 free requests per company**.
* Contact **minakshi@pagmadimensions.com** or visit **pagmadimensions.com** to request a fresh 72-hour build.

### Tier 1: Extended 72-Hour Paid Trial ($2,000 USD)
* After a company exhausts its 3 free evaluation trials, any additional 72-hour binary extensions (4th evaluation onward) require a **$2,000 USD** payment per issuance.
* The secure download link for the paid 72-hour binary is delivered directly via email.

### Tier 2: Full Enterprise Acquisition (Unlimited Binary & Source Code)
* The unrestricted, perpetual C++ compiled binary and the unredacted bare-metal source code are exclusively available upon execution of a formal Corporate Non-Disclosure Agreement (NDA) and commercial licensing agreement.

---

## License

**Proprietary and Confidential | Copyright (c) 2026 PAGMA Dimensions Private Limited. All Rights Reserved.**

This repository and its contents are strictly proprietary. Unauthorized copying, modification, distribution, reverse engineering, or production execution of this software, via any medium, is strictly prohibited without an explicit commercial license agreement.
