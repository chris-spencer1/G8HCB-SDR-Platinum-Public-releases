# G8HCB SDR Platinum

Windows x64 software-defined radio for live listening, wideband scanning, multichannel recording and digital decoding. Monitor aircraft and vessels, explore LoRa mesh traffic, or use a compatible receiver for digital radio and television.

## Windows tester preview · 2026.12.24.1

**[Download the Windows installer](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.24.1/G8HCB-SDR-Platinum-Setup-2026.12.24.1.exe)** · [Matching source ZIP](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.24.1/G8HCB-SDR-Platinum-Source-2026.12.24.1.zip) · [SHA-256 checksums](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/download/v2026.12.24.1/SHA256SUMS-2026.12.24.1.txt) · [Release notes](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases/tag/v2026.12.24.1)

The installer was refreshed under the same version number. If you downloaded it earlier, use the link above to get the update. For the application source and build instructions, download `G8HCB-SDR-Platinum-Source-2026.12.24.1.zip`. GitHub’s automatic archives contain only this downloads repository.

> **Reusing code?** The [GNU GPL v3](https://opensource.org/license/gpl-3.0) requires you to provide access to the matching source when you redistribute a covered binary. [See what to share](help/2026.12.24.1/README.md#sharing-code-and-builds).

**[Read the full online user guide · 2026.12.24.1](help/2026.12.24.1/README.md)**

[First setup](help/2026.12.24.1/README.md#getting-started) · [Receiver settings](help/2026.12.24.1/README.md#receiver-setup) · [Sniper recording](help/2026.12.24.1/README.md#multichannel-recording) · [Playback filters](help/2026.12.24.1/README.md#search-and-playback) · [Keyboard shortcuts](help/2026.12.24.1/README.md#display-and-shortcuts) · [Troubleshooting](help/2026.12.24.1/README.md#troubleshooting)

### Install and get started

1. Use **Windows 10 or 11 x64**. Install the driver or runtime for your receiver separately, then run the unsigned setup for your Windows account. The installer preserves existing station memories and settings. The desktop shortcut is optional.
2. Connect the receiver and a suitable antenna. Choose **Radio**, select the receiver and tune with VFO A or B. **File → Gain Controls** opens receiver-specific settings.
3. For a scanner, open a **Signal Sniper** from **File**. Set squelch just above local noise and choose **Listen**. Use **Help → Feature guides** for signal detection, recording and decoder instructions.

The application is free to use. After ten minutes a reminder offers an optional way to support development. It appears once per launch. Choose **Close**, press **Esc** or use the window’s **×** to dismiss it. The link and QR code remain available in **About**.

## Radio, memories and audio

- **Dual VFOs** support AM, USB, LSB, NFM and WFM with independent bandwidth, squelch, CTCSS removal and noise reduction. Tune by entering MHz, turning the knob or clicking the live display. Read programme details and RadioText on the WFM RDS ticker.
- **Digital voice** covers conventional DMR and experimental D-STAR. DMR sends timeslot 1 to the left and timeslot 2 to the right. Inspect colour code, radio ID, talkgroup, destination and call type. D-STAR can show caller, destination and repeater route. Digital AFC corrects frequency offset. Radio decodes one digital voice frequency at a time.
- **Position reports** from DMR embedded GPS and D-STAR D-PRS can show coordinates, a Maidenhead locator and a station history with up to ten recent reporting stations.
- **Noise reduction** offers Log-MMSE, Wiener and Neural Speech with a separate level per VFO. Processing runs locally. Tune the level for intelligibility and compare with unprocessed audio.
- **Memory scanner** can follow the whole included list, current search results or selected banks. Pick either VFO, adjust quiet dwell, hold and resume delay, and use pause, skip or temporary lockout. Save and recall station lists as CSV.
- **Radio and scanner audio** can record continuously or keep received signals with adjustable gaps and a time limit. Choose 48 kHz stereo WAV with automatic splitting or MP3 at 64, 128 or 192 kb/s. A CSV reception index links UTC, channel and frequency to positions in the saved audio. Click a row to seek during playback.

[Tune and decode voice](help/2026.12.24.1/README.md#radio-and-digital-voice) · [Scan memories and index recordings](help/2026.12.24.1/README.md#memories-and-audio)

## Signal Sniper

| Scanner | What it monitors |
| --- | --- |
| Air Band | 118–137 MHz AM voice with 8.33 or 25 kHz channel spacing |
| 2 m and 70 cm NFM | Analogue FM on 144–146 MHz or 430–440 MHz |
| 2 m and 70 cm DIGI | DMR and D-STAR voice on the same amateur bands |
| Custom Mixed Mode | A custom range and step with AM, NFM, DMR and D-STAR in any combination |

Choose a **fixed window** to keep a block in view or **sector sweep** for a wider search. Sniper checks the spectrum across each tuned block with an FFT and tests candidate channels. Labels show active calls, ignored frequencies and rejection reasons. Set live squelch and volume, speech checks, hang, dwell and reply wait. Hold a peak, resume, skip or ignore a channel. Store five configurations per Sniper with ranges and exclusions.

**Custom Mixed Mode** can assign different blocks to multiple receivers. Each has independent squelch, volume and optional frequency restrictions. The combined display identifies each SDR. Each receiver can play one live call while the recorder follows additional channels.

**Session Log** shows individual locks or distinct frequencies, counts, times, durations and signal levels. Choose the minimum lock duration, inspect decoded digital details and matched positions, sort results, export CSV during a scan and add discovered channels to Radio memories.

[Plan a scan and assign receivers](help/2026.12.24.1/README.md#signal-sniper)

### Record and replay up to 32 simultaneous channels

Choose 1–32 concurrent frequencies across all assigned receivers. New profiles start at 24. DMR timeslots share a slot and can produce separate audio clips. Select WAV, MP3, VITA 49.2 I/Q or audio plus I/Q. **Require decoded digital audio** prioritises voice. **Any carrier above squelch** can retain RF for later inspection. Set the tail and storage folder, watch the live and peak counts and prioritise a selected peak.

The rolling buffer keeps three seconds of recent RF per receiver, with up to two additional seconds for pending calls. This helps recover opening speech and tones. A call that arrives when every slot is occupied can be saved when a slot becomes free.

Recovery depends on available history, queue space, signal quality, computer speed and storage. Time outside the tuned band and missing receiver samples cannot be reconstructed. Check **Partial** and **Recovered** entries for coverage. Saved carrier I/Q can help recover late AM or NFM openings. Digital voice checks can keep data-only bursts out of the audio list.

### Enhanced NFM classification

Select **NFM** and enable **Enhanced NFM classification** before Listen. It recognises CTCSS, DCS, DTMF, ZVEI-1, ZVEI-2, CCIR-1, CCIR-2 and EEA. Shared ZVEI codes may have an unknown variant. Stop and Recall clear the option.

- **Session Log → Signalling** lists individual detections, including events without a voice lock. Export the CSV to keep listening-only results.
- **Recordings → Detected** filters by the types and values actually present. Combine conditions to find clips containing more than one type.
- **Graph → Use Recordings filter** applies the selection to the timeline. Hover over a clip before playback for its codes, timing and coverage.

| Try this filter | Results |
| --- | --- |
| `has:signalling` | Any detected NFM signalling |
| `has:dtmf` | Any DTMF sequence |
| `ctcss:88.5 dtmf:01#` | Clips containing both the tone and the keypad sequence |
| `dcs:023I` | A specific inverted DCS code |
| `has:5tone` | Any five-tone call |
| `zvei2:C2234` | A confirmed ZVEI-2 sequence |
| `sdr:1 freq:430.325 has:ccir\|eea` | Either family on the specified receiver and frequency |
| `tg:255 id:213` | DMR talkgroup and radio ID |

Detections do not start recordings by themselves. A speech check can exclude a tones-only call. Weak or noisy signals can produce false matches. DTMF and position reports may contain private information. Check exports before sharing them.

### Review a saved session

Reopen a UTC session folder and filter by frequency, receiver, station name, mode, DMR ID or talkgroup, callsign, peak dBFS, signalling or coverage. The recording graph plots playable clips against time and frequency. Colour by mode or median signal level, follow live activity, freeze graph updates while recording continues, drag to zoom or jump to the busiest overlap. Hover to inspect a clip before clicking to play.

[Record a session](help/2026.12.24.1/README.md#multichannel-recording) · [Interpret tone codes](help/2026.12.24.1/README.md#enhanced-nfm-classification) · [Search the log and use the graph](help/2026.12.24.1/README.md#search-and-playback)

## Decoders, maps and broadcast reception

Open **File → Decoders** for the six dedicated decoder windows. **Digi Explorer** opens from Radio. DAB, TV and continuous ADS-B have their own workspaces.

| Feature and guide | What you can do |
| --- | --- |
| [Digi Explorer](help/2026.12.24.1/README.md#digi-explorer) | Use preset monitoring or Band Explorer to discover FT8, FT4, WSPR, BPSK31, CW, RTTY and APRS. Follow individual tickers, read transcripts and history, rotate the globe and browse stations and paths. Filter by mode or DXCC, save and reopen full CSV sessions and update the local DXCC table. Receive-only decoding is experimental. |
| [LoRa](help/2026.12.24.1/README.md#lora) | Inspect Meshtastic, MeshCore, LoRa APRS, LoRaWAN and MeshCom packets. Use UK 868, 433 or 439.9125 MHz plans, hold a window, assign two receivers or define custom channels. Discover SF7–12 signals and inspect unknown payload bytes. Filter the map by network and locate position packets. LoRaWAN positioning requires a supported codec and session keys. |
| [AIS marine positioning](help/2026.12.24.1/README.md#track-vessels-with-ais) | Receive AIS 1 and 2 together on one SDR. Plot the latest valid report per MMSI, select a vessel, inspect channel and message type and copy the raw payload. Read name, course, speed and destination when sent. |
| [APRS](help/2026.12.24.1/README.md#read-amateur-packet-reports) | Choose a regional preset or custom frequency. Plot callsigns and SSIDs on an offline map, fit stations, and read beacon times, paths, weather, status and original packet details. |
| [ADS-B](help/2026.12.24.1/README.md#watch-continuous-1090-mhz-traffic) | Track 1090 MHz aircraft on an offline coastline or online street map. Sort by range or last heard, review trails and use HexDB identity lookups or ADS-B Exchange. |
| [Aircraft](help/2026.12.24.1/README.md#combine-aircraft-data-links) | Combine VDL Mode 2, VHF ACARS, ADS-B and experimental HFDL on the aircraft globe. Read interpreted, original or raw messages. Assign separate receivers or take brief ADS-B snapshots with a Nooelec. Try sample traffic without hardware. HFDL requires a separate dumphfdl installation under WSL. |
| [POCSAG and FLEX](help/2026.12.24.1/README.md#pocsag-and-flex) | Monitor a preset pair or up to four nearby channels. Identify protocol and rate, pager address and corrected bits. Review numeric pages, text, raw data and assembled FLEX fragments. |
| [GPS and GNSS](help/2026.12.24.1/README.md#gps-and-gnss) | Multi-system L1 searches GPS, Galileo, BeiDou, QZSS, SBAS and NavIC. Explore GLONASS and other supported bands, replay compatible I/Q, inspect the sky plot, signal history, messages and orbit information, and see which satellites contributed to a fix. |
| [DAB and DAB+](help/2026.12.24.1/README.md#digital-radio) | Scan UK Band III, sort services by station, ensemble or frequency, play a selected station and see programme and audio information. |
| [TV SD and TV HD](help/2026.12.24.1/README.md#terrestrial-television) | Receive DVB-T and DVB-T2 on supported hardware. Scan UK UHF in TV SD, choose a multiplex and programme, watch full screen, inspect codecs and PIDs or save the transport stream. |

## Display and controls

Zoom the linked spectrum and waterfall from 1× to 16×, pan through the captured band, centre on VFO A and adjust floor and damping. **File → UI Settings** previews 23 themes with editable colours, digits, brightness, glow, trace width, grid and text sizes. Save custom themes, exchange them as JSON and control hover help. Use **Ctrl+G** for gain profiles, **Alt+A/B** for tuning and **F11** for full screen.

## Receiver setup

- **SDRplay RSP1A** requires the separately installed SDRplay API 3.15. Adjust RF/LNA and IF gain reduction, AGC speed and target, notch filters and workspace-specific profiles.
- **Nooelec NESDR SMArt v5** uses WinUSB. TV is currently unsupported.
- **RX-888 and RX-888 MkII** require the Cypress FX3 driver and a USB 3 connection. Use the appropriate HF or VHF/UHF input. Separate broadcast gain and TV clock settings are available.
- **RTL-SDR Blog V3, V4 and V4L (Lite)** support is experimental. Feedback on these receivers is especially welcome.

## Sharing code and builds

**If you redistribute a GPL-covered build, you must also make its complete Corresponding Source available to recipients under the GPL.** This applies to original and modified builds. You can use the app and make private changes without publishing your work.

Keep the applicable copyright, licence and warranty notices. Include the GPL, mark and date changes, and preserve recipients’ rights under it. If you distribute a derivative of the GPL-covered program, the covered work as a whole must follow the GPL. Choosing a different open-source licence alone does not meet that requirement. Other components retain their own licence terms.

[Source-sharing checklist and example](help/2026.12.24.1/README.md#sharing-code-and-builds) · [GNU GPL version 3](https://opensource.org/license/gpl-3.0)

## Help, privacy and feedback

[Files and privacy](help/2026.12.24.1/README.md#files-and-privacy) · [Troubleshooting](help/2026.12.24.1/README.md#troubleshooting) · **Help → Feature guides** in the application

For useful feedback, include the receiver model, mode, scan range, run time and any I/Q gaps, queue drops or overload warnings. Avoid sharing your home position, identifying codes or personal recordings.

[Watch the Signal Sniper demo](https://www.youtube.com/watch?v=tAGoWCP5xz0) · [Browse all public releases](https://github.com/chris-spencer1/G8HCB-SDR-Platinum-Public-releases/releases)

73 de G8HCB
