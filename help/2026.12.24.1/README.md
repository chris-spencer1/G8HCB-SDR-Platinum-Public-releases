# G8HCB SDR Platinum user guide

**Windows x64 · Tester preview 2026.12.24.1 · Refreshed build**

[Back to the main page](../../README.md) · [First recording](#multichannel-recording) · [Filter examples](#search-and-playback) · [Troubleshooting](#troubleshooting)

This guide covers the refreshed **2026.12.24.1** installer, including the ten-minute support reminder. If your copy has different controls, check **About** and the download page. Press **Ctrl+F** in your browser to find a menu label or a term such as `has:dtmf`.

## Contents

1. [Getting started](#getting-started) — Install, update and connect a receiver
2. [Receiver setup](#receiver-setup) — Choose the right driver, input and gain profile
3. [Radio and digital voice](#radio-and-digital-voice) — Tune two VFOs, read RDS, hear DMR and D-STAR
4. [Memories and audio](#memories-and-audio) — Scan banks, save audio and use a reception index
5. [Signal Sniper](#signal-sniper) — Search a band, assign receivers and build a channel list
6. [Multichannel recording](#multichannel-recording) — Choose triggers, file types and channel limits
7. [Enhanced NFM classification](#enhanced-nfm-classification) — Log CTCSS, DCS, DTMF and five-tone calls
8. [Search and playback](#search-and-playback) — Filter a session and use the recording graph
9. [Digi Explorer](#digi-explorer) — Discover signals and review stations on the globe
10. [LoRa](#lora) — Monitor mesh networks and locate packets
11. [AIS and APRS](#ais-and-aprs) — Plot ships and amateur radio stations
12. [Aircraft and ADS-B](#aircraft-and-ads-b) — Combine aircraft positions and messages
13. [POCSAG and FLEX](#pocsag-and-flex) — Read numeric, text and fragmented pages
14. [GPS and GNSS](#gps-and-gnss) — Track satellites, interpret fixes and replay I/Q
15. [DAB and television](#dab-and-television) — Scan multiplexes and record TV transport streams
16. [Display and shortcuts](#display-and-shortcuts) — Customise the interface and learn keyboard controls
17. [Files and privacy](#files-and-privacy) — Manage local data and online services
18. [Sharing code and builds](#sharing-code-and-builds) — Check what to provide when redistributing software
19. [Troubleshooting](#troubleshooting) — Diagnose missed calls, audio issues and missing positions

## Getting started

### Choose what to open

| I want to… | Start here |
| --- | --- |
| Listen to a known frequency | **Radio** → select VFO A → enter MHz → **Connect / Tune** |
| Scan a list I already have | **Radio memories / scanner** → select banks → **Start** |
| Find active channels across an unfamiliar band | **File → Custom Mixed Mode Signal Sniper** |
| Review yesterday’s calls without retuning | Open the relevant Sniper → **Recordings → Open saved session** |
| Explore aircraft without a receiver | **File → Decoders → Aircraft → Sample traffic** |
| Read packets, positions or pages | **File → Decoders** → choose the protocol |
| Find broadcast services | Choose **DAB / DAB+**, **TV SD** or **TV HD** |

### Install or update

1. Use Windows 10 or 11 x64. On the [main page](../../README.md) choose the **Windows installer**. The application source archive is for rebuilding the software.
2. To check the download, open PowerShell in the download folder and run the command below. Compare the full SHA-256 hash with the installer line in the published checksums. A changed build can have the same version number.
3. Run the unsigned installer under the Windows account that will use the radio. Choose whether to create a desktop shortcut. Existing memories, map settings and receiver preferences are retained. Install the appropriate receiver driver separately.
4. Connect the antenna to the correct input and attach the SDR. Close other software using it. In **Radio**, choose the receiver, audio output, frequency, mode and bandwidth. Select **Connect / Tune** and raise the volume gently.
5. Start with a known local signal. If the spectrum responds but the speaker is quiet, lower squelch and check the selected VFO and output device. Use **Disconnect** before changing the hardware.

```powershell
Get-FileHash -Algorithm SHA256 .\G8HCB-SDR-Platinum-Setup-2026.12.24.1.exe
```

The app is free. A **Buy Me a Coffee** window appears once per launch after ten minutes. If the main window is minimised or temporarily disabled, the reminder waits. Listening and recording remain available. Choose **Close**, activate the reminder and press **Esc**, or click **×**. The QR code and donation link stay in **About**. Support helps G8HCB test receivers and develop features.

## Receiver setup

**File → Gain Controls** or **Ctrl+G** opens the receiver tabs. Select the physical device and the profile for the task. Check the Radio profile for Snipers and radio decoders. Broadcast modes can use different gain settings, so an adjustment made while listening to DAB may leave Radio unchanged.

| Receiver | Setup and controls |
| --- | --- |
| SDRplay RSP1A | Install SDRplay API/runtime 3.15. Use the RF/LNA state and IF gain reduction separately. RF state 0 is maximum RF gain. Higher reduction means less gain. AGC adjusts the IF stage. Select speed and target, check the live reduction and watch for overloads. |
| Nooelec NESDR SMArt v5 | Use WinUSB and its own receiver entry. Select fixed tuner gain or **Auto gain**. Radio, DAB and ADS-B retain separate settings. The current driver path does not support TV. |
| RX-888 and MkII | Use the Cypress FX3 driver and a USB 3 SuperSpeed port. Connect HF below 32 MHz and the VHF/UHF socket from 32 MHz. Check the selected workspace’s ADC clock and filtering. Compatible firmware can load into volatile memory. TV reception has been demonstrated on MkII under suitable conditions. |
| RTL-SDR Blog V3, V4 and V4L (Lite) | Experimental WinUSB support for Radio, DAB/DAB+ and ADS-B. Choose the matching model. V3 uses Q-branch direct sampling below 28.8 MHz, where tuner gain is unavailable. V4 and V4L use their internal HF upconverter. Live reception on these models still needs confirmation. |

### Set gain and squelch

1. Tune a quiet part of the band and a known station. Increase gain until the station is clear. Back off if overload indicators appear, the whole noise floor rises sharply or spurious peaks multiply.
2. On RSP1A, test the MW/FM and DAB reject filters where strong broadcasts cause interference. DAB rejection is disabled in the DAB workspace. Some settings, including calibration and antenna power, take effect at connection.
3. Set squelch just above normal background noise. A threshold too high can clip quiet openings. One too low can keep channels occupied with noise. Repeat for each assigned receiver.
4. Leave bias tee power off unless the connected active antenna or preamplifier is designed for that supply. The GPS/GNSS control is separate and resets when reception stops or the receiver changes.

A physical tuner can cover one tuned span at a time. Two VFOs inside that span can share it. Independent links or widely separated bands usually need separate receivers. Check for a recording before lending a receiver to another window.

## Radio and digital voice

### Tune and compare signals

- **Alt+A** and **Alt+B** select a VFO and focus its frequency box. Type MHz and press **Enter**, turn the knob, or click the spectrum or waterfall. Each VFO has its own receive bandwidth, squelch and analogue noise reduction. VFO B can be muted.
- Moving beyond the current capture can retune the receiver. The other VFO retains its frequency and may report **outside capture**. Bring both frequencies inside the same span to hear both.
- Use **AM**, **USB**, **LSB**, **NFM** or **WFM** for analogue reception. The centre of the capture may move slightly to avoid a receiver spike on NFM or digital voice. The displayed VFO stays on the requested frequency.
- **Remove CTCSS tones** reduces the audible low tone. To identify and log the tone, use [Enhanced NFM classification](#enhanced-nfm-classification) in a Sniper.
- For FM broadcasts select **WFM** with 150 or 200 kHz bandwidth for RDS. The ticker displays programme information and RadioText. Hover or focus to pause, click or press **Space** to pin the pause, use the arrow keys to read along and **Home** to return to the start.

### Adjust noise reduction

Try **Log-MMSE** for speech with hiss, **Wiener** for general listening or **Neural Speech** for local RNNoise-assisted processing. Start at 35–50% and compare at similar volume. Lower the level if consonants disappear. **Off** or zero restores unprocessed listening. Each VFO remembers its method and strength. WAV audio includes the reduction. Spectrum, RDS and Digi Explorer use their own signal paths. Digital voice and digital broadcast audio bypass these controls.

### Receive digital voice

| Mode | Listen for | What the display means |
| --- | --- | --- |
| DMR | Conventional 12.5 kHz channels. Timeslot 1 plays left and timeslot 2 right. | Look for colour code, radio ID, talkgroup or destination, and call type. Data bursts can show activity without speech. Encrypted calls may be identified. |
| D-STAR | Experimental digital voice. Start with 12.5 kHz bandwidth. Audio plays through both speakers. | Read the caller, destination and repeater routing when transmitted and decoded. |

In **Radio**, one digital voice frequency is decoded at a time across the two VFOs. Tune to the nominal transmit frequency or repeater output. Digital AFC can correct up to 1.5 kHz. The status bar shows the correction.

A verified DMR embedded position or D-STAR D-PRS GPS-A report opens a position card for 15 seconds. It can show coordinates, Maidenhead locator, time and sender. **GPS** holds up to ten recent reporting stations for the session. **Refresh** updates the list and **Clear history** empties it. Opening a position in Google Maps sends it to an external service.

## Memories and audio

1. Open **Radio memories / scanner**. Save a new entry or update a selected one. Give it a meaningful name and bank. Recall to A or B. Renaming an entire bank changes all its entries.
2. Select **All included memories**, **Current directory results** or **Selected banks**. Ctrl-click to select multiple banks. Choose which VFO scans. The other VFO is silent while scanning. **Stop** restores both.
3. Set **Quiet dwell** for the time on a quiet entry, **Signal hold** for activity and **Resume delay** for a possible reply. Use **Pause**, **Hold**, **Skip** or **Temp lockout** to control the scan. Digital voice memories wait for decoded speech.
4. Use **STORE** for a file copy and **RECALL** to load a list. Radio, DAB and TV memories use CSV. Preserve Radio IDs when editing existing rows, use comma-separated UTF-8 and close the app before editing its working file. Keep a backup. Conversion from earlier JSON retains the original as `stations.json.pre-csv-backup`.

### Record one listening path

**Record audio** and **Record scanner audio** use the same recorder. Pick a folder and filename. Choose continuous audio or received signals only. The latter can retain 1 second, 0.5 seconds or no gap between receptions. The scanner follows channel changes in a single recording. Set an elapsed-time limit if required.

- WAV uses 48 kHz stereo and splits automatically at the file size limit. MP3 offers 192, 128 or 64 kb/s stereo.
- **Store reception index** saves a CSV with UTC time, channel name, frequency and the position in the saved audio after trimming. Split WAV parts each have an index.
- Closing the recorder window leaves recording active. Reopen it to stop recording while listening continues.
- Choose **Playback → Open recording**. The matching CSV loads automatically, or choose **Load CSV**. Click a row to seek. Double-click or press **Enter** to play from that row. Playback works without a receiver.

## Signal Sniper

Open **File** and select a Sniper. The memory scanner visits saved frequencies. A Sniper examines the energy across the current receiver window using an FFT, then tests promising channels for the selected modes.

| Sniper | Frequency plan | Use |
| --- | --- | --- |
| Air Band | 118–137 MHz, 8.33 or 25 kHz | AM voice. An 8.33 kHz channel label can differ from its carrier. For example, channel 120.005 uses 120.000000 MHz RF. Enter the RF value in frequency lists. |
| 2M NFM and 70CM NFM | 144–146 MHz or 430–440 MHz, 12.5 kHz spacing | Analogue narrow FM voice, with optional tone classification. |
| 2M DIGI and 70CM DIGI | Same UK amateur plans | DMR and D-STAR digital voice. |
| Custom Mixed Mode | User-defined start and end in MHz, step in kHz | Combine AM, NFM, DMR and D-STAR. The grid starts at **Start MHz**. |

### Run a first scan

1. Choose your receiver. **Fixed window** keeps a single capture block tuned. **Sector sweep** cycles across overlapping blocks to cover a wider range. For continuous coverage of a specific frequency, keep that frequency in a fixed window.
2. Use **Full band** to clear the include selection or narrow the range with the handles. **Include RF MHz** takes frequencies and ranges separated by commas. **Block RF MHz** takes precedence. Check this list if a station never appears.
3. Set squelch per receiver. Choose AM or NFM speech checks if you want to reduce stops on tones or data. For NFM signalling, select **Enhanced NFM classification** before **Listen**.
4. Click **Listen**. A white label marks a candidate, green identifies the channel supplying audio, red gives a rejection reason or ignored status and grey shows the previous block. A recording is marked with a red dot.
5. **Hold channel** stays on the selected peak. **Resume auto** continues scanning. **Skip current** moves on and allows a later visit. **Ignore current** excludes that RF frequency for this run. An automatic rejection can clear when a later burst qualifies.
6. **Store** saves the range, exclusions and listening settings in one of five slots per Sniper. Check the block list because skipped and ignored channels can be saved too. **Recall** a slot before listening and re-enable enhanced classification when needed.

### Set timing

| Control | Effect |
| --- | --- |
| Hang | Bridges a brief fade while a carrier is locked. |
| Reply wait | Allows up to 30 seconds for a reply after hang. Set zero to move on. A qualified reply restarts signal dwell. |
| Until carrier drops / timed dwell | Stay with a carrier or set a listening interval from 1 to 120 seconds. |
| Sector time | Sets time looking for activity in a quiet block. |
| Session Log Qualify Time | Defaults to 3 seconds. Use zero to list every lock or 1–60 seconds to concentrate on longer locks. This affects the lock list. |
| Recording tail | Keeps a saved clip open briefly after activity ends. This setting is independent of speaker dwell and reply wait. |

### Assign multiple receivers

In **Custom Mixed Mode → Assign Receiver(s)** choose **Refresh**. Add one row per physical SDR with start, end and squelch. Each assignment must fit the usable fixed span. The current assignment limits are 2.10 MHz for a Nooelec and 7.50 MHz for RSP1A or RX-888. Adjacent blocks may share an endpoint, which belongs to the upper block.

Use **Only these MHz** to narrow an individual receiver. A frequency must satisfy both that field and the main include list when both are populated. The global block list still applies. Choose **Update selected → Apply → Listen**. Remove all assignments to return to one receiver.

Each block can play one live call. Select a block with the mouse or the up/down keys on the FFT to target Hold, Skip, Ignore and Session Log. A volume of zero silences that receiver while its scan and recordings continue. The receivers share one recording limit.

### Build memories from a survey

Run several passes with **Session Log Qualify Time** at zero. Open **Session Log → Distinct Frequencies** for one row per frequency and mode, last heard time and count. Return to **All Locks** for individual calls. Click headings to sort and drag them to rearrange. Green entries already have memories. Red entries are ignored. **Hide ignored** changes the view.

Check the digital columns for DMR colour code, timeslot, radio ID, group or destination and call type. D-STAR rows can include caller, destination and repeater route. A matched position report can add coordinates. Filter by ID or callsign and choose **Add to memories** for channels worth revisiting.

**Export CSV** can run while scanning. It includes qualifying locks and marked ignored rows. **Stop** leaves the log open. Export results you want to keep before starting a new Listen session or closing the Sniper. Use the separate **Signalling** view for detections without a voice lock.

## Multichannel recording

1. Start **Listen** and open **Recordings** from the Sniper or Session Log. Select **Save folder**. All six Snipers share this root. Each creates its own subfolder and UTC-named session directory.
2. Choose MP3, WAV, VITA 49.2 I/Q, or audio plus I/Q. I/Q holds the radio samples for later inspection and can consume far more disk space than audio. Review the storage estimate before a long run.
3. Set **Max channels** from **1 to 32**. New profiles start at 24. The count is simultaneous RF frequencies across all assigned receivers. Both DMR timeslots share one slot and can produce separate audio clips. A limit of 32 does not guarantee every signal will qualify or that a particular PC can sustain the load.
4. Choose the trigger and a recording tail of Auto, 0.5, 1 or 2 seconds. Select **Start recording**, watch the live and peak counts, and check gaps, overloads and queued channels. Closing the Recordings window leaves capture running. **Stop recording** finalises files and leaves monitoring on.

### Choose what to keep

| Goal | Settings and trade-offs |
| --- | --- |
| Listen back to speech | Choose MP3 or WAV. Sniper MP3 is 64 kb/s, approximately 29 MB per recorded channel-hour. At 32 continuously busy frequencies that is about 0.92 GB per hour before extra files and any second timeslot audio. |
| Prefer playable digital calls | Enable **Require decoded digital audio** before recording. DMR and D-STAR must yield voice samples before using a slot. This also selects **Matching calls** for I/Q. Uncheck to restore the previous I/Q trigger. |
| Keep evidence even when decoding fails | Choose I/Q or audio plus I/Q and **Any carrier above squelch**. Leave the decoded-digital-audio requirement clear. Some entries may contain only I/Q. |
| Reduce common remote-control bursts | Use the recording exclusion for 433.875–433.950 MHz only if you can afford to exclude that entire range. |

### Understand the opening and end of a call

While recording is armed, each receiver retains three seconds of recent tuned RF. Pending channels can retain up to two seconds more. A late qualification can therefore include early audio and DTMF. This recovery works with enhanced classification on or off. With carrier I/Q and audio enabled, the writer can also reconstruct late AM or NFM opening audio from the saved samples as a clip closes. This does not rerun tone analysis.

When slots are full, active recordings keep their slots. The receiver can hold up to eight completed calls while waiting. In Custom Mixed Mode, select a peak and use **Prioritise peak** to request the next free slot. Other eligible calls normally go oldest first, with signal-to-noise ratio breaking ties. A sector sweep holds the current sector through active recordings.

| Entry | Interpretation |
| --- | --- |
| **Recovered** | A waiting call was saved. A wait time measures how long it queued. It does not measure missing speech. Check the clip’s coverage. |
| **Partial** | Some RF, audio or analysis may be missing. Read the reason and timings. An RF interval may include quiet pauses. |
| **Missed** | A call could not be saved. Check queue pressure, stop time, retunes and receiver gaps. |
| **I/Q only** | RF samples were saved. The graph requires playable audio. |
| No audio and no file | Enable the no-audio log option to review these entries. A carrier can carry data or fail voice qualification. |

No buffer can recreate a signal outside the tuned span, before arming, during a sample gap or after its history has expired. A short tone without speech can appear in the signalling log without an MP3.

## Enhanced NFM classification

Select **2M NFM**, **70CM NFM** or **Custom Mixed Mode** with **NFM** enabled. Tick **Enhanced NFM classification** before **Listen**. Recheck it after **Stop** or **Recall**. This setting adds NFM analysis and event logging. It does not change the speaker, recording trigger, tail or RF history.

| Signal | What it can tell you | Check before interpreting |
| --- | --- | --- |
| CTCSS | Continuous low-frequency tone, recorded in Hz. Useful for separating users of the same RF channel. | Several users can share the same tone. |
| DCS | Digital coded squelch code and polarity. | Equivalent normal and inverted labels can describe the same waveform. Inspect aliases. |
| DTMF | Sequences of paired keypad tones, which can occur at the start of a call. | Speech, music or noise can produce a false detection. Digits may be private. |
| ZVEI-1 and ZVEI-2 | Five-tone selective calling with variant information where the sequence distinguishes it. | Some symbols are shared. The decoder can retain a ZVEI call with an unknown variant. |
| CCIR-1 and CCIR-2 | Two timing variants of a five-tone selective calling system. | Check duration, raw symbols and the family before inferring a particular use. |
| EEA | Another five-tone selective calling family. | A sequence can represent a destination, source or status according to the network. |

In five-tone results, **E** can repeat the preceding symbol. The raw sequence `12E34` can therefore correspond to `12234`. A tone code by itself cannot identify a person.

1. Open **Session Log → Signalling** for individual events, including short transmissions without a lock. Check time, frequency and receiver. **Active** counts frequencies being analysed. **Events** counts observations. **Gaps** flags interruptions.
2. While listening without recording, explicitly export CSV to preserve the results. During a recording, inspect **Recordings → Signalling** for saved observations and the clip list for associated audio.
3. Hover over a graph bar before playback to check the values, their offsets from clip start, duration and uncertainty. Use **Shift + mouse wheel** for longer lists. Older sessions retain the data originally captured.
4. On a busy band, set squelch separately on every receiver and watch CPU, disk use and gap counters. Confirm important detections by reviewing the audio and available RF evidence.

## Search and playback

**Open saved session** reads a session directory, including earlier formats. Keep its metadata and audio together. Use **Detected** to choose a family, value, coverage state, receiver or frequency from the current session. Select a condition again to remove it. Clearing detection conditions retains unrelated search terms.

Spaces require all conditions on the same clip. A vertical bar offers alternatives. Multiple values selected in a single field are alternatives. Use an event view to search observations that have no playable clip.

### Example searches

```text
has:signalling
has:ctcss
ctcss:88.5|103.5
dcs:023I
has:dtmf|dcs
sdr:2 has:dtmf has:ctcss
freq:453.15 ctcss:88.5 dtmf:011#
has:5tone
5tone:12234
raw:12E34
zvei:12345
zvei1:A2234
zvei2:C2234
has:unknown
sdr:1 freq:430.325 has:ccir|eea
ccir1:12234
ccir2:22222
eea:01234
id:213 tg:255
"Harbour AM"
```

- **Which receiver heard a code?** Start with `has:dtmf`. Read the receiver, UTC and frequency, then add `sdr:2` or `freq:453.15`. In **Signalling**, one row represents one detection. On the graph a bar represents a playable clip.
- **Which variant was confirmed?** Use `has:zvei1`, `has:zvei2`, `has:ccir1` or `has:ccir2`. For a broader search use `has:zvei`, `has:ccir` or `has:eea`. `has:unknown` finds shared ZVEI sequences without a confirmed variant.
- **Was it checked?** `has:enhanced` finds enhanced clips. `has:none` means analysis completed without a detection. Check `has:partial` and `has:unavailable` separately. `has:standard` covers ordinary or older NFM recordings.
- **How strong was it?** The **Peak dBFS** filter offers inclusive **Above**, **Below** and **Between** limits. Use **All** for earlier clips without measurements. The median describes the typical level and the peak is the highest. Both depend on receiver and gain.

### Work with the graph

1. Filter **Recordings** and select **Use Recordings filter** in **Graph**. A clip can show its saved memory name. Add a memory for a channel you want to monitor again.
2. Drag across time to zoom or use **Time zoom** and the bottom scrollbar. **Follow latest** keeps the newest interval in view. Starting from the full session, it shows the last 15 minutes. **Show peak** jumps to the busiest overlap among displayed audio frequencies.
3. Choose mode colours or median RSSI. Blue indicates a weaker signal and red a stronger one in the RSSI view. Hover to inspect details. Click a bar to play. In the list, **Play** continues through visible clips in order. The seek position is shown in UTC.
4. **Pause graph** freezes display updates while recording continues. Playback has separate pause and stop controls. **Reset view** clears the linked search and strength filter, returns to the full session and restores mode colours.

## Digi Explorer

Start reception in **Radio**, then open **Digi Explorer**. This is a receive-only tool. Results for weak signals and crowded bands remain experimental.

1. In **Preset view**, choose a supported preset and select **Start decoding**. Use **Monitor nearby FT8 / FT4** where available. **Band Explorer** searches the captured window and gives individual signals their own tickers.
2. Look for FT8, FT4, WSPR, BPSK31, CW, RTTY and APRS. A peak alone does not confirm the mode. Check the decoded text and time. Accurate PC time matters for timed modes.
3. **Signals / tickers** follows individual frequencies. **Full text** expands the transcript. **Received history** lets you review earlier messages. On **Globe**, rotate and zoom, filter by mode or DXCC entity, and use the station and path browser to separate crowded locations.
4. Use **Save session as** to retain the complete CSV. **Open session** loads a saved session for review. **Live session** returns to current traffic. A view filter leaves other records available. Check the session paths before deciding whether to keep or discard data on exit.
5. **Edit DXCC file in Notepad**, **Reload DXCC file** and **DXCC help / update instructions** manage the local `dxcc.csv` lookup. Existing edits survive upgrades. Entity information and inferred map positions depend on the available callsign or locator data.

## LoRa

Choose **File → Decoders → LoRa**, select a receiver and regional plan, then **Listen**. In the UK plan, a single receiver visits 868, 433 and 439.9125 MHz windows. **Hold** stays on the current window and **Resume** restarts cycling. With two receivers, the first can remain on 868 MHz while the second cycles through the other windows. Choose **439.9125 MHz only** for continuous LoRa APRS and MeshCom listening.

| Network | Map marker | What to inspect |
| --- | --- | --- |
| Meshtastic | Circle | Node labels and decoded position packets |
| MeshCore | Diamond | Packet details and usable location reports |
| LoRa APRS | Square | Station and beacon fields carried over LoRa |
| LoRaWAN | Upward triangle | Readable payloads. GPS positions require a supported codec and appropriate session keys. |
| MeshCom | Downward triangle | Station and position reports |

- Choose a system in the packet list. In the legend, untick a system to hide its positions. Click a marker to read its packet or select a packet with a position and choose **Locate**. **Fit positions** frames visible points. Hover for full node names. **Keep positions** controls expiry.
- For custom channels, hover over the profile field for the expected format. Discovery checks your grid at spreading factors 7–12 with the selected bandwidth and sync word. Slot 0 uses the Meshtastic preset slot. Dwell sets the time per tuning window.
- **Unknown LoRa** can contain recovered bytes in an unrecognised format. Inspect the checksum, authentication and readability separately. A valid radio checksum alone does not establish the sender’s identity.
- Receiver missing samples, decoder queue drops and driver resets have separate counters. If a regular beacon disappears, hold its window and compare those counters. A receiver can miss packets while tuned elsewhere.

## AIS and APRS

### Track vessels with AIS

Open **File → Decoders → AIS (Marine positioning)**. Select a receiver and **Listen**. The default preset covers AIS 1 at 161.975 MHz and AIS 2 at 162.025 MHz together on a single receiver. You can select one channel instead.

Pan and zoom the offline map. Each marker represents the latest retained valid position for an MMSI. Select it to inspect the report. The log shows channel and message type. Select a row to inspect decoded fields or copy the raw payload. Look for course, speed, vessel name and destination when supplied. Position and voyage details arrive in different messages, so a new marker can show only an MMSI. These reports reflect local reception and may be incomplete or stale.

### Read amateur packet reports

Open **File → Decoders → APRS**. Select the regional preset or type MHz and choose **Listen**. UK/Europe defaults to 144.800 MHz. Other presets cover North America, Argentina, Australia, New Zealand, Japan and Brazil. Use the local channel for your network.

**Fit stations** frames the latest usable positions. Select a pin or row to see callsign, SSID, device where recognised, beacon time, reception time and a plain-language interpretation. Selecting a pin stops automatic scrolling. The path describes requested or used relays. **Raw packet** preserves decoded fields and comments. Weather, status or text messages can appear without a map marker. For packets carried over LoRa, use the LoRa window.

## Aircraft and ADS-B

### Watch continuous 1090 MHz traffic

In the main **ADS-B** workspace, connect a suitable receiver and antenna. Sort by **Last heard**, **NM home** or another table heading. Click again to reverse direction. Set a home location only if wanted for centring and distance calculations. Drag to pan and use the wheel to zoom.

Select an aircraft for its details and received trail. The table removes aircraft after 120 seconds without a valid message. A map position expires after 30 seconds without a fresh fix. Trails can retain ten minutes of received history. Gaps in coverage are possible. The built-in coastline works offline. Street tiles and identity lookups use online services.

### Combine aircraft data links

Open **File → Decoders → Aircraft**. Use **Sample traffic** to practise. For live reception assign a receiver and choose **Listen** for each link. Different receivers can operate simultaneously. The main ADS-B workspace can also feed the Aircraft globe.

| Link | Tuning and information |
| --- | --- |
| VDL Mode 2 | Select one or all twelve listed channels from 136.700 to 136.975 MHz. Inspect operational data and any position messages. |
| VHF ACARS | Monitor 131.525, 131.725 and 131.825 MHz. Look for operational messages, weather and flight progress. |
| ADS-B | 1090 MHz. Look for altitude, ground track, speed and received positions. |
| HFDL | Experimental HF reception. Requires an HF antenna and a separate `dumphfdl` installation under WSL. Use a regional band preset or enter channels in MHz within a 1.2 MHz span. |

For HFDL the default WSL distribution is `Ubuntu-22.04`. To override it, create `aircraft-hfdl.conf` beside the executable. Put the distribution on line one and the absolute Linux path to the decoder on line two. Check the selected bands and propagation if the log remains quiet.

Select **Summary**, **Original message** or **Raw decode**. Disable **Auto-scroll** to keep a row selected. Rotate the globe by dragging. Click a plane to filter traffic and double-click a position report to centre it. Solid ADS-B trails represent continuous observations. Dashes join nearby snapshots. A dotted two-minute projection is an estimate from recent speed and track. Text messages without positions remain in the list.

**One Nooelec on VHF and ADS-B** — assign it to a VHF link and ADS-B, start VHF, then choose **Check ADS-B now**. The receiver listens on 1090 MHz for four seconds before returning. **Every 30 s** repeats the check. VHF messages can be lost during that interval. Snapshots show their age and expire after up to five minutes.

## POCSAG and FLEX

Use **File → Decoders → POCSAG / FLEX** for signals you are authorised to receive. Choose the 153 MHz pair (153.0250 and 153.3500 MHz), a single preset or one to four custom channels within a 1.2 MHz span. Separate MHz entries with commas or spaces and press **Listen**. Both protocols are checked. Read the **Protocol** column.

- **POCSAG** detects 512, 1200 and 2400 bit/s. Check the pager address (RIC), function, rate and corrected-bit count. A numeric page, readable text, tone-only call and uninterpreted data have different meanings. Inspect raw hex where available.
- **FLEX** follows 1600, 3200 and 6400 bit/s modes. Look for capcode, cycle, frame and phase. The decoder can assemble ordered alphanumeric fragments. Missing fragments can leave only part of a message.
- Turn off **Auto-scroll** to inspect an earlier row. Closing the window releases the receiver and clears the in-memory history. Treat message content and addresses as private.

## GPS and GNSS

1. Open **File → Decoders → GPS / GNSS**. Choose a supported receiver and suitable antenna with a clear sky view. Check the gain preset and antenna power choice. Keep the antenna stationary while acquiring.
2. Select **Fast lock** for GPS L1 priority or the multi-system L1 search for GPS, Galileo, BeiDou, QZSS, SBAS and NavIC. Which signals are visible depends on region and hardware. Start reception and allow time to acquire navigation data.
3. **Expand data** shows the systems in use. Select a satellite to inspect message pages, orbit information, tracking history and signal quality. **In fix** identifies contributors to the solution. **Aided** means timing benefited from other satellites.
4. In the sky view, the edge is the horizon, overhead is the centre and north is up. Higher C/N₀ indicates a stronger signal. Compare **Live now**, **All seen** and session statistics. A predicted satellite, a pilot lock or a single strong track does not establish a receiver position.
5. Centre the map on a valid solution. Position time is GPS time and altitude is relative to the reference ellipsoid. Check measurement quality and satellite geometry before relying on a fix. Optional approximate coordinates can assist acquisition with saved orbits. Clear both fields to return to automatic aiding.

### Other signals and recorded I/Q

GLONASS G1/G2 uses a separate tuning. Choose a channel or **All channels** from −7 to +6. RSP1A and RX-888 can search the group at 10 MS/s. Narrower RTL receivers step through channel pairs. Wider L1 and lower-band choices, including L5, E5a and B2a, depend on hardware and sample rate.

To replay a suitable capture, enter its original centre frequency in MHz and sample rate in millions of complex samples per second. Open interleaved `.cu8` or `.cs8`, or supported GPS L1 C/A `.cs16` recordings at 2.048 or 6.144 MS/s. Only signals inside the recorded bandwidth can be examined. Stopping live reception or replay leaves recent measurements visible.

## DAB and television

### Digital radio

Choose **DAB / DAB+** and **Scan full UK band** to search Band III blocks with the saved DAB gain profile. Sort by station, ensemble or frequency. Double-click a service or select it and choose **Play selected**. Inspect ensemble, service, audio and programme information below the spectrum. If several services disappear together, check reception of their shared multiplex.

### Terrestrial television

Use a suitable UHF TV aerial with RSP1A or supported RX-888 hardware. Choose **TV SD** for DVB-T or **TV HD** for DVB-T2. Select a multiplex frequency, connect and choose a discovered channel. TV SD includes a UK UHF scan. Each TV mode can use its own gain profile.

**Stream details** shows codecs, PIDs and reception information. **Record TV transport** saves the received transport stream. Use full screen to enlarge the picture while retaining its proportions and press **Esc** to return. If the picture freezes or breaks up, check signal quality and overloads. DVB-T2 reception is particularly sensitive to conditions.

## Display and shortcuts

Click the spectrum or waterfall to tune the selected VFO. Drag horizontally to pan. Wheel over the point of interest or use **+ / −** for linked zoom from 1× to 16×. The arrows move half a view. **Centre A** follows VFO A at the current zoom without changing either frequency. **Full** restores the complete capture. Waterfall history stays aligned with frequency.

**Floor** sets the bottom of the relative display grid between −160 and −60 and changes waterfall brightness. **Damping** changes how quickly the trace falls after a peak. These are display settings. Use **Gain Controls** to change the receiver.

In **File → UI Settings**, preview **Colours**, **Display**, **Interface** and **VFOs**. Choose among 23 presets, copy a theme, edit swatches and adjust digit size, brightness, glow, trace width, grid, passband opacity and fonts. Switch hover help on or off under **Interface**. Import and export JSON themes. Reset a delivered theme or use **Reset All** to restore supplied themes and fonts while preserving custom themes. **Save** keeps the preview. Cancelling or closing restores the previous settings.

| Key | Action |
| --- | --- |
| **Ctrl+1** through **Ctrl+5** | Select a main workspace in display order |
| **Ctrl+G** | Gain controls |
| **Alt+A** or **Alt+B** | Select the VFO and edit its frequency |
| **F11** / **Esc** | Toggle full screen / leave full screen |
| **Shift + mouse wheel** | Page through a long list of signalling details on a graph card |
| **Esc** in the support window | Dismiss the reminder for this launch |

## Files and privacy

- User settings and memories live under `%LOCALAPPDATA%\G8HCB\SDR Platinum`. Existing settings can restore a previously entered home position after an update. Back up wanted files before changing installations or editing CSV data.
- Keep Sniper session folders intact. The graph, metadata, audio and I/Q belong together. Copy the entire folder when moving a session. A listening-only session needs an explicit CSV export if you want a permanent log.
- Review exports, screenshots and filenames before sharing. They can contain received speech, DTMF digits, pager text, identifiers, channel names, station locations, timestamps and your own map centre.
- Offline coastlines use bundled geography. OpenStreetMap street tiles require a connection for uncached areas. HexDB identity lookups use the aircraft identifier and successful results can be cached for seven days. Opening ADS-B Exchange, Google Maps or Buy Me a Coffee visits an external site. Local receiver operation can continue without these sites.
- Receiver drivers are installed separately. Uninstall keeps user data by default. Read the data-removal choice carefully and back up material you want to retain.
- **Help → Feature guides** opens the built-in reference. **About → Licences** contains notices and credits. The matching source ZIP includes build instructions, dependency records and licence information.

## Sharing code and builds

**If you redistribute a GPL-covered build, you must also make its complete Corresponding Source available to recipients under the GPL.** This applies to original and modified builds. You can use the app and make private changes without publishing your work.

### What to include when you share

| What you share | What to do |
| --- | --- |
| Copies of GPL-covered source code | Include the GPL text and keep the copyright, licence, attribution and warranty notices that apply to the files. |
| A modified version of the GPL-covered program | Clearly identify your changes and their dates. License the covered work as a whole under the applicable GPL terms. Recipients must remain free to use, study, modify and redistribute it. |
| An EXE, installer or other binary containing GPL-covered code | Follow a distribution method in section 6 of the GPL. For downloads, give recipients equivalent access to the complete source for that exact build at no extra charge. A direct link beside the binary is the simplest way. |

### What counts as Corresponding Source

Supply the form developers would edit, including your modifications, the required library sources, interface files and scripts needed to build, install, run and modify the program. The GPL defines exceptions for system libraries and some generally available tools. Include build instructions so recipients can use the files.

For example, if you change the Sniper recording filters and share a new installer, put the source for **your changed build** alongside it. A link to the original release alone leaves out your changes. Keep the version and file hashes together so users can identify the correct pair.

If you reuse GPL-covered code in another program, the GPL applies to the whole distributed work when it forms a derivative work. Independent programs distributed alongside it retain their own licences. Each third-party component keeps its applicable terms. Check the notices for the files you use.

Read the [GNU General Public License version 3](https://opensource.org/license/gpl-3.0), especially sections 1, 2, 4, 5, 6 and 10. The source package includes `COPYING` and `release/THIRD-PARTY-NOTICES.md`. This guide summarises the terms and adds no new conditions.

## Troubleshooting

| Symptom | What to check first |
| --- | --- |
| Receiver missing or busy | Confirm the model, runtime, USB port and antenna input. Stop any other workspace or program using that tuner. Refresh assignments and reconnect. |
| Strong peak but no sound | Check output, volume, VFO mute, capture span, bandwidth and squelch. A carrier can be data or tones. Check the rejection label and try analogue Hold where appropriate. |
| Sniper misses a frequency | Check the grid start, RF carrier versus channel label, include lists, blocks and recalled exclusions. Use a fixed window to remove sweep gaps. |
| Clips start late | Arm recording before activity. Check gaps, queue pressure, **Partial** and **Recovered**. Try audio plus carrier I/Q for late analogue qualification. An interval outside retained history cannot be recovered. |
| Signalling appears without MP3 | A short tone can be detected before speech qualification. Look in **Signalling** and review the trigger and no-audio entries. |
| A filter shows nothing | Clear the strength filter and search terms. Check `has:enhanced`, then `has:partial`, `has:unavailable` and `has:standard`. Enable **Use Recordings filter** to synchronise the graph. |
| Repeated DMR bursts without speech | Check conventional channel frequency, colour code and slot activity. Data and encrypted calls may have no playable voice. |
| Recording cannot keep up | Inspect receiver gaps, DSP input drops, audio drops, decoder deferrals and disk space. Narrow the monitored range, reduce channel count or disable unneeded I/Q capture. Make a short trial and check the actual saved files. |
| Log rows without map markers | Confirm the message carries a valid position and the system is visible. Check expiry, map extent and whether a later identification report has arrived. |
| Satellite tracks but no fix | Check antenna placement and power, time, usable ranges, navigation data and geometry. A predicted orbit is insufficient. |
| No DAB or TV services | Check aerial and multiplex, run a scan, then adjust that workspace’s gain and examine errors. Verify hardware support. |

For a useful issue report, include **2026.12.24.1**, receiver model, workspace, mode, frequency or range, gain profile, squelch, recording format, run time and relevant counter changes. Describe expected and observed results. Redact private information before sharing.

[Contents](#contents) · [Main page](../../README.md)

73 de G8HCB
