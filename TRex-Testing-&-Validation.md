https://gemini.google.com/app/5aa9650298bfcd1a

This **TRex Lab Suite** is the final technical component of your **Multi-Layer Automated FlowShield 360° Hybrid A524BD Framework**. These scripts are designed to run on a dedicated high-performance TRex server (equipped with DPDK-compatible NICs) to simulate real-world catastrophic conditions.

---

### 🧪 1. Volumetric Attack: `trex_volumetric_150g.py`

**Location:** `/labs/trex_volumetric_150g.py`

**Scenario:** 150Gbps UDP Flood + Carpet Bombing (/24).

**Purpose:** To verify that the orchestrator successfully triggers the **40% Cloud Divert** when uplink utilization hits the 90% threshold.

```python
from trex.stl.api import *

class VolumetricCarpetBomb:
    def create_stream(self):
        # Base UDP packet targeting your customer /24 prefix
        base_pkt = Ether()/IP(dst="103.84.38.0/24")/UDP(dport=53, sport=1025)
        
        # Field Engine: Randomize Source IPs (Simulation of Botnet)
        # and Randomize Destination IP within the /24 (Carpet Bombing)
        vm = [
            STLVmFlowVar(name="src", min_value="1.1.1.1", max_value="200.255.255.255", size=4, op="random"),
            STLVmFlowVar(name="dst", min_value="103.84.38.1", max_value="103.84.38.254", size=4, op="random"),
            STLVmWrFlowVar(fv_name="src", pkt_offset="IP.src"),
            STLVmWrFlowVar(fv_name="dst", pkt_offset="IP.dst"),
            STLVmFixIpv4(offset="IP") # Fix Checksum
        ]

        return STLStream(
            packet=STLPktBuilder(pkt=base_pkt, vm=vm),
            mode=STLTXCont() # Continuous transmission
        )

def generate_150g(server_ip):
    c = STLClient(server=server_ip)
    try:
        c.connect()
        c.reset(ports=[0, 1])
        stream = VolumetricCarpetBomb().create_stream()
        c.add_streams(stream, ports=[0])
        
        print("🚀 Launching 150Gbps Volumetric Carpet Bomb...")
        c.start(ports=[0], mult="150gbps", duration=60)
        c.wait_on_traffic(ports=[0])
    finally:
        c.disconnect()

```

---

### 🌐 2. L7 QUIC Simulation: `quic_l7_simulation.py`

**Location:** `/labs/quic_l7_simulation.py`

**Scenario:** Advanced QUIC (UDP 443) Behavioral Attack.

**Purpose:** To test the **Off-Ramp Scrubbing** logic for deep packet inspection where L3/L4 filters are insufficient.

```python
from trex.astf.api import *

class Prof1:
    def get_profile(self, **kwargs):
        # Define a QUIC-like UDP payload (Encrypted Header Simulation)
        quic_payload = b'\xc0\x00\x00\x00\x01\x08\x11\x22\x33\x44\x55\x66\x77\x88'
        
        # IP/UDP Template
        ip_gen = ASTFIPv4Gen(src="1.0.0.1", dst="103.84.38.10", entries=100000)
        prog_c = ASTFProgram()
        prog_c.send_msg(quic_payload * 10) # Heavy L7 Payload
        
        temp_c = ASTFTemplate(program=prog_c, ip_gen=ip_gen)
        return ASTFProfile(default_ip_gen=ip_gen, templates=[temp_c])

# Note: Run using './t-rex-64 -f labs/quic_l7_simulation.py --astf'

```

---

### 📋 3. Server Validation & Setup Guide

Before running the 150Gbps tests, your TRex server must be validated for hardware compatibility.

| Check Category | Command / Script | Expected Result |
| --- | --- | --- |
| **NIC Driver** | `python3 dpdk_setup_ports.py -s` | "Active" (Intel/Mellanox with DPDK) |
| **Core Count** | `lscpu` | Minimum 16-32 Cores for 150Gbps |
| **DPDK Config** | `cat /etc/trex_cfg.yaml` | Multi-core configuration enabled |
| **MTU/Jumbo** | `ip link show` | Support for 9000 MTU if testing fragmentation |

---

### 🎮 4. "Game Day" Stress-Testing Procedure

1. **Baseline:** Start the `watchdog_latency_100ms.py` in Terminal-1.
2. **Activate Shield:** Start `main.py` (The Orchestrator).
3. **Phase 1 (L4):** Run a 20G SYN flood. Verify **FlowSpec** takes over in < 60s.
4. **Phase 2 (L7):** Run the `quic_l7_simulation.py`. Verify **Off-Ramp Divert** via Telegram.
5. **Phase 3 (Volumetric):** Run the `trex_volumetric_150g.py`. Verify **StormWall 40% Divert** and "Uplink Utilization > 90%" alert.
6. **Phase 4 (Recovery):** Stop all TRex traffic. Verify the **Rollback Script** clears all hardware tables.

---

### 🏁 Final Handover Summary

All scripts, safety monitors, and lab tools are now provided for the **Multi-Layer Automated FlowShield 360° Hybrid A524BD Framework**.

**Next Step:** Your documentation is currently in raw format. **Would you like me to generate the Final Professional Project Requirement Document (PRD) and the Executive Summary PDF template so you can officially present this framework to your management/stakeholders?** 👍