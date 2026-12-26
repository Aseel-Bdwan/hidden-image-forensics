# Final Digital Forensic Investigation Report

## Project Title

**THE BETRAYAL BEHIND THE IMAGE**

*Digital Forensic Investigation of Hidden Data in Images*

**Team Members:** Aseel Bdwan (202310320), Besan Bader (202310617)
**Instructor:** Dr. Layla Al-bdour

---

## 1\. Abstract

This project demonstrates how confidential information can be concealed inside JPEG images using image steganography and how digital forensic tools can be used to detect and extract hidden data.

The practical investigation was conducted in a Kali Linux environment using Steghide, Stegseek, and SHA-256 hashing. A fictional confidential text file was embedded inside a JPEG image. The resulting image was then examined as suspicious digital evidence.

The investigation successfully detected possible hidden data, recovered the password using Stegseek, extracted the concealed file using Steghide, and verified its integrity by comparing SHA-256 hash values.

The results demonstrate how steganography detection, data extraction, and hash verification can support a digital forensic investigation.

## 2\. Introduction

Digital steganography is a technique used to hide information inside another file, such as an image, audio file, or video, without making the hidden information immediately noticeable.

Unlike encryption, which makes information unreadable, steganography attempts to conceal the existence of the information itself.

This technique can be misused to transfer confidential information without attracting attention. Therefore, digital forensic investigators may need to examine suspicious files to determine whether hidden data exists and whether it can be recovered.

This project focuses on examining JPEG images that may contain concealed information using Steghide and Stegseek.

## 3\. Case Scenario

A technology company discovers that its competitor has obtained confidential information about upcoming business deals before their official announcement.

An internal investigation identifies suspicious activity associated with an employee named Sherif, who works in the IT department. The investigation reveals that his account has repeatedly sent JPEG images to an external email address and that he has access to confidential IT department files.

The internal investigation team also discovers that information about a specific deal assigned exclusively to the IT department has reached the competitor. This raises suspicion that the information may have been leaked from within that department.

Sherif had worked for the company for ten years and was previously considered a loyal and capable employee. However, his behavior changed after he lost an expected promotion to an employee with less experience. There were also indications that the promotion decision may have involved unfair practices.

At the same time, Sherif was facing personal difficulties related to his son's serious illness and the high cost of treatment. Later, the investigation discovers that his son had passed away approximately two months before the data leak was identified.

The investigation team suspects that Sherif may have used image steganography to hide confidential company information inside JPEG images and transfer it to an external party in exchange for money.

The suspicious images and the internal investigation summary are referred to the Digital Forensics Team for technical examination.

**Important:** This scenario is fictional and is used for educational purposes. The practical investigation simulates the technical examination of an image containing hidden data. It does not use evidence collected from an actual employee or company.

## 4\. Investigation Question

Does the suspicious image contain a hidden file, and can the concealed data be extracted and examined while maintaining evidence integrity?

**Scope:** The examination covers the supplied JPEG image, hidden-data extraction, and integrity verification. Email records, access logs, and employee devices are outside this scope.

## 5\. Project Objectives

The main objectives of this project are:

- Understand image steganography and its role in digital forensics.
- Use Steghide to examine images and extract hidden data.
- Use Stegseek to detect Steghide-embedded data and attempt password recovery.
- Use SHA-256 hashes to verify file integrity.
- Document evidence handling using a Chain of Custody record.
- Analyze the extracted file and document the investigation findings.

## 6\. Tools and Environment

The practical investigation was performed using the following tools:

| Tool | Version | Purpose |
|---|---|---|
| Kali Linux | Virtual machine | Investigation environment |
| Steghide | 0.6.0 | Hiding and extracting files |
| Stegseek | 0.6 | Detecting hidden data and recovering the password |
| sha256sum (GNU coreutils) | 9.10 | Verifying file integrity |

## 7\. Investigation Methodology

The practical investigation was divided into two main phases.

