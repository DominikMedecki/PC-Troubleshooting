# PSU Failure Diagnosis and Replacement

[Back to portfolio](../../README.md)

**Outcome:** Power-on functionality restored after PSU substitution. BIOS checks confirmed basic hardware detection.

## 1. Problem Overview

The computer failed to power on following a suspected issue with the power supply unit (PSU).

The day before the failure, I cleaned the inside of my computer using a can of compressed air. During cleaning, I sprayed air throughout the computer, including the PSU, causing its internal fan to spin.

The computer continued working that day, although it did not appear to be operating normally.

The following day, I attempted to turn on the computer, but it would no longer start.

The compressed-air cleaning was considered a possible contributing factor, although I could not confirm whether it caused internal PSU damage.

## 2. Initial Symptoms

The following symptoms were identified:

- Computer would not power on.
- A clicking sound could be heard coming from the PSU when pressing the power button.
- The problem occurred shortly after cleaning the computer with compressed air.

The clicking sound suggested a possible PSU fault, but further investigation was required.

## 3. Troubleshooting Process

I followed a systematic troubleshooting process to identify the potential cause before replacing any hardware.

### Step 1 – External Power Checks

I started with basic external checks:

- Inspected the power cable for visible damage.
- Checked that the power cable was securely connected.
- Confirmed that the computer was connected to a power source.
- Attempted to power on the computer again.

The issue remained, and the PSU continued clicking.

### Step 2 – Power Discharge

I attempted to discharge any residual electrical energy from the computer.

The process involved:

1. Disconnecting the computer from the mains power.
2. Pressing the power button while the computer was unplugged.
3. Reconnecting the power cable.
4. Attempting to power on the computer again.

This did not resolve the problem.

### Step 3 – Internal Hardware Connections

I opened the computer and inspected the internal connections to check whether anything had become disconnected.

The checks included:

- 24-pin motherboard power connection.
- CPU power connection.
- Front-panel power switch connection.
- Reset switch connection.
- General internal cable connections.

No disconnected cables or obvious connection problems were identified.

### Step 4 – CMOS Reset

I reset the CMOS by removing and reinstalling the motherboard's CMOS battery.

This was done to rule out a potential BIOS configuration issue.

After resetting the CMOS, I attempted to power on the computer again.

The problem remained, and the PSU continued clicking when the power button was pressed.

### Step 5 – PSU Voltage Testing

As the original PSU was modular, I wanted to investigate whether the issue could be isolated to an individual cable or connection.

I used a multimeter to investigate PSU output voltages and modular cable connections during the fault diagnosis. This historical account records the diagnostic method and observations.

I also had spare cables from the same manufacturer, which I had purchased separately as upgraded replacement cables.

The purpose of this investigation was to determine whether the issue could be related to an individual cable, connection or the PSU itself.

I no longer have the exact voltage readings available, as the troubleshooting took place over six months ago.

The PSU continued exhibiting the same symptoms, and the computer remained unable to power on.

## 4. Diagnosis

After completing the initial troubleshooting checks, I suspected that the original power supply unit was faulty.

The main indicators were:

- The computer consistently failed to power on.
- A clicking sound came from the PSU when attempting to start the computer.
- Basic power and internal connection checks did not resolve the problem.
- Resetting the CMOS did not change the behaviour.
- The investigation did not identify an obvious isolated cable or connection issue.

The compressed-air cleaning was considered a possible contributing factor because the PSU fan had been allowed to spin during cleaning. However, I could not establish whether this caused internal damage or a short circuit.

## 5. Resolution – PSU Replacement

After completing the initial investigation, I tested the computer with a working replacement PSU rated at 450 W.

I disconnected and removed the original PSU before installing the replacement unit.

Once the replacement PSU was connected, I attempted to power on the computer.

**The computer successfully powered on using the replacement PSU.**

This substitution test provided the strongest evidence that the original PSU or its associated power-delivery connections were responsible for the immediate power-on failure. The exact internal failure mechanism was not established.

## 6. Post-Repair Verification

After successfully powering on the computer, I entered the BIOS to verify that the main hardware components were still being detected.

I checked the following:

| Component | Verification |
|---|---|
| RAM | Memory was detected in BIOS |
| CPU | CPU temperature was visible |
| GPU | Graphics card was detected |
| Storage | Storage devices were detected |

All the components I checked were detected in the BIOS. These observations verified basic hardware recognition following the PSU replacement. They did not constitute full component stress testing.

## 7. Final Outcome

The computer successfully powered on following replacement of the original PSU.

The replacement resolved the immediate issue, and BIOS checks confirmed that the main hardware components were still being detected.

No obvious additional hardware problem was identified during the BIOS checks. The precise cause of the original PSU failure remains unconfirmed.

## 8. Diagnostic Evidence and Confidence

| Finding | Evidence | Confidence |
|---|---|---|
| Original power-delivery fault | Repeated failure to start and successful startup with the replacement PSU | High |
| Possible contribution from compressed-air cleaning | Timing of the failure after cleaning | Unconfirmed |
| Basic hardware recovery | Successful power-on and BIOS hardware recognition | Verified |
| Exact internal PSU failure | No recorded voltage readings or internal component diagnosis | Unconfirmed |

## 9. Lessons Learned

This troubleshooting experience reinforced several important hardware diagnostic practices:

- Always begin with basic external power checks before investigating internal hardware.
- Perform appropriate power-discharge procedures when troubleshooting a computer that will not start.
- Inspect motherboard and front-panel connections before replacing components.
- A clicking sound from a PSU can indicate a fault, but it is not conclusive on its own.
- Use appropriate electrical testing methods when investigating PSU outputs and connections.
- Verify modular cable compatibility with the exact PSU model before using replacement cables.
- Always verify that other hardware components are still detected after replacing a potentially faulty PSU.
- When cleaning a computer with compressed air, prevent fans from spinning freely at excessive speeds.

## 10. Skills Demonstrated

- Hardware troubleshooting and fault investigation.
- Power Supply Unit (PSU) diagnosis and replacement.
- Multimeter voltage testing.
- Modular PSU cable and connection investigation.
- Internal hardware connection inspection.
- CMOS reset procedures.
- BIOS hardware verification.
- Post-repair testing.
- Systematic problem-solving.
- Technical documentation.

---

**Project:** PC Troubleshooting Portfolio  
**Case Study:** 01 – PSU Failure Diagnosis and Replacement  
**Category:** Hardware Troubleshooting  
**Environment:** Personal Desktop Computer  
**Status:** Power-on issue resolved; precise failure mechanism unconfirmed.
