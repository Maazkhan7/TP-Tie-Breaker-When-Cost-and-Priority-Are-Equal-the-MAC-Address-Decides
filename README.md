<div align="center">

# ⚖️ STP Tie-Breaker — When Cost and Priority Are Equal, the MAC Address Decides

### Cisco Packet Tracer · Switching Series · Root Election, Port Roles and Sender Bridge ID Comparison

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-STP%20(802.1D)-orange?style=for-the-badge)
![Layer](https://img.shields.io/badge/OSI-Layer%202%20Switching-blueviolet?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-4%20x%20Catalyst%202950--24-success?style=for-the-badge)
![Tiebreaker](https://img.shields.io/badge/Decided%20By-Lowest%20MAC-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**Four switches in a square. Every link costs 19. Every priority is 32769.**
So how does S-4 choose between two perfectly equal paths? This lab proves it with `show spanning-tree` on all four switches.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [Bridge IDs and Root Election](#-bridge-ids-and-root-election)
4. [Verification Stage by Stage](#-verification-stage-by-stage)
5. [The Tie-Breaker Decision on S-4](#-the-tie-breaker-decision-on-s-4)
6. [Final STP Roles](#-final-stp-roles)
7. [STP Decision Order](#-stp-decision-order)
8. [How to Control the Outcome](#-how-to-control-the-outcome)
9. [Key Takeaways](#-key-takeaways)
10. [Next Labs](#-next-labs)
11. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | Which switch becomes the root bridge? | Lowest MAC among equal priorities |
| 2 | What are the root ports on S-2 and S-3? | `show spanning-tree` on S-2 and S-3 |
| 3 | S-4 has **two equal-cost paths** to the root. Which one does it use? | `show spanning-tree` on S-4 |
| 4 | Which port is blocked, and why? | The comparison of S-2's and S-3's Bridge IDs |

---

## 🗺️ Topology

```text
                      ┌───────────────────────────┐
                      │            S-1            │
                      │  32769 + 0001.6307.D621   │
                      │       👑 ROOT BRIDGE      │
                      └──┬─────────────────────┬──┘
                      Fa0/2                   Fa0/1
                    COST 19                 COST 19
                      │                       │
                   Fa0/2                    Fa0/1
   ┌──────────────────┴──┐               ┌────┴─────────────────┐
   │        S-2          │               │         S-3          │
   │ 32769+0060.5CA4.623B│               │ 32769+0001.6476.6C5E │
   └──────────────────┬──┘               └────┬─────────────────┘
                   Fa0/3                    Fa0/4
                    COST 19                 COST 19
                      │                       │
                   Fa0/3                    Fa0/4
                      │   🔴 BLOCKED          │   🟢 ROOT PORT
                      └──┐                 ┌──┘
                      ┌──┴─────────────────┴──┐
                      │          S-4          │
                      │ 32769+0060.2FCA.5E02  │
                      └───────────────────────┘
```

> 📸 `![Topology](images/topology.png)`

**Legend:** `D` = Designated · `R` = Root port · `B` = Blocked (Alternate)

| Link | Side A | Side B | Cost |
|------|--------|--------|:----:|
| 1 | S-1 Fa0/1 | S-3 Fa0/1 | 19 |
| 2 | S-1 Fa0/2 | S-2 Fa0/2 | 19 |
| 3 | S-2 Fa0/3 | S-4 Fa0/3 | 19 |
| 4 | S-3 Fa0/4 | S-4 Fa0/4 | 19 |

---

## 🪪 Bridge IDs and Root Election

All four switches use the default priority **32768 + VLAN 1 = 32769**, so the **MAC address** decides. The **lowest** Bridge ID wins.

| Rank | Switch | Priority | MAC Address | Result |
|:----:|--------|:--------:|-------------|--------|
| 🥇 1 | **S-1** | 32769 | `0001.6307.D621` | **ROOT BRIDGE** |
| 2 | S-3 | 32769 | `0001.6476.6C5E` | |
| 3 | S-4 | 32769 | `0060.2FCA.5E02` | |
| 4 | S-2 | 32769 | `0060.5CA4.623B` | |

> MAC addresses are compared byte by byte from the left. `0001.6307` is lower than `0001.6476`, which is lower than `0060.xxxx`.

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — S-1: The Root Bridge

```text
S-1# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.6307.D621
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.6307.D621

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    P2p
```

- 👑 `This bridge is the root` confirms S-1 won the election.
- 🟢 Both ports are **Designated / Forwarding**. The root bridge never blocks a port.

> 📸 `![Stage 1](images/01-s1-root.png)`

---

### ✅ Stage 2 — S-2: Root Port on Fa0/2

```text
S-2# show spanning-tree
VLAN0001
  Root ID    Priority    32769
             Address     0001.6307.D621
             Cost        19
             Port        2 (FastEthernet0/2)

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0060.5CA4.623B

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/2            Root FWD 19        128.2    P2p      <-- ✅ root port (direct to S-1)
Fa0/3            Desg FWD 19        128.3    P2p      <-- 🟢 designated toward S-4
```

- S-2 is **one hop** from the root (cost 19) through Fa0/2.
- Fa0/3 is **Designated**: S-2 has a lower root path cost (19) than S-4 (38) on that segment, so S-2 owns the segment.

> 📸 `![Stage 2](images/02-s2.png)`

---

### ✅ Stage 3 — S-3: Root Port on Fa0/1

```text
S-3# show spanning-tree
VLAN0001
  Root ID    Priority    32769
             Address     0001.6307.D621
             Cost        19
             Port        1 (FastEthernet0/1)

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.6476.6C5E

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Root FWD 19        128.1    P2p      <-- ✅ root port (direct to S-1)
Fa0/4            Desg FWD 19        128.4    P2p      <-- 🟢 designated toward S-4
```

> 📸 `![Stage 3](images/03-s3.png)`

---

### ✅ Stage 4 — S-4: The Tie (Root Cost 38 Both Ways)

```text
S-4# show spanning-tree
VLAN0001
  Root ID    Priority    32769
             Address     0001.6307.D621
             Cost        38                          <-- 19 + 19
             Port        4 (FastEthernet0/4)         <-- chosen path: via S-3
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0060.2FCA.5E02

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/3            Altn BLK 19        128.3    P2p      <-- 🔴 blocked (toward S-2)
Fa0/4            Root FWD 19        128.4    P2p      <-- ✅ root port (toward S-3)
```

**🔎 Analysis**

| Path from S-4 to the root | Calculation | Cost |
|---------------------------|-------------|:----:|
| Via **S-2** (Fa0/3) | 19 (S-4→S-2) + 19 (S-2→S-1) | **38** |
| Via **S-3** (Fa0/4) | 19 (S-4→S-3) + 19 (S-3→S-1) | **38** |

The costs are **identical**, so STP must use the next tie-breaker.

> 📸 `![Stage 4](images/04-s4.png)`

---

## 🧠 The Tie-Breaker Decision on S-4

S-4 receives a BPDU on each of its two ports. They are identical in **root ID** and **root path cost**. The next field it compares is the **sender's Bridge ID**.

| Compare | BPDU on Fa0/3 (from S-2) | BPDU on Fa0/4 (from S-3) | Winner |
|---------|--------------------------|--------------------------|:------:|
| Root path cost | 19 | 19 | tie |
| Sender priority | 32769 | 32769 | tie |
| **Sender MAC** | `0060.5CA4.623B` | `0001.6476.6C5E` | **S-3** ✅ (lower) |

```text
   0001.6476.6C5E  (S-3)   <   0060.5CA4.623B  (S-2)
   └─ lower MAC wins ─┘
```

**Result:** S-4 chooses **S-3** as its path to the root.

- ✅ **S-4 Fa0/4 → Root port** (Forwarding)
- 🔴 **S-4 Fa0/3 → Alternate port** (Blocked)

> 💬 **Annotation in the lab:** *"S-4: cost and priority are equal, so S-4 checks the MAC addresses of S-2 and S-3 and decides which one becomes the root port and which one is blocked."*

> ⚠️ **Remember:** STP always prefers the **lowest** value. The switch with the **lower** MAC (S-3) wins, and the interface facing the other one (S-4 Fa0/3, facing S-2) is blocked. Only the S-4 end is blocked: S-2 Fa0/3 stays Designated and forwarding.

---

## 📊 Final STP Roles

| Switch | Port | Role | State | Connects To |
|--------|------|:----:|:-----:|-------------|
| **S-1** | Fa0/1 | Designated | FWD | S-3 Fa0/1 |
| **S-1** | Fa0/2 | Designated | FWD | S-2 Fa0/2 |
| **S-2** | Fa0/2 | **Root** | FWD | S-1 Fa0/2 |
| **S-2** | Fa0/3 | Designated | FWD | S-4 Fa0/3 |
| **S-3** | Fa0/1 | **Root** | FWD | S-1 Fa0/1 |
| **S-3** | Fa0/4 | Designated | FWD | S-4 Fa0/4 |
| **S-4** | Fa0/4 | **Root** | FWD | S-3 Fa0/4 |
| **S-4** | Fa0/3 | **Alternate** | **BLK** 🔴 | S-2 Fa0/3 |

**Resulting loop-free tree**

```text
            S-1 (root)
           /          \
        S-2            S-3
                         \
                          S-4          (S-2 ✖ S-4 link is blocked on S-4's side)
```

---

## 📐 STP Decision Order

When STP chooses the best path toward the root, it compares in this order and stops at the first difference:

| Step | Compare | Winner | In this lab |
|:----:|---------|--------|-------------|
| 1️⃣ | **Root path cost** | Lowest | 38 vs 38, tie |
| 2️⃣ | **Sender Bridge ID** (priority, then MAC) | Lowest | priority tie, **MAC decides: S-3** ✅ |
| 3️⃣ | Sender Port ID | Lowest | not needed |
| 4️⃣ | Local Port ID | Lowest | not needed |

---

## 🎛️ How to Control the Outcome

Relying on MAC addresses means the result depends on hardware, which is risky in production. Use these tools instead:

| Goal | Command |
|------|---------|
| Choose the root bridge | `spanning-tree vlan 1 priority 4096` (or `root primary`) |
| Prefer a path through a specific neighbor | Lower that neighbor's priority |
| Prefer a specific port | `spanning-tree cost <value>` on the receiving port |
| Influence from the sender side | `spanning-tree port-priority <value>` |

---

## 🎓 Key Takeaways

1. 👑 **Root bridge election: lowest priority, then lowest MAC.** S-1 won on the lowest MAC.
2. 💰 **Cost is compared first.** S-4's two paths both cost 38, so cost could not decide.
3. 🪪 **The sender's Bridge ID is the next tie-breaker**, and the **lowest** wins. `0001.6476.6C5E` (S-3) beat `0060.5CA4.623B` (S-2).
4. 🔴 **Exactly one port is blocked to break the loop.** It is on S-4 (Fa0/3), facing the losing neighbor.
5. 🟢 **The other end of the blocked link stays forwarding.** S-2 Fa0/3 is Designated.
6. 🧩 Every port role can be explained with the same rules: Root = best path to the root, Designated = best path onto a segment, Alternate = everything else.
7. ⚠️ **Do not leave it to the MAC address in real networks.** Set the root bridge and the preferred paths on purpose.

---

## 🚀 Next Labs

- [ ] Change S-2's priority to `4096` and watch the root bridge move
- [ ] Make S-2 the preferred path for S-4 and verify the blocked port moves to Fa0/4
- [ ] **Port priority** as the third tie-breaker
- [ ] Failure test: shut down S-3 Fa0/4 and watch S-4 Fa0/3 take over
- [ ] **Rapid PVST+** and **PortFast**

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#STP` `#SpanningTree` `#BridgeID` `#PathSelection` `#Switching` `#CiscoPacketTracer`

</div>
