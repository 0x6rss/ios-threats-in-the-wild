iOS Threats in the Wild
This repository tracks iOS threats for defensive security research. It brings together sample files and field reports on Coruna, DarkSword, GhostWave, and GHOSTKNIFE. The goal is to distinguish which iOS versions attackers targeted, what they delivered, and where researchers confirmed an infection.
Repository layout
The directories contain research files and exploit kit samples grouped by the iOS versions they reference.
Directory	iOS versions
ios-13-17/	iOS 13 through iOS 17
ios-18/	iOS 18
ios-26/	iOS 26
[!WARNING]
Treat all samples as untrusted. The .js.txt suffix marks JavaScript stored as plain text. Review the files offline in an isolated environment. Avoid executing the scripts or following embedded URLs.

How threat actors use exploit kits
An exploit kit groups multiple exploits so different actors can reuse them across campaigns. Google Threat Intelligence Group documented 23 exploits across five chains in Coruna. Zimperium zLabs traced GhostWave variants to DarkSword.

The same exploit chain can deliver different malware. In a campaign targeting users in Saudi Arabia, Google observed UNC6748 using DarkSword to deliver GHOSTKNIFE, a JavaScript backdoor that can collect messages, take screenshots, and record audio. Other DarkSword campaigns delivered GHOSTBLADE or GHOSTSABER.

The GHOSTKNIFE assessment comes from published research. No file in this collection has been verified as a GHOSTKNIFE sample.
Evidence by iOS version
iVerify documented Coruna and DarkSword infections in October and November 2026. Its figures group infections by kit. A campaign’s target range does not establish a successful infection on every build in that range.
Coruna and DarkSword
iOS version	Evidence	Finding
13.0–17.2.1	Coruna campaigns	Google documented this target range and recovered an exploit delivered to an iOS 17.2 device. The outcome on that device was not reported.
15.8.3	Server logs	C2Hunters saw a Coruna completion event followed by payload downloads. The logs could not distinguish a victim from an operator test.
16.1 and 16.3.1	Device check-ins	Censys recorded repeated check-ins from two clients reporting these versions during a Coruna campaign.
17.4.1 and 17.5.1	Code references	Lookout found these version strings in code carried over into DarkSword. The strings do not confirm infections on either release.
18.4–18.7	DarkSword campaigns	Google documented attacks in Saudi Arabia, Türkiye, Malaysia, and Ukraine. iVerify traced an infection to an Instagram ad without publishing the phone’s exact build.
18.6.2	Lab confirmation	Zimperium zLabs verified that a test iPhone 11 sent its Apple Notes database and an inventory of 214 installed apps to the attacker’s server.
18.1.1, 18.7.1 and 18.7.2	Delivery observed	iVerify observed a campaign serving DarkSword to these additional releases. The report does not verify a successful infection on each one.
iOS 26
iOS version	Evidence	Finding
26.0–26.2	Targeting observed	GeoEdge saw an advertising campaign select C10 for these releases.
26.3	Delivery observed	Ohey received C10 files during a research visit presenting as iOS 26.3. The captured logs did not show a successful compromise.
26.3.1–26.6.1	Version labels	The research material references selected releases in this range. No device evidence in this collection confirms an infection on those builds.
26.6.1	False positive in a separate investigation	VULONE found a dashboard entry marked as a successful compromise. The execution log showed the attempt stopped at the version check after four milliseconds.
Interpreting iOS 26 reports
- Device telemetry. On 17 November 2026, iVerify reported that it had seen no successful Coruna or DarkSword attacks on devices running versions later than iOS 18.7. That finding covers the devices it could observe at the time.
- A separate DarkSword port. On 14 December 2026, Amnesty International Security Lab reported that Intellexa had a DarkSword version adapted for iOS 26. The report does not identify a confirmed iOS 26 infection by that port or link the port to these files.
- Patch history. Apple’s iOS 26.3 advisory lists a fix for CVE-2026-20700. Apple says the reported attacks involved versions before iOS 26.
Contributing evidence
For a reported infection, include the observation date, the iOS version and build if known, and a public source or redacted forensic evidence linking the chain to activity on the device. Label lab tests separately. Remove personal data and credentials before sharing.
Disclaimer
This collection is provided solely for threat intelligence, research, and defensive analysis. Some files may contain malicious code. Use these materials only in environments you own or have explicit permission to assess. Publication does not grant permission to access devices, monitor users, or collect their data.