### Phase 1: Simulation Setup

First, the investigation environment was prepared using Kali Linux. Steghide and Stegseek were installed and their versions were checked.

An original JPEG image named `landscape.jpg` and a fictional confidential text file named `confidential.txt` were prepared.

The text file contained the following fictional information:

**CONFIDENTIAL - IT DEPARTMENT**

- Project: Secure Network Upgrade
- Deal Value: $250,000
- Client: ABC Technology
- Status: Pending Approval

The SHA-256 hash of the original text file was calculated before embedding it inside the image.

Steghide was then used to hide the text file inside a copy of the original JPEG image. The resulting image was saved as `suspicious.jpg` and prepared as simulated digital evidence.

### Phase 2: Forensic Examination

The suspicious image was documented as digital evidence, and its SHA-256 hash was calculated.

A working copy named `suspicious_working.jpg` was created to perform the examination without directly modifying the evidence image.

The SHA-256 hash of the working copy was calculated and compared with the original evidence image hash.

Next, Stegseek was used with the `--seed` option to examine the image for possible Steghide-embedded data.

After detecting possible hidden data, an extraction attempt was performed using Steghide with an incorrect password. The attempt failed.

A sample password list was then used with Stegseek, which successfully recovered the password and extracted the hidden file.

Finally, Steghide was independently used to extract the hidden file from the working copy. The extracted file was examined, and its SHA-256 hash was calculated and compared with the original confidential text file hash.

Screenshots of all practical steps are available in [Investigation Steps](<../02_Investigation_Steps/README.md>).

## 8\. Investigation Results

The practical examination produced the following results:

### 8.1 Detection of Hidden Data

Stegseek was used with the `--seed` option and returned the following information:

- Possible hidden data was detected.
- Plain size: 169 Bytes.
- Encryption algorithm: Rijndael-128.
- Encryption mode: CBC.

This result indicated that the image potentially contained data embedded using Steghide.

### 8.2 Incorrect Password Attempt

An extraction attempt was performed using an incorrect password.

Steghide returned the following error:

`steghide: could not extract any data with that passphrase!`

This confirmed that the attempted password was incorrect.

### 8.3 Password Recovery

Stegseek was then executed using a sample password list.

The tool successfully recovered the correct password and extracted the hidden file.

### 8.4 File Extraction

Steghide was independently used with the recovered password to extract the concealed text file.

The extracted file was successfully opened, and its contents were readable.

The extracted file contained the same fictional confidential information that had been prepared during the simulation.

### 8.5 Hash Verification

SHA-256 hashes were calculated for the original image, original text file, suspicious image, working copy, and extracted text file.

The following table presents the recorded results:

| File | SHA-256 Hash |
| --- | --- |
| Original JPEG (`landscape.jpg`) | `2019d05329999fe9be21d7850deeb77d3f2e0a22e86ba8ec3cdb320b3185130d` |
| Original Text (`confidential.txt`) | `efd54cf3d0caf4e9ab59e19876d6989b2cfbbd6b4f1778b1181520a323bebca7` |
| Suspicious Image (`suspicious.jpg`) | `f14895a31b40e3b693b39b96c3722f09fd9761eed0ec38bff554ebe6c47df2b3` |
| Working Copy (`suspicious_working.jpg`) | `f14895a31b40e3b693b39b96c3722f09fd9761eed0ec38bff554ebe6c47df2b3` |
| Extracted Text (`steghide_extracted.txt`) | `efd54cf3d0caf4e9ab59e19876d6989b2cfbbd6b4f1778b1181520a323bebca7` |

### 8.6 Hash Comparison Results

Two important comparisons were performed:

**First: Suspicious Image and Working Copy**

The SHA-256 values of `suspicious.jpg` and `suspicious_working.jpg` were identical.

This confirms that the working copy matches the suspicious evidence image at the time of verification.

**Second: Original and Extracted Text Files**

