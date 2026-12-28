---
layout: post
title: Traffic Analysis - THE LUCKY TURKEY
subtitle: You were supposed to protect us!.
cover-img: /assets/img/analysis/malware-analysis.png
thumbnail-img: ""
tags: [analysis, security, network]
---

* TOC
{:toc}

## BACKGROUND

Working as an analyst at a security operations center (SOC) for a Thanksgiving-themed gambling company, you see alerts for NetSupport RAT on 93.152.209[.]36:443.  Against all odds, you weren't betting on seeing these alerts. But here we are!

You retrieve a packet capture (pcap) of traffic from the associated Windows host to review the activity and verify the alerts.

The characteristics of this environment are:

* LAN segment range:  10.11.10[.]0/24   (10.11.10[.]0 through 10.11.10[.]255)
* Domain:  theluckyturkey[.]com
* AD environment name:  THELUCKYTURKEY
* Active Directory (AD) domain controller:  10.11.10[.]10 - LUCKYTURKEY-DC
* LAN segment gateway:  10.11.10[.]1
* LAN segment broadcast address:  10.11.10[.]255

## METHODOLOGY

From the background information, we get an initial idea that this is a **NetSupport RAT infection**. However, we need to trace the entire timeline to answer the fundamental questions: What, Who, How, When, and Why.

We load the sample into Zui to check whether any Suricata alerts are triggered. This helps us narrow our inspection to a few relevant data points.

We see the following alerts being triggered multiple times:
* ET INFO NetSupport Remote Admin Checkin
* ET POLICY HTTP traffic on port 443 (POST)

![Alerts][alerts]

The source IP address is 10[.]11[.]10[.]147, and the destination IP address is 93[.]152[.]209[.]36.

We investigated this outbound connection and found that the destination IP address is flagged as malicious. Community reputation comments also indicate that it is associated with NetSupport RAT malware.

![Suspicious IP][suspicious-ip]

VirusTotal lists the following domains under the IP address's Relations section:

| Domain | VirusTotal Detection |
|---|---|
| jasitaspot[.]com | 2/92 |
| www[.]piuifoasf[.]com | 3/92 |
| www[.]dasiiiitt[.]com | 5/92 |
| dasiiiitt[.]com | 9/92 |
| aostotaskastv[.]com | 2/92 |
| piuifoasf[.]com | 9/92 |

We also identified two communicating files, both of which are PowerShell scripts:

| SHA-256 | Filename | VirusTotal Detection |
|---|---|---|
| 5df712fea72f3c1ccb7847fa683eb62651d4fa78158a1059d654c9ee9b8e72d4 | Unknown | 26/61 |
| 998778d2ccb8b0fea3c24388cc29b48f836167f63c452e24520683ea90596409 | Vericheckusgo[.]com | 25/62 |

Interestingly, for some reason, one of the PowerShell files has a domain name associated with it.

We check whether the previously identified domains have any corresponding connections in our PCAP. And voilà!

![Domain HIT][domain-hit]

Additionally, we identified several other malicious connections, including:

| Domain | VirusTotal Detection |
|---|---|
| dasiiiitt[.]com | 9/92 |
| crownherliving[.]com | 2/92 |
| wuntred[.]com | 18/92 |
| adsmanagertgo[.]click | 18/92 |

We take an extra step to check whether the domain associated with the file is also present in the PCAP.

![File HIT][file-hit]

We identify HTTP traffic showing a connection to the URL mentioned above.

![Suspicious HTTP request][suspicious-http-request]

The end user appears to have executed a PowerShell command containing this URL. We can verify this by examining the User-Agent string. The PowerShell script acts as a staged payload delivery mechanism, similar to the ClickFix technique, and is executed directly by the victim.

## STAGE

The PowerShell script follows a staged execution approach. We'll walk through each stage to understand its functionality.

### FIRST STAGE

![Obfuscated script][obfuscated-script]

The PowerShell script is obfuscated; we use [MinusOne][minusone] to deobfuscate it.

**Script Overview 1.1**

![Code snippet 1.1][code-snippet-1.1]

1\. The script first checks whether the device name/hostname contains the string *CLEAN*. If a match is found, execution is terminated. This is likely an environment check designed to evade sandbox analysis.

2\. Interestingly, the PowerShell script embeds a C# wrapper to launch the process in hidden mode, preventing the execution window from being displayed to the user.

3\. Finally, the script references a directory under `ProgramData`, which may serve as a location for storing subsequent payloads or other files.

**Script Overview 1.2**

![Code snippet 1.2][code-snippet-1.2]

1\. The script extracts the embedded Python code and writes it to a file in the `TEMP` directory.

