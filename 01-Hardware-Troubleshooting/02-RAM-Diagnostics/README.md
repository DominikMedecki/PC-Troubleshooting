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

The three modules would not operate together successfully. I therefore selected the two 4 GB modules, which had worked together during testing, retaining a total of 8 GB and using a dual-channel configuration instead of the single 8 GB module.

| Configuration | Total capacity | Outcome |
|---|---:|---|
| One 8 GB module | 8 GB | Working single-module configuration |
| Two 4 GB modules | 8 GB | Selected working configuration for dual-channel operation |
| One 8 GB and two 4 GB modules | 16 GB | Unsuccessful configuration |

Using the two 4 GB modules provided a practical workaround. The precise DIMM slot fault and full 16 GB capacity remained unresolved.

## 6. Final Outcome

The computer remained usable with two 4 GB modules. I chose this arrangement to retain 8 GB of memory while benefiting from dual-channel operation. The investigation narrowed the likely fault to the memory configuration or subsystem, and the original 16 GB configuration remained unresolved.

## 7. Lessons Learned

- Compare installed hardware with the capacity reported by the BIOS.
- Change one variable at a time when isolating a hardware fault.
- Record which memory modules and slot combinations succeed or fail.
- Consult the motherboard manual for supported memory configurations.
- Distinguish a suspected cause from a confirmed component failure.
- Consider memory configuration and channel operation when selecting a practical workaround.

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
**Status:** Working 8 GB configuration restored; root cause unconfirmed.
