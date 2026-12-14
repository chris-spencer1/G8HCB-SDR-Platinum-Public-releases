# G8HCB SDR Platinum public releases

Official Windows x64 downloads for G8HCB SDR Platinum, a software-defined radio application for analogue and digital radio, DAB/DAB+, TV and aircraft reception.

## Latest tester prerelease · v2026.12.13.1

**[Download the Windows x64 installer](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.13.1/G8HCB-SDR-Platinum-Setup-2026.12.13.1.exe)**

Run the setup EXE to install for your Windows user account. Receiver drivers are installed separately. [Release notes](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/tag/v2026.12.13.1) · [Matching source ZIP](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.13.1/G8HCB-SDR-Platinum-Source-2026.12.13.1.zip) · [SHA-256 checksums](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.13.1/SHA256SUMS-2026.12.13.1.txt)

## Signal Sniper

[Watch the Signal Sniper demo on YouTube](https://www.youtube.com/watch?v=tAGoWCP5xz0)

Signal Sniper uses a fast Fourier transform (FFT) to inspect a whole block of spectrum at once. It checks peaks on the selected channel grid against the live squelch and nearby noise, then examines promising signals for voice. The analogue Snipers can check for AM or NFM speech. The DIGI Snipers look for DMR or D-STAR sync and wait for decoded voice before opening the audio. Wider ranges are scanned in overlapping blocks.

| Sniper | Range and modes |
| --- | --- |
| Air Band | 118–137 MHz, AM voice, with 8.33 or 25 kHz channel spacing |
| 2 m | 144–146 MHz, with separate NFM and DMR/D-STAR Snipers |
| 70 cm | 430–440 MHz, with separate NFM and DMR/D-STAR Snipers |
| Custom Mixed Mode | Your start and end frequencies, channel step and choice of AM, NFM, DMR and D-STAR |

White tags mark candidates, green marks the channel playing audio, and red shows a rejection reason or an ignored frequency. Set a **1–120 second dwell** or listen until the carrier drops. **Reply wait** can hold the frequency for up to 30 seconds for a reply. **Skip current** moves on and allows a later visit. **Ignore current** blocks the frequency. Each Sniper has five slots for saving scan settings and the block list.

## What’s new in this build

- **Session Log.** Review every qualifying lock or group by frequency and mode to see the last heard time and total count. The log shows duration, peak signal strength, memory matches and decoded digital details when available, including DMR colour code, time slot and talkgroup, or D-STAR callsign and routing. Export CSV for band analysis or use **Add to memories** to start a memory bank.
- **Receiver gain controls.** Use **File → Receiver gain controls** for gain and supported hardware filters. Detected receivers have their own tabs, with gain profiles for Radio, Snipers and decoders, and supported broadcast workspaces.
- **Fewer I/Q interruptions.** Capture continues while the digital voice decoder shuts down between checks. The RSP1A queue has more room for short bursts, and an analogue lock can resume on the same dwell after a brief I/Q gap. The measured RSP1A retests at 2 m NFM and in DMR scanning recorded zero queue drops and I/Q gaps.

## RTL-SDR testers wanted

The Snipers support **SDRplay RSP1A**, **Nooelec NESDR SMArt v5**, **RX-888** and **RX-888 MkII**. **RTL-SDR Blog V3, V4 and V4L (Lite)** are experimental. Feedback from those Blog models and the Nooelec is especially welcome.

1. In **70CM NFM Signal Sniper**, choose **Sector sweep → Full band** and enable **Check for NFM voice**. Check how reliably it opens on clear speech, stays with a conversation through pauses, and resumes the sweep.
2. In **70CM DIGI Signal Sniper**, try a known active DMR or D-STAR channel. Check that the tag turns green when voice plays, data bursts stay silent, and **Skip current** moves the scan on.
3. When reporting results, include your SDR model, scan range or frequency, mode and approximate run time. If audio drops or scanning stalls, please include any **I/Q gaps**, **queue drops** or **Receiver overload** shown. A Session Log CSV is helpful if you can share it.

## More to explore

- **Aircraft** combines VDL Mode 2, VHF ACARS, ADS-B and experimental HFDL in a decoder window with an offline globe. A Nooelec can briefly switch from a VHF link to receive ADS-B, then return to the VHF channels.
- **APRS and POCSAG** have dedicated decoder windows. APRS plots station beacons on a map, and POCSAG shows decoded messages with raw payload details when available.
- **Help → Feature guides** covers setup, how to read the decoder windows, the FFT and voice checks behind the Snipers, and how to build a memory list from a scan.

[Browse all public releases](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases)

73 de G8HCB
