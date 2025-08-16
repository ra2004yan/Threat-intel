Scenario
The accountant at the company received an email titled "Urgent New Order" from a client late in the afternoon. When he attempted to access the attached invoice, he discovered it contained false order information. Subsequently, the SIEM solution generated an alert regarding downloading a potentially malicious file. Upon initial investigation, it was found that the PPT file might be responsible for this download. Could you please conduct a detailed examination of this file?


Tools: VirusTotal, ANY.RUN
MD5 Hash: 12c1842c3ccafe7408c23ebf292ee3d9 


1) Determining the creation time of the malware can provide insights into its origin. What was the time of malware creation?


2) Identifying the command and control (C2) server that the malware communicates with can help trace back to the attacker. Which C2 server does the malware in the PPT file communicate with?


3) Identifying the initial actions of the malware post-infection can provide insights into its primary objectives. What is the first library that the malware requests post-infection?


4) By examining the provided Any.run report, what RC4 key is used by the malware to decrypt its base64-encoded string? 


5) By examining the MITRE ATT&CK techniques displayed in the Any.run sandbox report, identify the main MITRE technique (not sub-techniques) the malware uses to steal the user’s password.


6) By examining the child processes displayed in the Any.run sandbox report, which directory does the malware target for the deletion of all DLL files?


7) Understanding the malware's behavior post-data exfiltration can give insights into its evasion techniques. By analyzing the child processes, after successfully exfiltrating the user's data, how many seconds does it take for the malware to self-delete?
