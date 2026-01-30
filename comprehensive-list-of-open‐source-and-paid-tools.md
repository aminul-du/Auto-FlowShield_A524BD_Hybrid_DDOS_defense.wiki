For lab verification of your **A524BD Framework**, utilizing industry-standard traffic generators is essential to measure Packets Per Second (PPS) and CPU/ASIC utilization accurately. Below are the core tools, their direct URLs, and a summary of how to use them for your deployment.

---

### 🚀 1. TRex (Cisco Open-Source) — The Performance Leader

TRex is the preferred choice for high-scale lab tests because it leverages DPDK (Data Plane Development Kit) to reach 200Gbps+ on standard x86 servers.

* **Official URL:** [https://trex-tgn.cisco.com/](https://trex-tgn.cisco.com/)
* **Documentation:** [[TRex Documentation Portal](https://trex-tgn.cisco.com/trex/doc/)](https://trex-tgn.cisco.com/trex/doc/)
* **GitHub:** [[Cisco-TRex Repository](https://github.com/cisco-system-traffic-generator/trex-core)](https://github.com/cisco-system-traffic-generator/trex-core)
* **Key Verification Use-Case:** * **Stateless Mode:** Use the Python API or Console to inject millions of unique flows.
* **Command:** `start -f stl/udp_1pkt_1mac.py -m 10mpps --port 0` (Generates 10 million PPS).
* **Metric Monitoring:** Use the `tui` (Text User Interface) to see real-time CPU utilization per core and total TX/RX PPS.



### 🏢 2. IXIA & Spirent — The Commercial Gold Standards

These tools are specialized hardware chassis used for massive scale (Terabit testing) and precise latency measurement.

* **IXIA (Keysight) URL:** [[Keysight Network Test Solutions](https://www.keysight.com/us/en/products/network-test.html)](https://www.keysight.com/us/en/products/network-test.html)
* **Spirent URL:** [[Spirent TestCenter](https://www.spirent.com/products/testcenter)](https://www.spirent.com/products/testcenter)
* **Key Verification Use-Case:** * **DDoS Simulation:** Use IxLoad or Spirent Avalanche to simulate realistic L7 "flash crowds" and volumetric floods.
* **ASIC Testing:** These tools can overwhelm an ASIC's TCAM, allowing you to test exactly when the **Huawei/Cisco fallback ACLs** trigger.





### 🛠️ 3. Ostinato — The "Packet Ninja" for Protocol Testing

Ostinato is excellent for crafting specific, "dirty" packets to test how your framework handles protocol anomalies.

* **Official URL:** [https://ostinato.org/](https://ostinato.org/)
* **GitHub:** [[Ostinato GitHub](https://github.com/pstavirs/ostinato)](https://github.com/pstavirs/ostinato)
* **Key Verification Use-Case:**
* **Surgical Verification:** Craft custom packets with specific TCP flags (e.g., Christmas Tree packets) to see if BGP FlowSpec rules catch them.
* **Scale:** While lower performance than TRex, its "Turbo" add-on can reach 400Gbps on capable hardware.



---

### 📊 Lab Verification Workflow (Checklist)

1. **Baseline Test:** Generate 1Gbps of clean traffic. Record the baseline CPU usage of your Edge Router.
2. **Volumetric Ramp-up:** Use **TRex** to scale from 1Gbps to 50Gbps. Observe the **StormWall Cloud Divert** trigger once the uplink hits 90%.
3. **PPS Stress:** Increase PPS (using 64-byte small packets). Monitor the Router ASIC. If PPS exceeds the hardware limit, ensure the **Watchdog** pauses the automation.
4. **Verification:**
* **CPU:** Use `top` (Linux) or `show process cpu` (Cisco/Huawei).
* **PPS:** Use `show interfaces` or TRex's internal statistics.
* **Drop Rate:** Verify `show bgp flowspec summary` to see packets matching the drop rules.



**Would you like me to help you draft a "Lab Test Report" template where you can record these PPS and CPU results for your stakeholders?** 👍


