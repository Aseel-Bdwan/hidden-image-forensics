# Hash Records

## Overview

This section contains the SHA-256 hash values calculated during the practical investigation. These values are used to verify the integrity of the evidence files, working copy, and extracted data.

## SHA-256 Hash Values

| File Description | File Name | SHA-256 Hash |
|---|---|---|
| Original JPEG Image | `landscape.jpg` | `2019d05329999fe9be21d7850deeb77d3f2e0a22e86ba8ec3cdb320b3185130d` |
| Original Confidential Text | `confidential.txt` | `efd54cf3d0caf4e9ab59e19876d6989b2cfbbd6b4f1778b1181520a323bebca7` |
| Suspicious Evidence Image | `suspicious.jpg` | `f14895a31b40e3b693b39b96c3722f09fd9761eed0ec38bff554ebe6c47df2b3` |
| Working Copy | `suspicious_working.jpg` | `f14895a31b40e3b693b39b96c3722f09fd9761eed0ec38bff554ebe6c47df2b3` |
| Extracted Text File | `steghide_extracted.txt` | `efd54cf3d0caf4e9ab59e19876d6989b2cfbbd6b4f1778b1181520a323bebca7` |

## Hash Verification Results

### 1. Evidence and Working Copy

The SHA-256 hash of the suspicious evidence image matches the hash of its working copy.

**Result:** The two files have identical hash values.

### 2. Original and Extracted Text Files

The SHA-256 hash of the extracted text file matches the hash of the original confidential text file.

**Result:** The extracted file is identical to the original text file.

## Post-Transfer Hash Verification

After transferring the evidence files from Kali Linux to Windows, SHA-256 hashes were recalculated using PowerShell to verify that the files remained unchanged.

The hashes of the following files matched their original values recorded in Kali Linux:

- Original JPEG image (`landscape.jpg`).
- Original confidential text file (`confidential.txt`).
- Suspicious evidence image (`suspicious.jpg`).
- Working copy (`suspicious_working.jpg`).
- Extracted text file (`confidential.txt`).

**Result:** All five files passed the post-transfer integrity verification.

A screenshot of the PowerShell hash results is included as supporting documentation.

## Pre-Transfer and Post-Transfer Verification

The values in the table above were recorded in Kali Linux before transfer ([Kali hash record](hash_records.txt)). After the files were transferred to Windows on 26 December 2026, SHA-256 hashes were recalculated using PowerShell. All five values matched the Kali Linux records.

![Post-Transfer Hash Verification](../04_Chain_of_Custody/09_Post_Transfer_Hash_Verification.png)

## Conclusion

The SHA-256 comparisons confirmed that the working copy matches the suspicious evidence image and that the extracted text file matches the original confidential text file.

These results support the integrity verification of the files examined during the practical investigation.

**Note:** All hash values were calculated using the SHA-256 algorithm in Kali Linux as part of a controlled forensic simulation.
