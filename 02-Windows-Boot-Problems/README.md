# Windows Boot Failure and SSD Replacement

[Back to portfolio](../README.md)

**Outcome:** Windows startup restored using a replacement SSD and a clean installation. Personal files were retained through existing cloud storage.

## 1. Problem Overview

My personal desktop computer developed a Windows startup problem after the SSD containing the operating system failed.

The computer attempted to boot from another installed drive, which did not contain Windows. I was prompted to install Windows on that drive.

## 2. Initial Symptoms

- The computer could no longer start Windows from its original SSD.
- The system attempted to boot from a secondary storage drive.
- A Windows installation prompt appeared because the secondary drive did not contain the operating system.

## 3. Troubleshooting Process

### Step 1 – Identify the affected boot drive

I identified the original Windows SSD as the affected storage device. The attempt to boot from a secondary drive indicated that the original Windows installation was unavailable.

### Step 2 – Assess the data recovery requirements

Before replacing the drive, I considered which personal files needed to be recovered. My important files were already stored in the cloud, so I retained access to them despite the SSD failure.

### Step 3 – Replace the SSD

I purchased a new SSD to replace the failed system drive and installed it in the computer.

### Step 4 – Prepare Windows installation media

I downloaded Windows and prepared a bootable USB installation drive. I then started the computer using the USB drive and installed Windows onto the new SSD.

### Step 5 – Configure the boot drive

I configured the replacement SSD as the system's boot drive. This allowed the computer to start the newly installed Windows operating system.

### Step 6 – Restore access to secondary storage

Following the Windows installation, the other storage drives did not operate as expected. I formatted those drives, after which they became usable again.

The underlying cause of the secondary drive issue was not established. Formatting erases data, so it is important to verify backups and identify the correct drive before performing this operation.

### Step 7 – Prepare storage for virtualisation

Once the computer was operational, I created a separate partition on the new SSD to provide dedicated storage for a virtual machine that I am developing.

## 4. Diagnosis

The observed symptoms and successful replacement indicated a problem affecting the original system SSD or its Windows installation.

The SSD was considered failed during the investigation. The exact internal fault mechanism and original drive health readings were not recorded, so the precise hardware failure remains unconfirmed.

## 5. Resolution and Verification

| Component or function | Result |
|---|---|
| Original Windows SSD | Replaced |
| New SSD | Windows installed successfully |
| System startup | Restored |
| Personal files from original SSD | Accessible through existing cloud storage |
| Secondary drives | Usable following formatting |
| Virtual machine storage | Separate partition created |

## 6. Final Outcome

The desktop computer was restored to a working state following the SSD replacement and clean Windows installation.

My existing cloud storage helped prevent the loss of personal files from the original SSD. I also restored access to the secondary drives and prepared a dedicated partition for future virtualisation work.

## 7. Lessons Learned

- Recognise the relationship between boot order, storage devices and operating system availability.
- Prepare bootable installation media when recovering from a failed system drive.
- Maintain backups of important files before storage replacement or formatting.
- Verify that the newly installed operating system boots successfully.
- Plan storage allocation for future operating system and virtualisation requirements.
- Document observed symptoms separately from the precise cause of a hardware failure.

## 8. Skills Demonstrated

- Windows startup troubleshooting.
- SSD diagnosis and replacement.
- Bootable USB installation media.
- Clean Windows installation.
- Boot drive configuration.
- Storage formatting and partition management.
- Cloud backup and recovery awareness.
- Preparation of storage for virtualisation.
- Systematic problem-solving and technical documentation.

---

**Project:** PC Troubleshooting Portfolio  
**Case Study:** 03 – Windows Boot Failure and SSD Replacement  
**Category:** Windows and Storage Troubleshooting  
**Environment:** Personal Desktop Computer  
**Status:** Windows startup restored.