**Script Overview 1.3**

![Code snippet 1.3][code-snippet-1.3]

1\. The script downloads the embedded Python distribution and extracts it into the local `AppData` directory. It dynamically selects and downloads the appropriate version based on the system architecture.

**Script Overview 1.4**

![Code snippet 1.4][code-snippet-1.4]

1\. The script implements multiple methods for downloading Python and other required files. These include .NET `HttpClient`, .NET `WebClient`, PowerShell `Invoke-WebRequest`, and curl (via `curl.exe`), providing alternative download mechanisms.

**Script Overview 1.5**

![Code snippet 1.5][code-snippet-1.5]

1\. The script attempts to extract the downloaded Python embedded distribution into the respective directories. If the download or extraction fails, it falls back to downloading the standard Python binary using the previously described download methods.

**Script Overview 1.6**

![Code snippet 1.6][code-snippet-1.6]

1\. Finally, the embedded Python code is executed using the downloaded Python distribution.

### SECOND STAGE

**Script Overview 2.1**

![Code snippet 2.1][code-snippet-2.1]

1\. The embedded Python script begins with hardcoded configuration variables defining the payload URL, working directory, Base64-encoded anchor, and Python runtime download URLs.

**Script Overview 2.2**

![Code snippet 2.2][code-snippet-2.2]

1\. The script downloads the MP4 file containing another Python-stage payload. The payload is then decrypted and saved as a Python file in the temporary directory.

2\. Once decrypted and saved, the Python file is executed using the Python interpreter.

![MP4 payload][mp4-payload]

In parallel, we can observe a request to the specified MP4 resource. The decrypted content is then retrieved using the same Python functions.

### THIRD STAGE

**Script Overview 3.1**

1\. Similar to the previous script, this script also begins with hardcoded configuration variables. The key components are described below:

| Variable         | Value                | Description                                      |
| ---------------- | -------------------- | ------------------------------------------------|
| _CH_RUN       | OneDriveSyncHelper | Name of the startup task.                        |
| _CH_SCRIPT     | runtime.py        | Python script executed at startup.               |
| _CH_EXE_B64    | misEN.exE         | Executable launched from the dropped files.      |
| _CH_INI_PACKED | MJPBQ.InI        | Configuration file for the Client32 application. |

**Script Overview 3.2**

![Code snippet 3.2][code-snippet-3.2]

1\. The script executes with its window hidden.

2\. It adds an entry to the Windows Run registry key named `OneDriveSyncHelper`, configured to execute `runtime.py` at startup.

3\. It selects a randomly named directory within the Public folder.

4\. It decodes Base64-encoded blobs embedded within the script and drops the extracted files into the selected directory.

5\. Finally, it executes the previously identified `misEN.exe` from the dropped files in the Public directory.


## EXECUTION

The following files are dropped during the execution of the previous stage:

