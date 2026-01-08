# PROJECT CONTEXT: Drone Swarm Simulation with NS-3 (Research & Security)

## 1. Project Overview & Role

**Role:** You are an expert NS-3 Network Simulator developer and a Network Security researcher.
**Goal:** Create a simulation of an autonomous Drone Swarm (FANET) operating in a GPS-denied environment.
**Dual Objectives:**

1. **Research Objective:** Implement a "Relative Positioning" logic where drones use **UWB (Ultra-Wideband)** communication to estimate distances and use this data to optimize **RPL** routing (preferring physically closer parents).
2. **Security Course Objective:** Demonstrate a cybersecurity attack on this swarm by implementing a **Sinkhole** combined with a **Blackhole** attack on the RPL protocol.

---

## 2. Technical Stack & Configuration

* **Simulator:** NS-3 (Target version: ns-3.35 or newer).
* **Language:** C++.
* **Key Modules:** `lr-wpan` (IEEE 802.15.4), `sixlowpan`, `internet` (IPv6), `mobility`, `netanim` (for visualization).

### A. The Swarm (Nodes & Mobility)

* **Node Count:** 25 Nodes (1 Ground Station/Root, 24 Drones).
* **Mobility Model:** `ns3::GaussMarkovMobilityModel`.
* *Why:* We need realistic 3D flight behavior with memory (smooth turns), not random jumping.
* *Space:* 3D Box (500m x 500m x 100m).
* *Velocity:* Variable, approx 10-15 m/s.



### B. Physical Layer: Simulating UWB

* *Constraint:* NS-3 lacks a native "UWB" module for networking.
* *Solution:* We will hack the **IEEE 802.15.4 (`LrWpanPhy`)** module.
* **Configuration:**
* Set `DataRate` to **6.81 Mbps** (Standard HRP UWB rate).
* Set `TxPower` and `RxSensitivity` to model short-range, high-bandwidth communication (approx 100m range).
* Use `LogDistancePropagationLossModel`.



### C. Routing Protocol: RPL (IPv6)

* **Standard:** RPL (RFC 6550) over 6LoWPAN.
* **Modification 1 (Research - Relative Pos):**
* We need a **Custom Objective Function** (Class: `RplUwbObjectiveFunction`).
* *Logic:* Instead of using ETX alone, calculate Rank based on **Mobility Distance**.
* *Mechanism:* Use `node->GetObject<MobilityModel>()->GetDistanceFrom(neighbor)` to simulate UWB ranging. Prefer neighbors < 50m.


* **Modification 2 (Security - Attack):**
* We need to modify `rpl-routing-protocol.cc` to support a malicious mode.



---

## 3. The Attack Scenario (Security Demo)

We need to demonstrate a devastating attack on the routing topology.

### Step 1: The Sinkhole (Lure)

* **Concept:** A malicious drone advertises a fake, very attractive path to the root.
* **Implementation:** In the RPL DIO (DODAG Information Object) message, the attacker must advertise a **Rank** that is significantly lower than its neighbors (e.g., Rank 128, implying it is directly next to the root), regardless of its actual position.

### Step 2: The Blackhole (Drop)

* **Concept:** Once traffic is routed to the attacker (due to the Sinkhole), it silently drops the packets.
* **Implementation:** In `RplRoutingProtocol::RouteInput()`:cpp
if (m_isMalicious) {
NS_LOG_INFO("Malicious Node " << m_nodeId << " dropping packet!");
return true; // Claim we handled it, but do not Forward()
}
```


```



---

## 4. Visualizing the Results (NetAnim)

The simulation **must** produce an XML trace for NetAnim.

* **Colors:**
* Root Node: **Blue**.
* Legitimate Drones: **Green**.
* Attacker Node: **Red**.


* **Expectation:** In NetAnim, we should see packet arrows converging on the Red node (Sinkhole) and stopping there (Blackhole), instead of reaching the Blue node (Root).

---

## 5. Coding Task List (How to assist me)

When I ask for code, please generate it in the following modular steps:

1. **Helper/Extensions:** Generate the C++ code for the custom `RplUwbObjectiveFunction`.
2. **Protocol Modification:** Show exactly which lines to change in `rpl-routing-protocol.cc` to add the `m_isMalicious` attribute and the packet drop logic.
3. **Simulation Script (`main.cc`):**
* Setup Nodes & Mobility.
* Configure LrWpanPhy (UWB mode).
* Install Internet Stack & RPL.
* **Crucial:** Select one node (e.g., Node 20) and set `IsMalicious = true`.
* Setup UDP Echo Server (Root) and Clients (Drones).
* Enable NetAnim traces.



Do not generate everything at once. Let's start with the **Protocol Modifications** required for the Blackhole attack.
