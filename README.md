# G8HCB SDR Platinum public releases

Official public downloads of G8HCB SDR Platinum, a Windows x64 software-defined radio application.

## Latest tester prerelease · v2026.12.12.1

[Download the Windows test kit](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.12.1/G8HCB-SDR-Platinum-Windows-Test-Kit-2026.12.12.1.zip) · [Release notes](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/tag/v2026.12.12.1)

The ZIP contains the per-user installer, matching source ZIP, SHA-256 checksums and a tester checklist. Extract the kit and run the setup EXE.

## What’s new

- **Signal Snipers** monitor a block of spectrum at once and jump to active voice channels. The presets cover airband AM, 2 m and 70 cm NFM and DMR/D-STAR. Custom Mixed Mode lets you set the range, channel step and modes.
- **Aircraft** combines VDL Mode 2, VHF ACARS, ADS-B and experimental HFDL in a decoder window with an offline globe. A Nooelec can briefly switch from a VHF link to receive ADS-B, then return to the VHF channels.
- **APRS and POCSAG** have dedicated decoder windows. APRS plots station beacons on a map, and POCSAG shows decoded messages with raw payload details when available.
- **Help → Feature guides** covers setup, how to read the decoder windows, and the FFT and voice checks behind the Snipers.

## What to test on 70 cm

1. **70CM NFM Signal Sniper.** Choose **Sector sweep → Full band** and leave **Check for NFM voice** on. Listen for clear analogue speech when a tag turns green. Check whether digital bursts stay silent and whether the sweep resumes after a call.
2. **70CM DIGI Signal Sniper.** Try a known active DMR or D-STAR channel. Check that the tag turns green when decoded voice plays and that the sweep resumes after the transmission.

When reporting results, include your SDR model, the frequency or scan range, the mode, and what you heard or saw.

[Browse all public releases](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases)

73 de G8HCB
