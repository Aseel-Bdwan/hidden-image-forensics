# Investigation Steps
This folder contains the practical investigation steps, screenshots, and results.

## Investigation Settings

| Setting | Value |
|---|---|
| Environment | Kali Linux virtual machine |
| VM time zone | America/New_York (UTC-5) |
| Tools | Steghide 0.6.0, Stegseek 0.6 |
| Embedding protection | Passphrase, Rijndael-128 (CBC), compression |
| Detection option | `stegseek --seed` |
| Password list | Sample list (`passwords.txt`) |
| Integrity algorithm | SHA-256 |

## Phase 1: Simulation Setup

### Step 1: Tool Versions
Checking the installed versions of Steghide and Stegseek.

![Tool Versions](01_Tool_Versions.png)

### Step 2: Project Folders
The folders used to organize the investigation files.

![Project Folders](02_Project_Folders.png)

### Step 3: Original Files
The original image and the fictional confidential text file.

![Original Files](03_Original_Files.png)

### Step 4: Original Text Hash
SHA-256 of the original text file (`original/confidential.txt`).

![Original Text Hash](04_Original_Text_Hash.png)

### Step 5: Embedding the File
The text file was hidden inside `suspicious.jpg`, a copy of the original JPEG image.

![Steghide Embed](05_Steghide_Embed.png)

## Phase 2: Forensic Examination

### Step 6: Evidence Hash
SHA-256 of the suspicious evidence image.

![Evidence Hash](06_Evidence_Hash.png)

### Step 7: Working Copy
The working copy hash matches the evidence hash.

![Working Copy Hash](07_Working_Copy_Hash.png)

### Step 8: Detecting Hidden Data
Stegseek found possible Steghide-embedded data.

![Stegseek Seed](08_Stegseek_Seed.png)

### Step 9: Incorrect Password
Extraction failed with a wrong password.

![Wrong Password](09_Wrong_Password.png)

### Step 10: Password Recovery
Stegseek recovered the password using a sample list. The password is hidden in the screenshot.

![Password Recovery](10_Password_Recovery.png)

### Step 11: Extracting the File
Steghide extracted the hidden file using the recovered password.

![Steghide Extract](11_Steghide_Extract.png)

### Step 12: Extracted Content
The content of the extracted file (`extracted/steghide_extracted.txt`).

![Extracted Content](12_Extract_Content.png)

### Step 13: Hash Comparison
Identical SHA-256 values confirm that the extracted file matches the original.

![Hash Comparison](13_Hash_Comparison.png)