| File                       | Type                  | SHA256                                                             | VirusTotal Detection |
| -------------------------- | --------------------- | ------------------------------------------------------------------ | -------- |
| AUDIOcaPTurE.dLL         | PE32 DLL (x86)        | 2cc8ebea55c06981625397b04575ed0eaad9bb9f9dc896355c011a62febe49b5 | 3/70      |
| HtCtL32.DlL              | PE32 DLL (x86)        | 6562585009f15155eea9a489e474cebc4dd2a01a26d846fdd1b93fdc24b0c269 | 2/63      |
| MJPBQ.InI                | INI Configuration     | 939ccc8c10168155012e3fc9b1562423aee5c42fab483c10deb49197ab112133 | 1/59      |
| MSvcR100.DlL             | PE32 DLL (x86)        | 8793353461826fbd48f25ea8b835be204b758ce7510db2af631b28850355bd18 | 0/69      |
| NSKbfLtr.iNF             | Windows INF           | d96856cd944a9f1587907cacef974c0248b7f4210f1689c1e6bcac5fed289368 | 0/60      |
| NSM.inI                  | INI Configuration     | e0ed36c897eaa5352fab181c20020b60df4c58986193d6aaf5bf3e3ecdc4c05d | 1/59      |
| NSm.LiC                  | License File          | e09980d1b1c508eb29d2931ac92f8d0a7e49ca5fe6ab6277fabf097a0b033b63 | 19/60      |
| ReW.BIN                  | Binary Data           | b0935a6e5a81f3bed34367ebb87a96543a5a2a2b2fe4596e96e655b7715a3e28 | 0/56      |
| TCctl32.DLL              | PE32 DLL (x86)        | 6ffe12cdfe0a36dec4b4a40ecdafb4097b1af7c340b0fcecf9f5c67b7fa8b299 | 2/70      |
| VK_sWiFTshAdEr_ICd.jSON  | JSON                  | 32d83ff113fef532a9f97e0d2831f8656628ab1c99e9060f0332b1532839afd9 | 0/60      |
| Vk_swIfTSHadER.dlL       | PE32+ DLL (x64)       | aa4fc4eb78d08de797220a8b9c1db3f8a584ffcb85dda47b71a11eb306280395 | 0/71      |
| WEBVIew2_InTeGRaTIOn.DLl | PE32+ DLL (x64)       | e6b595c19b931960c18d562fe16bd4fa05d724b812d10945c2f965bf836783a8 | 0/70      |
| misEN.exE                | PE32 Executable (x86) | 275e5b085534f64313b50cbdcb08ecd59c57d21c96bb937f140ee92a3d27f792 | 21/69      |
| nSM_vPrO.inI             | INI Configuration     | 4bfa4c00414660ba44bddde5216a7f28aeccaa9e2d42df4bbff66db57c60522b | 0/59      |
| pciCL32.DLL              | PE32 DLL (x86)        | 63aa18c32af7144156e7ee2d5ba0fa4f5872a7deb56894f6f96505cbc9afe6f8 | 23/68      |
| pciCapi.dLL              | PE32 DLL (x86)        | 2dfdc169dfc27462adc98dde39306de8d0526dcf4577a1a486c2eef447300689 | 2/69      |
| pcichEK.DlL              | PE32 DLL (x86)        | 0cff893b1e7716d09fb74b7a0313b78a09f3f48c586c31fc5f830bd72ce8331f | TBD      |
| remcmdstub.exe           | PE32 Executable (x86) | 5e6089839b18e87494fc956e9aaf9476a1d82ae5b075457c3c103ac29c172110 | 5/55      |
| vulkan-1.dlL             | PE32+ DLL (x64)       | c36b5c170d1e59a957fc67f17df28605e275ec6e01f3d4c03531f6fd251c5189 | 0/71      |
| wDAG.DlL                 | PE32+ DLL (x64)       | 2edf10f0af08c32b7721becc063297d09362e76e1f5a18f0d81837752363b578 | 0/69      |

Within the INI file, we identified a secondary gateway, piuifoasf[.]com, which was also observed in the VirusTotal relationship data.

![Secondary gateway][secondary-gateway]

Immediately after `client32.exe` (i.e., `misEN.exe`) is executed, we observe a persistent connection to `93.152.209[.]36/fakeurl.html`, which serves encoded data. This can be further verified by examining the NetSupport-related strings.

![Persistent connection][persistent-connection]

## QUESTION & ANSWER

1. What is the date and start time of the NetSupport RAT traffic? **2026-11-10 18:22:07.728744**
2. What is the IP address of the infected Windows client? **10.11.10[.]147**
3. What is the MAC address of the infected Windows client? **00:12:f0:e5:17:43**
4. What is the host name of the infected Windows client? **DESKTOP-5OMVI3L**
5. What is the user account name from the infected Windows client? **edward.winslow**

[alerts]: ../assets/img/nta/turkey/alerts.png
[suspicious-ip]: ../assets/img/nta/turkey/suspicious-ip.png
[domain-hit]: ../assets/img/nta/turkey/domain-hit.png
[file-hit]: ../assets/img/nta/turkey/file-hit.png
[suspicious-http-request]: ../assets/img/nta/turkey/suspicious-http-request.png
[obfuscated-script]: ../assets/img/nta/turkey/obfuscated-script.png
[minusone]: https://minusone.skyblue.team/
[code-snippet-1.1]: ../assets/img/nta/turkey/code-snippet-1.1.png
[code-snippet-1.2]: ../assets/img/nta/turkey/code-snippet-1.2.png
[code-snippet-1.3]: ../assets/img/nta/turkey/code-snippet-1.3.png
[code-snippet-1.4]: ../assets/img/nta/turkey/code-snippet-1.4.png
[code-snippet-1.5]: ../assets/img/nta/turkey/code-snippet-1.5.png
[code-snippet-1.6]: ../assets/img/nta/turkey/code-snippet-1.6.png
[code-snippet-2.1]: ../assets/img/nta/turkey/code-snippet-2.1.png
[code-snippet-2.2]: ../assets/img/nta/turkey/code-snippet-2.2.png
[mp4-payload]: ../assets/img/nta/turkey/mp4-payload.png
[code-snippet-3.2]: ../assets/img/nta/turkey/code-snippet-3.2.png
[secondary-gateway]: ../assets/img/nta/turkey/secondary-gateway.png
[persistent-connection]: ../assets/img/nta/turkey/persistent-connection.png
