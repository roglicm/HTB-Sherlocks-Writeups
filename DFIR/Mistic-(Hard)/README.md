# Mistic (Hard)

## Scenario

Threat actors are abusing client-management tools to socially engineer users seeking technical assistance online. A game streamer searched for help with a workstation issue, interacted with an attacker, and had their system compromised.

## 1. Which game was the streamer having issues with?

Autopsy searches in the Windows Gather Database and browser artefacts showed that the victim searched Bing for help opening **Domino Cafe**.

![Windows Gather Database](images/Pasted%20image%2020261207201950.png)

![Bing search](images/Pasted%20image%2020261207202956.png)

**Answer:** `Domino Cafe`

## 2. What was the attacker's username on the forum?

Browser artefacts showed Reddit activity. The relevant history entry identified the other user as **Unknown Guardian**.

![Reddit artefact](images/Pasted%20image%2020261207203723.png)

![Forum conversation](images/Pasted%20image%2020261207204243.png)

**Answer:** `Unknown Guardian`

## 3. Which remote-management tool and version did the victim open?

Shimcache showed `Quick Assist 2.0.35.0`. The BAM registry data confirmed execution by the victim account (`J0hnS`, SID ending in `1001`).

![Shimcache](images/Pasted%20image%2020261208203836.png)

![BAM execution evidence](images/Pasted%20image%2020261208211551.png)

**Answer:** `Quick Assist 2.0.35.0`

## 4. When did the victim run the remote-management tool? (UTC)

The Quick Assist prefetch entry showed a single execution.

![Prefetch timeline](images/Pasted%20image%2020261208213925.png)

**Answer:** `2026-07-07 09:44:04`

## 5. When did the victim first enter the session code? (UTC)

Quick Assist data in the WebView LevelDB log contained session metadata and JWT tokens. The `iat` value converted to UTC gives the first session time.

![Quick Assist session data](images/Pasted%20image%2020261209134103.png)

![JWT issued-at value](images/Pasted%20image%2020261209140604.png)

![Converted UTC time](images/Pasted%20image%2020261209140442.png)

**Answer:** `2026-07-07 09:45:07`

## 6. What session code did the victim enter?

In `C/Users/J0hnS/AppData/Local/Temp/RemoteHelp/EBWebView/Default/Local Storage/leveldb/000003.log`, the `sk` field contains the session key.

![Session key](images/Pasted%20image%2020261210204635.png)

**Answer:** `l9lk8r`
