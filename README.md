## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | HEMAVARSHA T K | **Reg. No.:** |26005666 |
|---|---|---|---|
| **Date:** |01-12-2026 | **Batch / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="893" height="677" alt="Screenshot 2026-12-01 140129" src="https://github.com/user-attachments/assets/a0abaf4a-559b-4f8a-94c0-07d238c39a92" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection
<img width="1460" height="1168" alt="WhatsApp Image 2026-12-01 at 2 25 31 PM" src="https://github.com/user-attachments/assets/6eb7e82c-4370-433e-b286-347cbda0fa8d" />



| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | ON | ON | ON |
| 2 | ON | OFF | OFF |
| 3 | OFF | ON | OFF |
| 4 | OFF | OFF | ON |

## B. CROSS CONNECTION

### Circuit diagram

<img width="1256" height="758" alt="Screenshot 2026-12-01 140810" src="https://github.com/user-attachments/assets/351f71d9-1933-49bc-930f-0256eeaf3f61" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1600" height="1200" alt="WhatsApp Image 2026-12-01 at 2 25 32 PM" src="https://github.com/user-attachments/assets/6cff19c7-82a5-411e-8b7c-55002e5593f4" />


| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | ON | ON | OFF |
| 2 | ON | OFF | ON |
| 3 | OFF | ON | ON |
| 4 | OFF | OFF | OFF |


## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
