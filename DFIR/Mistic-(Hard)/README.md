# Mistic (Hard)

## Sherlock Scenario

Threat actors are actively abusing client management tools in the wild to conduct social engineering attacks against users seeking technical assistance online. After experiencing an issue with their workstation, a game streamer searched for help to resolve the problem. Instead of finding legitimate support, they became the victim of one of these campaigns, resulting in the compromise of their system and the theft of sensitive data.

## 1. Which game was the streamer experiencing issues with when they sought technical assistance?

After unzipping I was provided with forensic acquisition artefacts. In 'gkape.exe' I created CSV files for examining in Timeline Explorer with the '!EZParser' tool. It didn't help because events are deleted around when this incident happened (which I realized later), so I imported artefacts into Autopsy. In Autopsy I simply searched for the keyword 'game' and found something interesting.

![Evidence](images/Pasted%20image%2020261207201950.png)

This is exported from 'Windows Gather Database' and implicates that the user searched for help because they were experiencing issues with the 'Domino Cafe' game. After that I searched for the keyword 'Domino Cafe' and confirmed my assumption.

![Evidence](images/Pasted%20image%2020261207202956.png)

This confirms that the user was searching for help through the 'Bing' search engine because they couldn't open 'Domino Cafe'.

**Answer:** 'Domino Cafe'

## 2. While seeking help for issues with the game, the streamer interacted with someone on an online forum shortly before their system was compromised. What is the username of the attacker on that platform?

For this one I wanted to import the 'HISTORY' file into 'DB Browser for SQLite', but it didn't work. So I was examining other browser artefacts. I imported the 'Network Action Predictor' artefact in 'DB Browser for SQLite'.

![Evidence](images/Pasted%20image%2020261207203723.png)

It can be seen that the user was using Reddit, which is probably the forum that the question is asking about. So I searched for the keyword 'reddit' in Autopsy.

![Evidence](images/Pasted%20image%2020261207203935.png)

