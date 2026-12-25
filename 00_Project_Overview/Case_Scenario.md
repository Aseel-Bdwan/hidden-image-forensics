# THE BETRAYAL BEHIND THE IMAGE
## Digital Forensic Investigation of Hidden Data in Images

### 1. Case Background

A technology company handling sensitive business deals began noticing something unusual. Its main competitor repeatedly obtained confidential information about upcoming deals before they were officially announced.

The company suspected that someone inside the organization was leaking information to an external party. However, there was no clear evidence identifying the source of the leaks.

To investigate the situation, the company's internal investigation department developed a strategy to identify the source of the information leaks.

### 2. The Investigation Strategy

The investigation team secretly distributed different and unique deal information to several departments, including Sales, Human Resources, Finance, and IT.

Each department received different confidential information without being aware of the information given to the other departments.

After some time, the company discovered that information specifically assigned to the IT department had appeared in the hands of its competitor.

This discovery narrowed the investigation to the IT department, suggesting that someone with access to its confidential information might be involved.

### 3. The Main Suspect

One employee attracted the investigators' attention: **Sherif**, an IT department employee who had worked for the company for ten years.

Sherif had always been considered a skilled and loyal employee. However, his behavior had recently changed. Investigators noticed that he was repeatedly sending JPEG images to an external email address.

At first, these activities did not appear particularly suspicious. However, the increasing frequency of these messages raised concerns about their purpose.

### 4. Initial Internal Investigation

The company's internal investigation team began reviewing email records and access logs related to confidential company files.

The investigation revealed that:

- Sherif's company email account had repeatedly sent JPEG images to an external email address.
- His account had access to confidential IT department files.
- The repeated transmission of images raised the possibility that they might contain hidden information.

Based on these findings, the internal investigation team prepared a summary of the initial results and transferred the suspicious JPEG images sent from Sherif's company account to the Digital Forensics Team for further examination.

### 5. Sherif's Personal Circumstances

During the investigation, the team discovered important details about Sherif's personal life.

His son had been diagnosed with a serious illness that required expensive medical treatment. At the same time, Sherif had been expecting a promotion to the position of IT Team Leader.

However, the promotion was given to another employee who had worked at the company for only two years.

Later, indications emerged that the manager might have received a bribe from the selected employee in exchange for favoring him in the promotion decision.

Sherif felt betrayed, frustrated, and deeply disappointed by what had happened.

### 6. The Beginning of the Data Leak

The overall findings of the initial investigation suggested that Sherif might have been involved in leaking confidential company information to an external party in exchange for money.

According to the investigation's hypothesis, he was extracting files containing internal company information and confidential deals, then hiding their contents inside JPEG images using **Steganography**.

He allegedly sent these images to an external email address, claiming that they were personal pictures related to following up on his son's medical condition.

Initially, the messages were sent approximately once every two weeks or once a month. Over time, however, the frequency increased significantly, reaching two or three images per day.

This unusual pattern strengthened the investigators' suspicions that the images might be used to transfer confidential information without attracting attention.

### 7. The Turning Point

As the investigation progressed, the team uncovered another disturbing detail: Sherif's son had died approximately two months before the data leak was discovered.

This discovery changed the direction of the investigation.

Sherif had previously justified sending the images as part of following up on his son's medical condition. However, the discovery that his son had passed away before the leak was uncovered raised additional questions about the real purpose of the images.

After his son's death, Sherif's frustration and anger appeared to turn into a desire for revenge against the company. The frequency of the suspicious image transmissions also increased.

Investigators began to consider whether his personal circumstances, combined with his dissatisfaction toward the company, might have motivated him to participate in the information leak.

### 8. Digital Forensic Investigation

#### Digital Forensics Team Assignment

The Digital Forensics Team received the case summary, the results of the initial internal investigation, and the suspicious JPEG images associated with Sherif's company email account.

Their assignment was to examine the suspicious images to determine whether they contained hidden data, extract any concealed files, and verify the integrity of the extracted evidence.

The team worked on forensic copies of the suspicious images while preserving the original files.

#### Practical Investigation Steps

For the practical demonstration, the team used Kali Linux and the tools **Steghide** and **Stegseek**.

To simulate the suspected incident, the team prepared a JPEG image and a text file containing fictional confidential company information.

The following steps were performed:

1. Prepare the Kali Linux environment and install the required tools.
2. Prepare an original JPEG image and a sample TXT file containing fictional confidential information.
3. Calculate the SHA-256 hash value of the original text file before hiding it.
4. Use Steghide to hide the text file inside the JPEG image.
5. Prepare the resulting image as a simulated suspicious digital evidence file.
6. Document the evidence and calculate its SHA-256 hash value.
7. Create a working copy and verify that its hash value matches the suspicious evidence image.
8. Use Stegseek with the `--seed` option to examine the image and detect whether it contains hidden data created using Steghide.
9. Attempt to extract the hidden file using an incorrect password, then use Stegseek with a sample password list to recover the password and extract the hidden data.
10. Use Steghide to verify the extraction using the recovered password.
11. Examine the extracted text file, calculate its SHA-256 hash value, and compare it with the original text file's hash value.

#### Investigation Results

The extracted text file contained information about the confidential deal assigned specifically to the IT department.

This information matched the details that had previously appeared in the hands of the company's competitor.

The SHA-256 hash comparison between the original text file and the extracted file showed identical values, confirming that the extracted file matched the original file.

These findings demonstrated that confidential information could be concealed inside an ordinary-looking JPEG image and recovered through digital forensic examination.

However, the technical examination alone could not establish who created or transmitted the hidden data. The findings had to be considered alongside the internal investigation results, including the email records and file access logs, to evaluate Sherif's suspected involvement.

### 9. Student Challenge

At the end of the project, students will receive a separate JPEG image containing a hidden text message.

Their task is to examine the image, identify the presence of hidden data, recover the concealed message using the appropriate tools, and verify the integrity of the extracted file.

Students will also be given a password list and the SHA-256 hash of the original message.

This challenge will allow students to apply the techniques demonstrated in the investigation and test their understanding of image steganography and digital forensic examination.
