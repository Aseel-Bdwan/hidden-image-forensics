# Chain of Custody

## Overview

This section documents the handling of digital evidence throughout the practical investigation, including preparation, receipt, preservation, examination, extraction, and transfer. All activities were performed as part of a controlled forensic simulation.

## Chain of Custody Record

| Record ID | Evidence ID | Date | Activity | Responsible Party | Purpose |
|---|---|---|---|---|---|
| COC-01 | E-01 | 25 December 2026 | Prepared the original JPEG image | Aseel | Initial simulation setup |
| COC-02 | E-02 | 25 December 2026 | Created the suspicious image using Steghide | Aseel | Simulate an image containing hidden data |
| COC-03 | E-02 | 25 December 2026 | Received and documented the suspicious image as digital evidence | Aseel | Start the evidence handling record |
| COC-04 | E-02 | 25 December 2026 | Recorded the SHA-256 hash of the suspicious image | Aseel | Establish an integrity reference |
| COC-05 | E-03 | 25 December 2026 | Created a working copy of the suspicious image | Aseel | Preserve the evidence image during examination |
| COC-06 | E-03 | 25 December 2026 | Examined the working copy using Stegseek and Steghide | Aseel | Detect and extract hidden data |
| COC-07 | E-04 | 25 December 2026 | Extracted and examined the hidden text file | Aseel | Recover and inspect the concealed information |
| COC-08 | E-04 | 25 December 2026 | Calculated and compared the SHA-256 hash | Aseel | Verify the integrity of the extracted file |
| COC-09 | E-01 to E-04, confidential.txt | 26 December 2026 | Transferred the files from Kali Linux to Windows | Aseel | Prepare the files for documentation and submission |
| COC-10 | E-01 to E-04, confidential.txt | 26 December 2026 | Recalculated SHA-256 hashes using PowerShell and compared them with the Kali Linux values | Aseel | Verify file integrity after transfer |
| COC-11 | E-01 to E-04, confidential.txt | 26 December 2026 | Uploaded copies of the files to the GitHub repository | Aseel | Project submission |

## Evidence Handling Notes

- The original JPEG image was kept separate from the suspicious image.
- The suspicious image was documented as received evidence before examination.
- A working copy was used during the forensic examination.
- SHA-256 hashes were calculated to verify file integrity.
- The extracted file was compared with the original text file using SHA-256.

**Note:** COC-01 to COC-08 were performed on 25 December 2026, approximately between 6:30 PM and 10:00 PM (Jordan Time, UTC+3). COC-09 and COC-10 were performed on 26 December 2026. Exact timestamps for individual activities were not recorded.

**Note:** Kali Linux screenshots show the virtual machine time zone (America/New_York, UTC-5).

## Post-Transfer Integrity Verification

After the transfer from Kali Linux to Windows, SHA-256 hashes were recalculated using PowerShell. The values matched the original Kali Linux records, confirming that the files remained unchanged during transfer.

![Post-Transfer Hash Verification](09_Post_Transfer_Hash_Verification.png)

**Note:** This record represents a controlled forensic simulation and does not describe an actual evidence transfer from a real company or suspect's device.
