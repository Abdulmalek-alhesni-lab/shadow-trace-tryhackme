# TryHackMe — Shadow Trace

<img width="1100" height="238" alt="image" src="https://github.com/user-attachments/assets/088c6a18-c6e5-42b2-95f4-db2188985144" />

> Analyse the binary located `C:\Users\DFIRUser\Desktop\windows-update.exe` in the attached machine, answer the questions below.
>
> Start the lab by clicking the Start Machine button. It will take around 2 minutes to load properly. The VM will be accessible on the right side of the split screen.
>
> You can find several tools installed in the machine that can help you with any kind of analysis under `C:\Users\DFIRUser\DFIR Tools`

## Task 2: File analysis

There are the tools we are given to check the malware.

<img width="1100" height="542" alt="image" src="https://github.com/user-attachments/assets/c396d012-76ae-43ac-9e59-a9bfb8cf7e4a" />

> *What is the architecture of the binary file windows-update.exe?*

On the File Header in PE-Bear we can see that it is AMD64, it is 64-bit.

<img width="1100" height="464" alt="image" src="https://github.com/user-attachments/assets/f2a60b5b-566b-4de0-8c3c-2785273eadc6" />

**Answer:** 64-bit

> *What is the hash (sha-256) of the file windows-update.exe?*

For this we can make use of powershell to get the sha256 hash.

<img width="1472" height="177" alt="image" src="https://github.com/user-attachments/assets/45c8233e-7e77-465e-a5ca-bcd82930f69b" />

**Answer:** `B2A88DE3E3BCFAE4A4B38FA36E884C586B5CB2C2C283E71FBA59EFDB9EA64BFC`

> *Identify the URL within the file to use it as an IOC*

On PE-bear we can check the strings of the file. We can filter it out with http (or any common indicators for URLs).

<img width="1581" height="333" alt="image" src="https://github.com/user-attachments/assets/da6de85e-d150-4fd0-a2e0-45ec974ccabd" />

**Answer:** [http://tryhatme.com/update/security-update.exe](http://tryhatme.com/update/security-update.exe)

> *With the URL identified, can you spot a domain that can be used as an IOC?*

Since we found out the URL the malware contains, let’s filter for the domain.

<img width="2000" height="847" alt="image" src="https://github.com/user-attachments/assets/26bb1aee-78a0-46df-a19d-d8b2b3a4ea37" />


We can see that there is 2 more results, one with a base64 encoded string and the other one with a subdomain.

**Answer:** `responses.tryhatme.com`

> *Input the decoded flag from the suspicious domain*

Now for the base64, we can make use of cyberchef to decode it.

<img width="1648" height="885" alt="image" src="https://github.com/user-attachments/assets/84fcc394-295c-43ee-b560-1120be337250" />


**Answer:** `THM{you_g0t_some_IOCs_friend}`

> *What library related to socket communication is loaded by the binary?*

Checking the imports we can see WS2_32.dll which maps out the clue on the correct answer. But without knowing the actual length and indicator of the answer I wouldn't have got that. So let’s use another tool.

<img width="1100" height="305" alt="image" src="https://github.com/user-attachments/assets/96505bdf-616d-4b0f-8462-1bed98613894" />


Let’s go back to the tools and open pestudio

<img width="223" height="74" alt="image" src="https://github.com/user-attachments/assets/7cdff9a8-2670-4f21-a355-d753398faa4a" />


On pestudio at least it tells us that it is a Windows Socket Library.

<img width="1266" height="72" alt="image" src="https://github.com/user-attachments/assets/42bc8f70-38ae-40a8-8f71-d4e1ad01a5a2" />


**Answer:&#x20;**&#x57;S2_32.dll

## Task 3: Alerts Analysis

Now time for analyzing some alerts. We are given two alerts only.

<img width="2000" height="314" alt="image" src="https://github.com/user-attachments/assets/fcd15d7e-b59d-48e6-8fd1-e9feb2b3dd14" />


> *Can you identify the malicious URL from the trigger by the process powershell.exe?*

From the alerts we can see an execution from powershell, again in base64. Let’s decode it in cyberchef.

<img width="1100" height="532" alt="image" src="https://github.com/user-attachments/assets/840d1cf0-dc31-4b62-a430-b2b4905fd0e1" />

<img width="637" height="863" alt="image" src="https://github.com/user-attachments/assets/24a3cedb-de5e-4c83-83f0-81cb00d605c4" />


**Answer:** [https://tryhatme.com/dev/main.exe](https://tryhatme.com/dev/main.exe)

> *Can you identify the malicious URL from the alert triggered by chrome.exe?*

<img width="1534" height="86" alt="image" src="https://github.com/user-attachments/assets/48fb20b1-765e-41c4-ae38-85ad89c02831" />


Now for this we can use ‘From Decimal’ and set the delimiter to commas.

<img width="1100" height="438" alt="image" src="https://github.com/user-attachments/assets/9f99c359-eb1f-4df2-a65e-1b382240ef00" />


**Answer:** [https://reallysecureupdate.tryhatme.com/update.exe](https://reallysecureupdate.tryhatme.com/update.exe)

> *What’s the name of the file saved in the alert triggered by chrome.exe?*

From the same alert we can see that it is saved to test.txt

<img width="330" height="78" alt="image" src="https://github.com/user-attachments/assets/260fcb18-adc6-4d16-9650-1434f9410915" />


**Answer:&#x20;**&#x74;est.txt

<img width="1100" height="410" alt="image" src="https://github.com/user-attachments/assets/f990c147-e467-4598-93d2-7a2f935dd990" />

## Original Source and Attribution

Original Author: Corlis

Original Documentation: https://medium.com/@corlissS/tryhackme-shadow-trace-thm-ede32f73fb76

## Attribution

A huge credit to Corlis for creating the original documentation featured in this repository!

I have completed this learning path myself and am sharing these materials here as evidence of my course completion and to track my personal learning journey.

Thanks for reading.
