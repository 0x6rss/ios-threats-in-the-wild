# iOS Threats in the Wild

This repository tracks iOS threats for **defensive security research**. It brings together sample files and field reports on **Coruna**, **DarkSword**, **GhostWave**, and **GHOSTKNIFE**. The goal is to distinguish which iOS versions attackers targeted, what they delivered, and where researchers confirmed an infection.

## Repository layout

The directories contain research files and exploit kit samples grouped by the iOS versions they reference.

| Directory | iOS versions |
| --- | --- |
| `ios-13-17/` | iOS 13 through iOS 17 |
| `ios-18/` | iOS 18 |
| `ios-26/` | iOS 26 |

> [!WARNING]
> Treat all samples as untrusted. The `.js.txt` suffix marks JavaScript stored as plain text. Review the files offline in an isolated environment. Avoid executing the scripts or following embedded URLs.

## How threat actors use exploit kits

An exploit kit groups multiple exploits so different actors can reuse them across campaigns. [Google Threat Intelligence Group][coruna] documented 23 exploits across five chains in **Coruna**. [Zimperium zLabs][zlabs-c10] traced **GhostWave** variants to **DarkSword**.

The same exploit chain can deliver different malware. In a campaign targeting users in Saudi Arabia, [Google][darksword] observed UNC6748 using **DarkSword** to deliver **GHOSTKNIFE**, a JavaScript backdoor that can collect messages, take screenshots, and record audio. Other DarkSword campaigns delivered GHOSTBLADE or GHOSTSABER.

The GHOSTKNIFE assessment comes from published research. No file in this collection has been verified as a GHOSTKNIFE sample.

## Evidence by iOS version

[iVerify documented Coruna and DarkSword infections][infections] in October and November 2026. Its figures group infections by kit. **A campaign’s target range does not establish a successful infection on every build in that range.**

### Coruna and DarkSword

| iOS version | Evidence | Finding |
| --- | --- | --- |
| 13.0–17.2.1 | Coruna campaigns | [Google][coruna] documented this target range and recovered an exploit delivered to an iOS 17.2 device. The outcome on that device was not reported. |
| 15.8.3 | Server logs | [C2Hunters][c2hunters] saw a Coruna completion event followed by payload downloads. The logs could not distinguish a victim from an operator test. |
| 16.1 and 16.3.1 | Device check-ins | [Censys][censys] recorded repeated check-ins from two clients reporting these versions during a Coruna campaign. |
| 17.4.1 and 17.5.1 | Code references | [Lookout][lookout] found these version strings in code carried over into DarkSword. The strings do not confirm infections on either release. |
| 18.4–18.7 | DarkSword campaigns | [Google][darksword] documented attacks in Saudi Arabia, Türkiye, Malaysia, and Ukraine. [iVerify][ad] traced an infection to an Instagram ad without publishing the phone’s exact build. |
| 18.6.2 | Lab confirmation | [Zimperium zLabs][lab] verified that a test iPhone 11 sent its Apple Notes database and an inventory of 214 installed apps to the attacker’s server. |
| 18.1.1, 18.7.1 and 18.7.2 | Delivery observed | [iVerify][routing] observed a campaign serving DarkSword to these additional releases. The report does not verify a successful infection on each one. |

### iOS 26

| iOS version | Evidence | Finding |
| --- | --- | --- |
| 26.0–26.2 | Targeting observed | [GeoEdge][geoedge] saw an advertising campaign select C10 for these releases. |
| 26.3 | Delivery observed | [Ohey][ohey] received C10 files during a research visit presenting as iOS 26.3. The captured logs did not show a successful compromise. |
| 26.3.1–26.6.1 | Version labels | The research material references selected releases in this range. No device evidence in this collection confirms an infection on those builds. |
| 26.6.1 | False positive in a separate investigation | [VULONE][vulone] found a dashboard entry marked as a successful compromise. The execution log showed the attempt stopped at the version check after four milliseconds. |

### Interpreting iOS 26 reports

- **Device telemetry.** On 17 November 2026, [iVerify][observations] reported that it had seen no successful Coruna or DarkSword attacks on devices running versions later than iOS 18.7. That finding covers the devices it could observe at the time.
- **A separate DarkSword port.** On 14 December 2026, [Amnesty International Security Lab][amnesty] reported that Intellexa had a DarkSword version adapted for iOS 26. The report does not identify a confirmed iOS 26 infection by that port or link the port to these files.
- **Patch history.** [Apple’s iOS 26.3 advisory][apple] lists a fix for CVE-2026-20700. Apple says the reported attacks involved versions **before iOS 26**.

## Contributing evidence

For a reported infection, include the observation date, the iOS version and build if known, and a public source or redacted forensic evidence linking the chain to activity on the device. Label lab tests separately. Remove personal data and credentials before sharing.

## Disclaimer

This collection is provided solely for threat intelligence, research, and defensive analysis. Some files may contain malicious code. Use these materials only in environments you own or have explicit permission to assess. Publication does not grant permission to access devices, monitor users, or collect their data.

[coruna]: https://cloud.google.com/blog/topics/threat-intelligence/coruna-powerful-ios-exploit-kit
[darksword]: https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain
[infections]: https://www.iverify.com/blog/coruna-darksword-infections-november-2026
[observations]: https://www.iverify.com/blog/the-rise-and-rise-of-darksword-attacks
[ad]: https://www.iverify.com/blog/malvertising-coruna-darksword-iphone-exploits
[lab]: https://zimperium.com/blog/inside-coruna-and-darksword-chains-from-web-lures-to-ios-exploitation
[routing]: https://www.iverify.com/blog/ios-exploit-kits-global-news-sites
[geoedge]: https://www.geoedge.com/ios-exploit-kit-coruna-darksword-c10-campaign/
[ohey]: https://ohey.ca/threats/ios-exploits/ghostwave/
[zlabs-c10]: https://zimperium.com/blog/ghostwaves-and-ghostblade-how-coruna-and-darksword-evolved-into-multi-chain-ios-delivery-hubs
[amnesty]: https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/
[vulone]: https://vulone.com/blog/inside-a-russian-language-darksword-c2-running-an-iphone-exploit-factory
[apple]: https://support.apple.com/en-us/126346
[censys]: https://censys.com/blog/darksword-coruna-open-directory-finding-report
[c2hunters]: https://c2huntersresearch.com/blog/2026-09/inside-one-attackers-server/
[lookout]: https://security.lookout.com/threat-intelligence/article/darksword
