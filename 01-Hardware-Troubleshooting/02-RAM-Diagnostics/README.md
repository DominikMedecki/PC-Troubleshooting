# RAM Detection and DIMM Slot Diagnostics

[Back to portfolio](../../README.md)

## 1. Problem Overview

During a memory upgrade and configuration check on my personal desktop computer, I encountered an issue where the BIOS reported only 8 GB of installed memory despite three RAM modules being installed.

The expected total capacity was 16 GB. I investigated whether the issue was related to an individual memory module, the memory configuration or a motherboard DIMM slot.

## 2. Initial Symptoms

- Three memory modules were installed: two 4 GB modules and one 8 GB module.
- The BIOS reported only 8 GB of memory.
- Some memory configurations caused the computer to repeatedly restart.

## 3. Troubleshooting Process

### Step 1 – Check memory detection in BIOS

I checked the reported memory capacity in the BIOS and compared it with the installed RAM.

| Installed memory | Expected capacity | Detected capacity |
|---|---:|---:|
| 8 GB + 4 GB + 4 GB | 16 GB | 8 GB |

### Step 2 – Isolate the RAM modules

I tested the 8 GB module separately and the two 4 GB modules together.

| Configuration | Observation |
|---|---|
| 8 GB module alone | Computer operated successfully |
| Two 4 GB modules together | Computer operated successfully |
| Three modules installed | BIOS reported only 8 GB |

These observations indicated that the memory modules could operate in at least some configurations. Further investigation was necessary to establish the cause of the missing capacity.

### Step 3 – Investigate memory slot configurations

I tested different combinations of occupied motherboard RAM slots. During the investigation, a configuration involving slots 1, 2 and 4 caused repeated restarts.

I then tested a single memory module in slot 2 and observed the computer repeatedly restarting.

### Step 4 – Compare results

Testing different configurations helped narrow the investigation to a possible issue associated with slot 2 or the memory subsystem. The results did not establish the underlying hardware cause.

## 4. Diagnosis

A possible fault associated with DIMM slot 2 was identified through component isolation and comparison of the observed behaviour.

The remaining possibilities included a motherboard or memory-channel issue, poor contact, incompatible memory settings or another configuration-related problem.

The exact motherboard model, memory specifications and additional diagnostic results were not recorded at the time, so the root cause remains unconfirmed.

## 5. Resolution and Verification

The investigation established that the computer could operate with the 8 GB module alone and the two 4 GB modules together.

A fully working 16 GB configuration and final repair have not been verified in the available case notes.

## 6. Final Outcome

The investigation narrowed the problem from a general memory detection issue to a suspected RAM slot or memory-subsystem problem. Further verification would be required to confirm the faulty component and restore the expected memory capacity.

## 7. Lessons Learned

- Compare installed hardware with the capacity reported by the BIOS.
- Change one variable at a time when isolating a hardware fault.
- Record which memory modules and slot combinations succeed or fail.
- Consult the motherboard manual for supported memory configurations.
- Distinguish a suspected cause from a confirmed component failure.

## 8. Skills Demonstrated

- BIOS hardware diagnostics.
- RAM capacity verification.
- Component isolation and comparative testing.
- Motherboard DIMM slot investigation.
- Systematic troubleshooting and fault identification.
- Technical documentation.

---

**Project:** PC Troubleshooting Portfolio  
**Case Study:** 02 – RAM Detection and DIMM Slot Diagnostics  
**Category:** Hardware Troubleshooting  
**Environment:** Personal Desktop Computer  
**Status:** Investigation documented; root cause unconfirmed.