The SHA-256 values of `confidential.txt` and `steghide_extracted.txt` were identical.

This confirms that the extracted text file is identical to the original confidential text file.

## 9\. Evidence Handling and Documentation

| Evidence ID | File | Related Finding |
|---|---|---|
| E-01 | landscape.jpg | Original image before embedding |
| E-02 | suspicious.jpg | Contains the hidden data |
| E-03 | suspicious_working.jpg | Matches E-02; used for examination |
| E-04 | steghide_extracted.txt | Matches the original text file |

Full records: [Evidence Log](../03_Evidence_Log/README.md), [Chain of Custody](../04_Chain_of_Custody/README.md), [Hash Records](../05_Hash_Records/README.md)

Evidence handling was documented throughout the practical investigation.

The project included:

- An Evidence Log containing evidence identifiers, descriptions, file names, sources, and hash values.
- A Chain of Custody record documenting the sequence of evidence preparation, receipt, preservation, examination, and extraction.
- SHA-256 hash records documenting file integrity verification.
- Separate folders for original files, suspicious evidence, working copies, and extracted files.

A working copy was used during the forensic examination to preserve the suspicious evidence image.

All practical activities were performed as part of a controlled forensic simulation.

After transferring the evidence files from Kali Linux to Windows, SHA-256 hashes were recalculated using PowerShell. The results matched the original hash values recorded in Kali Linux for the five verified files, confirming that their integrity was maintained during transfer.

## 10\. Discussion

The practical results demonstrate that confidential information can be hidden inside JPEG images using Steghide.

Stegseek successfully identified possible Steghide-embedded data and recovered the password using a sample password list. Steghide was then used to extract the concealed file successfully.

The hash comparisons also demonstrated the importance of SHA-256 in digital forensic investigations. Matching hash values provided evidence that the working copy matched the suspicious image and that the extracted text file matched the original text file.

However, detecting and extracting hidden data does not independently identify the person who created or transmitted it. Additional evidence, such as verified device records, account activity, and communication records, would be necessary to establish responsibility and connect the technical findings to the case scenario.

## 11\. Limitations

The project has several limitations:

- The practical investigation used fictional data and a controlled simulation rather than evidence collected from a real suspect's device.
- The password recovery demonstration depended on a sample password list. It does not guarantee that every password can be recovered.
- The `--seed` examination provides an indication of possible Steghide-embedded data, but it does not independently establish the identity of the person who embedded it.
- The practical work focused on image steganography and file integrity verification. It did not include a complete examination of email systems, network traffic, or employee devices.
- The simulated findings cannot independently prove that Sherif leaked the company's information.

## 12\. Conclusion

The project successfully demonstrated a practical digital forensic investigation involving hidden data inside JPEG images.

Steghide was used to embed and extract a fictional confidential text file, while Stegseek was used to detect possible hidden data and recover the password from a sample password list.

The extracted file was successfully recovered and examined. SHA-256 comparisons confirmed that the working copy matched the suspicious evidence image and that the extracted text file was identical to the original confidential text file.

The investigation demonstrates how steganography tools and cryptographic hashing can support the examination and verification of digital evidence.

Although the practical results confirm the presence and successful recovery of hidden data in the simulated image, further investigation would be required to establish the identity of the person responsible for any real-world data leak.

## 13\. References

1. Steghide. (n.d.). *Steghide: A steganography program*. https://steghide.sourceforge.net/

2. Rick de Jager. (n.d.). *Stegseek: Fast steghide cracker* [GitHub repository]. GitHub. https://github.com/RickdeJager/StegSeek

3. Kali Linux. (n.d.). *Kali Linux documentation*. https://www.kali.org/docs/

4. National Institute of Standards and Technology. (2015). *Secure Hash Standard (SHS)* (FIPS PUB 180-4). https://csrc.nist.gov/pubs/fips/180-4/upd1/final
---

**End of Report**