There we can see contents from the 'HISTORY' artefact (which couldn't be imported in DB Browser for some reason), and it says that our user was talking to 'Unknown Guardian'. I copied the URL and searched for it in a browser to confirm my assumption.

![Evidence](images/Pasted%20image%2020261207204243.png)

**Answer:** 'Unknown Guardian'

## 3. The attacker instructed the victim to use a remote management tool to troubleshoot the game issue. Which remote management tool did the victim open and what is the version of the tool?

From the question it can clearly be seen that the user opened the remote management tool, so I focused on execution. By examining CSV files in the 'Program Execution' folder made by my '!EZParser' tool ('gkape.exe'), I found a useful trace in 'Windows10Creators_SYSTEMApp_CompatCache.csv'. This file contains data about programs that were present (active) or potentially executed on the victim's system.

![Evidence](images/Pasted%20image%2020261208203836.png)

I found the interesting tool 'Quick Assist 2.0.35.0', but the Shimcache entry itself is not reliable evidence that the program was actually executed. So I decided to check 'BAM/DAM (Background Activity Moderator)'. I imported the clean 'SYSTEM' hive into 'Registry Explorer' and navigated to 'ROOT\\ControlSet001\\Services\\bam\\State\\UserSettings'.

![Evidence](images/Pasted%20image%2020261208210329.png)

Since I didn't know which SID belonged to our user ('J0hnS'), I decided to check it in the 'SOFTWARE' hive in 'Registry Explorer'. I imported the clean 'SOFTWARE' hive and navigated to 'Microsoft\\Windows NT\\CurrentVersion\\ProfileList'.

![Evidence](images/Pasted%20image%2020261208210939.png)

We can see on the right side that the SID for 'J0hnS' ends with '1001'. Knowing this, we need to navigate back to the 'SYSTEM' hive, to 'ROOT\\ControlSet001\\Services\\bam\\State\\UserSettings', to examine whether the 'QuickAssist' program was executed by the user whose SID ends with '1001'.

![Evidence](images/Pasted%20image%2020261208211551.png)

This confirms that user 'J0hnS' executed the 'QuickAssist' program on his system. So the first assumption from Shimcache was confirmed as correct.

**Answer:** 'Quick Assist 2.0.35.0'

## 4. When did the victim run the remote management tool? (UTC)

For this question I decided to examine prefetch files. First of all I ran 'PECmd.exe' to create a CSV file like this.

![Evidence](images/Pasted%20image%2020261208213210.png)

I created two CSV files:

![Evidence](images/Pasted%20image%2020261208213547.png)

By searching for the keyword 'quick' in 'PECmd_Output_Timeline.csv', I got these results.

![Evidence](images/Pasted%20image%2020261208213925.png)

Since I got only one event in 'PECmd_Output_Timeline.csv', it means that the program was executed only once. So this is the correct timestamp.

**Answer:** '2026-07-07 09:44:04'

## 5. After the victim ran the tool, the attacker instructed them to enter a session code to initiate the screen-sharing session. When did the victim first enter the session code? (UTC)

For this question I tried examining event logs and running 'hayabusa' tool rules, but nothing helped. In Autopsy I searched for screen sharing and found a useful trace.

![Evidence](images/Pasted%20image%2020261209133213.png)

This text is extracted from a file that contains data about screen sharing via the 'Quick Assist' remote-management tool. The next step was to figure out the path of this file, so I opened its properties.

![Evidence](images/Pasted%20image%2020261209133639.png)

I was examining this and other files in the same folder, but with no success. So I went back to 'C:\Users\Marin\Desktop\Mistic\Mistic\C\Users\J0hnS\AppData\Local\Temp\RemoteHelp\EBWebView\Default'. Finally, in 'C:\Users\Marin\Desktop\Mistic\Mistic\C\Users\J0hnS\AppData\Local\Temp\RemoteHelp\EBWebView\Default\Local Storage\leveldb' I found the '000003.log' file that gave me an answer.

![Evidence](images/Pasted%20image%2020261209134103.png)

There we can see:

- 'https://remoteassistance.support.services.microsoft.com': In the Sherlock scenario it says that the user became the victim of a campaign, which means that user 'J0hnS' was looking for legitimate support. This domain confirms that.
- 'QA_SESSIONIDS ["af5ebcae-b172-4a1e-d48d-738ac8558d9a"]': 'QA' stands for 'Quick Assist'; this value shows that the application recorded an active session with the corresponding ID.
- 'QA_SESSIONDATA': This field contains data in JSON format, with fields such as 'joinUri', which is an address in Microsoft's communication infrastructure and shows that the session was ready for connecting; 'token', an authentication token that authorizes the application or client to access the session; and 'date', the timeline correlated to the session data.

The most important part is the tokens. There are two similar tokens in 'JWT' format. I imported one of them into 'CyberChef'.

![Evidence](images/Pasted%20image%2020261209140604.png)

The value 'iat' stands for 'issued at', which is probably exactly the time when the session was created. So I converted it to UTC like this:

![Evidence](images/Pasted%20image%2020261209140442.png)

**Answer:** '2026-07-07 09:45:07'

## 6. What session code did the victim enter to initiate the remote support session?

In '/Mistic/C/Users/J0hnS/AppData/Local/Temp/RemoteHelp/EBWebView/Default/Local Storage/leveldb/000003.log', the answer is hidden under the 'sk' value field.

![Evidence](images/Pasted%20image%2020261210204635.png)

The field 'sk' stands for session key. The answer is an alphanumeric string, not a numeric ID. The 'sk' field doesn't need to automatically be the answer in similar cases, but the context is undeniable. The creator of this Sherlock, 'M4shl3', purposefully includes questions involving uncommon artefacts and logs where you wouldn't normally look.

**Answer:** 'l9lk8r'

## 7. Which Resource Instance Identity (RID) hosted the remote support session?

This answer can be observed in the same evidence from Question 5.

![Evidence](images/Pasted%20image%2020261209141314.png)

**Answer:** 'c4c6bd61-da99-49e8-b3fa-0fe92ea65ac5'

## 8. After gaining remote interactive access to the system using the remote session, the attacker installed a tool for persistent access that requires no end-user involvement, enabling unattended access. What is the name and version of the tool?

Since the question says that the attacker installed a tool for persistence that requires no end-user involvement, we can assume that the attacker installed the tool for persistence and closed the session because it requires no end-user involvement. Because of that assumption I skipped this question and did Question 9 first.

Now, I know that the session ended on '2026-07-07 09:56:56' (from Question 9). In the 'Event Logs' folder created by 'gkape.exe', I opened the event-log CSV file in Timeline Explorer. I sorted by time ascending and searched for the keyword 'installed'. I looked just before '2026-07-07 09:56:56'.

![Evidence](images/Pasted%20image%2020261210212606.png)

This event caught my eye because of the SID ('J0hnS'), the channel field value ('Application'), the provider ('MsiInstaller'), and the timestamp, which correlated with my assumption.

![Evidence](images/Pasted%20image%2020261210213054.png)

Column 'Payload Data1' gave us the answer by combining the name and version (the first two values). So yes, the attacker installed a tool for persistent access and closed the session after 1 minute and 15 seconds.

**Answer:** 'Remote Utilities 7.8.4.0'

## 9. The attacker ended the remote support session without resolving the victim's issue, instead setting up remote access persistence. When did the support session end? (UTC)

In the CSV file created by 'gkape.exe' with the '!EZParser' tool, I searched for the keyword 'quick assist end'.

![Evidence](images/Pasted%20image%2020261210203917.png)

The last three events are session-ending events and all of them have the same timestamp.

![Evidence](images/Pasted%20image%2020261210204150.png)

**Answer:** '2026-07-07 09:56:56'

## 10. The attacker configured the installed tool to require a password for remote access. What password did the attacker configure?

I imported the clean 'SOFTWARE' hive into 'Registry Explorer' and found a password hash inside 'HKEY_LOCAL_MACHINE\\SOFTWARE\\Usoris\\Remote Utilities Host\\Host\\Parameters', under the 'security' value.

![Evidence](images/Pasted%20image%2020261211162403.png)

Then I found the original installer for 'Remote Utilities 7.8.4.0' inside 'C:\Users\Marin\Desktop\Mistic\Mistic\C\ProgramData\Remote Utilities\msi\70840_{7909B304-45ED-452D-A7A6-3C67869864A1}'.

![Evidence](images/Pasted%20image%2020261211161900.png)

I decided to install 'Remote Utilities 7.8.4.0', set my password, ascertain the algorithm, and crack the hash found inside 'HKEY_LOCAL_MACHINE\\SOFTWARE\\Usoris\\Remote Utilities Host\\Host\\Parameters', under the 'security' value.

I set the password 'admin3' inside 'Remote Utilities 7.8.4.0'. Then I calculated the SHA-512 hash of that password.

![Evidence](images/Pasted%20image%2020261211162907.png)

The important part is '[System.Text.Encoding]::Unicode.GetBytes("admin3")', which in .NET means that 'Encoding.Unicode' represents UTF-16 Little Endian (UTF-16LE). This converts the password into UTF-16LE bytes before SHA-512 is calculated. The resulting hash exactly matched the test hash stored in the Windows Registry. This confirmed that SHA-512 with UTF-16LE encoding reproduces the hash generated for our test password.

Knowing this, I created a small script ('crack_utf16le.py') with AI that read candidates from a wordlist, encoded each candidate as UTF-16LE, calculated its SHA-512 digest, and compared it with the target hash.

![Evidence](images/Pasted%20image%2020261211164205.png)

Then I executed it like this.

![Evidence](images/Pasted%20image%2020261211164451.png)

**Answer:** 'blazikenmaster'

## 11. The attacker later returned by connecting through the persistent remote access tool that had been configured. What was the attacker's IP address?

I opened 'C:\Users\Marin\Desktop\Mistic\Mistic\C\ProgramData\Remote Utilities\Logs\rut_log_2026-07.html' and saw the IP address immediately.

![Evidence](images/Pasted%20image%2020261212120749.png)

**Answer:** '198.13.169.44'

## 12. What is the full path and name of the file dropped by the attacker during their unauthorized remote access?

In the same log file:

![Evidence](images/Pasted%20image%2020261212121040.png)

It can be seen that user 'J0hnS' received one file.

**Answer:** 'C:\Users\J0hnS\Downloads\Ubisoft.7z'

## 13. Which legitimate binary did the attacker abuse to further enhance their capabilities and deploy backdoors on the system?

I decided to run the 'hayabusa' tool for this question.

![Evidence](images/Pasted%20image%2020261212131709.png)

Seven high detections were recognized.

![Evidence](images/Pasted%20image%2020261212131858.png)

I opened the created 'hayabusa.csv' file in Timeline Explorer and showed events by severity level. I examined the first seven high detections, but this one was the most suspicious.

![Evidence](images/Pasted%20image%2020261212132534.png)

'MpExtMs.exe' is tied to Microsoft Defender.

![Evidence](images/Pasted%20image%2020261212132825.png)

In the event-log CSV file in Timeline Explorer I saw that the attacker was configuring Microsoft Defender registry keys.

![Evidence](images/Pasted%20image%2020261212133323.png)

These are just some of the events. Since the question says 'legitimate' tool, this explains that the attacker abused Microsoft Defender registry keys and the legitimate Windows tool 'MpExtMs.exe' to deploy a backdoor on the system.

**Answer:** 'MpExtMs.exe'

## 14. What is the full path and name of the C2 backdoor file?

Since 'MpExtMs.exe' is tied to Microsoft Defender, I assumed that the answer was inside Microsoft Defender logs. So I opened 'C:\Users\Marin\Desktop\Mistic\Mistic\C\ProgramData\Microsoft\Windows Defender\Support\MPLog-20260707-012555.log'. In 'hayabusa.csv' I found that the event was created on '2026-07-07 11:35:24', so I looked for events after that timestamp.

![Evidence](images/Pasted%20image%2020261212182611.png)

Defender recorded 'Infected file found in trust check' for 'EndpointDlp.dll'. In the same event there are 'rundll32.exe' and 'mpextms.exe' as its parent processes.

**Answer:** 'C:\Users\J0hnS\AppData\Local\PlatformServices\EndpointDlp.dll'

## 15. What is the full path and name of the file the attacker staged and prepared for data exfiltration?

In the prefetch CSV file I found that 'CURL.EXE' was executed. I examined it and saw that the attacker ran it against one ZIP file.

![Evidence](images/Pasted%20image%2020261213152014.png)

The attacker archived the exfiltrated data to this ZIP file.

**Answer:** 'C:\Users\J0hnS\AppData\Local\Temp\3gh4tn4.zip'

## 16. The attacker attempted to steal credentials from the victim's system. What is the SHA256 hash of the malware the attacker used to achieve this goal?

In 'C:\Users\Marin\Desktop\Mistic\Mistic\C\ProgramData\Microsoft\Windows Defender\Support\MPLog-20260707-012555.log' I found that the attacker was executing 'LaZagne.exe', an open-source credential-recovery tool designed to extract stored passwords from a computer. Attackers use it to gather passwords from users.

![Evidence](images/Pasted%20image%2020261213145550.png)

The SHA256 hash can be observed in this Windows Defender log.

**Answer:** 'dc06d62ee95062e714f2566c95b8edaabfd387023b1bf98a09078b84007d5268'

## 17. What is the full path of the user's DPAPI credential history file referenced in the credential-stealer's Prefetch file?

In the prefetch CSV file I searched for the keyword 'CREDHIST' and found an event. I opened the 'Files Loaded' column and, at the very bottom, found the answer.

![Evidence](images/Pasted%20image%2020261213152702.png)

**Answer:** 'C:\USERS\J0HNS\APPDATA\ROAMING\MICROSOFT\PROTECT\CREDHIST'
