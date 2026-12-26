# Evidence Log

This section documents the digital evidence used during the practical investigation, including evidence identification, descriptions, sources, collection methods, and SHA-256 hash values.

| Evidence ID | Evidence Description | File Name | Source | Collection Method |
|---|---|---|---|---|
| E-01 | Original JPEG image before embedding | `landscape.jpg` | Prepared for the simulation | Saved in the original folder |
| E-02 | Suspicious JPEG image containing hidden data | `suspicious.jpg` | Prepared during the simulation | Data embedded using Steghide |
| E-03 | Working copy of the suspicious image | `suspicious_working.jpg` | Copied from E-02 | File copy |
| E-04 | Extracted confidential text file | `steghide_extracted.txt` | Extracted from E-03 | Extracted using Steghide |

## Acquisition Time and Tool Information

The practical investigation activities were performed on 25 December 2026, approximately between 6:30 PM and 10:00 PM (Jordan Time, UTC+3). Evidence transfer and post-transfer hash verification were performed on 26 December 2026. Exact timestamps for individual activities were not recorded.

**Note:** Kali Linux screenshots show the virtual machine time zone (America/New_York, UTC-5).

The following tool versions were used during the investigation:

| Tool | Version | Purpose |
|---|---|---|
| Steghide | 0.6.0 | Embedding and extracting hidden files |
| Stegseek | 0.6 | Detecting hidden data and attempting password recovery |
| GNU coreutils (sha256sum) | 9.10 | Calculating SHA-256 hashes |

## SHA-256 Hash Values

| Evidence ID | SHA-256 |
|---|---|
| E-01 | `2019d05329999fe9be21d7850deeb77d3f2e0a22e86ba8ec3cdb320b3185130d` |
| E-02 | `f14895a31b40e3b693b39b96c3722f09fd9761eed0ec38bff554ebe6c47df2b3` |
| E-03 | `f14895a31b40e3b693b39b96c3722f09fd9761eed0ec38bff554ebe6c47df2b3` |
| E-04 | `efd54cf3d0caf4e9ab59e19876d6989b2cfbbd6b4f1778b1181520a323bebca7` |

## Verification Notes

- E-02 and E-03 have identical SHA-256 values, confirming that the working copy matches the suspicious evidence image.
- E-04 has the same SHA-256 value as the original confidential text file before embedding, confirming that the extracted file is identical to the original.

## Supporting Screenshots

| Evidence ID | Screenshot |
|---|---|
| E-01 | [Original files](../02_Investigation_Steps/03_Original_Files.png) |
| E-02 | [Embedding](../02_Investigation_Steps/05_Steghide_Embed.png), [Evidence hash](../02_Investigation_Steps/06_Evidence_Hash.png) |
| E-03 | [Working copy hash](../02_Investigation_Steps/07_Working_Copy_Hash.png) |
| E-04 | [Extraction](../02_Investigation_Steps/11_Steghide_Extract.png), [Hash comparison](../02_Investigation_Steps/13_Hash_Comparison.png) |
| Tools | [Tool versions](../02_Investigation_Steps/01_Tool_Versions.png) |

**Note:** All evidence files were prepared as part of a controlled forensic simulation using fictional data. They do not represent evidence collected from an actual suspect's device.
