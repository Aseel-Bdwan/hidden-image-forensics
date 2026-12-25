# Digital Forensic Investigation of Hidden Data in Images

### Using Steghide and Stegseek

![Digital Forensics Banner](00_Project_Overview/steganography-banner.jpeg)

**Digital Forensics | Cybersecurity Project**

---

## 📌 Project Overview

This project explores how confidential data can be hidden inside JPEG images using Steganography, and how digital forensic tools can detect, extract, and verify it. The practical work uses Kali Linux, Steghide, Stegseek, and SHA-256 hashing.

## 📖 Case Scenario

A technology company discovers that its competitor has obtained confidential information about its upcoming deals. An internal investigation identifies suspicious JPEG images associated with an employee, which are transferred to the Digital Forensics Team for examination.

[Read the Full Case Scenario](00_Project_Overview/Case_Scenario.md)

## 🔍 Investigation Question

Does the suspicious image contain a hidden file, and can the concealed data be extracted and examined while maintaining evidence integrity?

[View Practical Investigation Steps](02_Investigation_Steps/README.md)

## 🎯 Project Objectives

- Understand image steganography and its role in digital forensics.
- Use Steghide to examine images and extract hidden data.
- Use Stegseek to detect Steghide-embedded data and attempt password recovery.
- Use SHA-256 hashes to verify file integrity.
- Document evidence handling using a Chain of Custody record.
- Analyze the extracted file and document the investigation findings.

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Steghide | Hiding and extracting files from supported image formats |
| Stegseek | Detecting Steghide data and attempting password recovery |
| SHA-256 | Verifying evidence integrity |
| Kali Linux | Investigation environment |

## 🧰 Tools & Downloads

The following tools are provided to help students complete the Student Challenge.

| Tool | Purpose | Download |
|---|---|---|
| Steghide | Extracting hidden data from JPEG images | [Download Steghide](https://steghide.sourceforge.net/) |
| Stegseek | Detecting hidden data and attempting password recovery | [Download Stegseek](https://github.com/RickdeJager/stegseek) |
  
## ⚙️ Investigation Methodology

### Phase 1: Simulation Setup

1. Prepare the Kali Linux environment and install the required tools.
2. Prepare an original JPEG image and a sample TXT file containing fictional confidential information.
3. Calculate the SHA-256 hash of the original text file before hiding it.
4. Use Steghide to embed the text file inside the JPEG image.
5. Prepare the resulting image as a simulated suspicious digital evidence file.

### Phase 2: Forensic Examination

6. Document the suspicious image as received evidence and start the Chain of Custody record.
7. Calculate the SHA-256 hash of the evidence image.
8. Create a working copy and verify that its hash matches that of the evidence image.
9. Use Stegseek with the `--seed` option to examine the image for hidden data.
10. Attempt extraction with Steghide using an incorrect password, then use Stegseek with a sample password list to recover the password.
11. Use Steghide to extract the hidden file with the recovered password, then calculate its SHA-256 hash and compare it with the original text file's hash.

### Investigation Results

Analyze the extracted file and document the investigation findings and conclusions.

## 📁 Project Structure

| Folder | Description |
|---|---|
| [00 - Project Overview](00_Project_Overview/) | General project information and case details |
| [01 - Presentation](01_Presentation/) | Project presentation |
| [02 - Investigation Steps](02_Investigation_Steps/) | Practical investigation procedures |
| [03 - Evidence Log](03_Evidence_Log/) | Evidence identification & documentation |
| [04 - Chain of Custody](04_Chain_of_Custody/) | Evidence handling & transfer records |
| [05 - Hash Records](05_Hash_Records/) | SHA-256 hash values & verification record |
| [06 - Evidence Files](06_Evidence_Files/) | Original, working, & extracted evidence files |
| [07 - Student Challenge](07_Student_Challenge/) | Practical challenge for students |
| [08 - Final Report](08_Final_Report/) | Final forensic investigation report, including findings & conclusions |

## 📊 Investigation Results

The investigation findings, extracted data, hash verification results, and final conclusions will be documented here after completing the practical investigation.

## 👥 Project Team
- Aseel Bdwan
- Besan Bader

## 📚 References

1. Steghide. (n.d.). *Steghide: A steganography program*. https://steghide.sourceforge.net/

2. Rick de Jager. (n.d.). *Stegseek: Fast steghide cracker* [GitHub repository]. GitHub. https://github.com/RickdeJager/StegSeek

3. Kali Linux. (n.d.). *Kali Linux documentation*. https://www.kali.org/docs/

4. National Institute of Standards and Technology. (2015). *Secure Hash Standard (SHS)* (FIPS PUB 180-4). https://csrc.nist.gov/pubs/fips/180-4/upd1/final

---

**Academic Digital Forensics Project**
