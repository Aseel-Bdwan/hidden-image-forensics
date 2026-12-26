# 🕵🏻‍♀️ Student Challenge: The Hidden Message

## 📖 1. Challenge Scenario

During the investigation of the case *The Betrayal Behind the Image*, the Digital Forensics Team received several suspicious JPEG images from the Internal Investigation Team for forensic examination.

The team has already examined one of these images as part of the main investigation and successfully discovered hidden data inside it.

However, another suspicious image remains to be examined.

**Now, it is your turn, Investigator!**

You are assigned to examine the second image and determine whether it contains hidden information. Your task is to detect the hidden data, recover the password, extract the concealed message, and verify its integrity using SHA-256.

Can you uncover what is hidden in the second image?

## 🎯 2. Challenge Objectives

- Examine the provided JPEG image for hidden data.
- Detect Steghide-embedded information using Stegseek.
- Recover the password using the provided wordlist.
- Extract the hidden text file using Steghide.
- Read and examine the extracted message.
- Verify the integrity of the extracted message using SHA-256.

## 📁 3. Provided Files

The following files are required to complete the challenge:

| File | Description |
|---|---|
| `Challenge.jpeg` | JPEG image containing hidden data. |
| `wordlist.txt` | List of possible passwords to use with Stegseek. |

### ⬇️ Download Challenge Files

- [⬇️ Download Challenge Image](./Challenge.jpeg)
- [⬇️ Download Wordlist](./wordlist.txt)

### 📂 Prepare the Challenge Folder

1. Create a folder named `challenge-folder` on your Windows Desktop.
2. Place the downloaded `Challenge.jpeg` and `wordlist.txt` files inside it.

### Transfer the Folder to Kali Linux

You can use either of the following methods:

**Option 1: Direct File Transfer**

If direct file transfer to Kali Linux works, transfer the `challenge-folder` directory to the Kali Linux Desktop.

**Option 2: Using VirtualBox Shared Folders**

If direct file transfer does not work, follow these steps:

1. From the VirtualBox menu, select **Devices**.
2. Select **Shared Folders**.
3. Select **Shared Folder Settings**.
4. Click the **📁➕ Add New Shared Folder** icon.
5. Under **Folder Path**, click the dropdown arrow, select **Other**, and choose the `challenge-folder` directory from your Windows Desktop.
6. Enable both options:
   - **Auto-mount**
   - **Make Permanent**
7. Click **OK**, then click **OK** again.

After completing these steps, the shared folder should be accessible inside Kali Linux.

**Access the Shared Folder**

Open the Kali Linux terminal and enter:

```bash
cd /media/sf_challenge-folder
```

Verify that the two challenge files are available:

```bash
ls
```

You should see:

```text
Challenge.jpeg
wordlist.txt
```

**Note:** The shared folder method requires VirtualBox Guest Additions and appropriate shared-folder permissions. If the folder does not appear, check that these requirements are met.

  

## 🛠️ 4. Required Tools and Installation

Before installing the tools, update the Kali Linux package lists:

```bash
sudo apt update
```

| Tool | Purpose | Installation Command |
|---|---|---|
| Steghide | Embeds and extracts hidden files from supported image and audio formats. | `sudo apt install steghide` |
| Stegseek | Detects Steghide data and attempts password recovery using a wordlist. | `sudo apt install stegseek` |

### ✅ Verify Installation

After installation, check that both tools are available:

```bash
steghide --version
```

```bash
stegseek --version
```

**Note:** Kali Linux may already include these tools. If a tool is already installed, there is no need to reinstall it.

## 🔍 5. Investigation Instructions

Follow these steps to complete the challenge.

### Step 1: Calculate the Image Hash 🔐

Calculate the SHA-256 hash of the provided challenge image to document its initial integrity.

```bash
sha256sum Challenge.jpeg
```

### Step 2: Create a Working Copy 📋

Create a separate working copy to preserve the original challenge image.

```bash
cp Challenge.jpeg challenge_working.jpg
```

Use the working copy for the remaining examination steps.

### Step 3: Detect Hidden Data 🧪

Use Stegseek to examine the working copy for possible hidden Steghide data.

```bash
stegseek --seed challenge_working.jpg
```

Record the information displayed by the tool.

### Step 4: Recover the Password 🔑

Use the provided wordlist to attempt password recovery.

```bash
stegseek challenge_working.jpg wordlist.txt
```

If successful, Stegseek will display the recovered password and automatically extract the hidden file to an output file named:

`challenge_working.jpg.out`

### Step 5: Extract the Hidden Message 📤

Use Steghide to independently extract the hidden file from the working copy.

```bash
steghide extract -sf challenge_working.jpg
```

Enter the recovered password when prompted.

The extracted file will be saved using its original filename:

`secret.txt`

### Step 6: Read the Extracted Message 📩

Display the contents of the extracted text file.

```bash
cat secret.txt
```

If the extracted file has a different name or location, use its actual filename and path.

### Step 7: Verify the Message Integrity #️⃣

Calculate the SHA-256 hash of the extracted message.

```bash
sha256sum secret.txt
```

Compare the calculated hash with the reference value below.

**Reference SHA-256:**

```text
ce52bfcd485f75412bce327e98cc3530181530dd1d6683c0b56bbab60b43214c
```

**Expected Result:** The calculated hash should match the reference hash, confirming that the extracted message is identical to the original message.

## 💻 6. Useful Commands

| Command | Purpose |
|---|---|
| `ls` | Lists files in the current directory. |
| `cd` | Changes the current directory. |
| `pwd` | Displays the current directory path. |
| `cp` | Creates a copy of a file. |
| `sha256sum filename` | Calculates a file's SHA-256 hash. |
| `stegseek --seed image.jpg` | Checks for possible hidden Steghide data. |
| `stegseek image.jpg wordlist.txt` | Attempts password recovery using a wordlist. |
| `steghide info image.jpg` | Displays information about hidden data. |
| `steghide extract -sf image.jpg` | Extracts hidden data using the correct password. |
| `cat filename` | Displays the contents of a text file. |

## 🏆 7. Challenge Completion

To successfully complete the challenge, you must:

1. Identify possible hidden data in the JPEG image.
2. Recover the correct password using the provided wordlist.
3. Extract the hidden text file using Steghide.
4. Display the concealed message.
5. Verify that the extracted message matches the reference SHA-256 hash.

**Good luck, Investigator!** 🕵🏻‍♀️


