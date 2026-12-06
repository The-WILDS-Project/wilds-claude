---
name: WILDS Project Context
description: This workspace is for WILDS — Weizmann Institute Lowell Discovery Spectrograph — built on top of the Archon actor framework
type: project
originSessionId: 53fd8017-61d6-4f21-b337-bd5f7dcf3631
---
This project is named **WILDS** (Weizmann Institute Lowell Discovery Spectrograph).

The codebase is the `archon` Python actor framework (originally from SDSS), being used/adapted as the controller software for the WILDS spectrograph instrument. It is intended to replace the DeVeny spectrograph at LDT.

**Hardware:**
- Detector: STA4850 — 4080×4080 pixels, 15 µm pixel size, full-frame CCD
- Controller: STA Archon CCD controller
- Telescope: Lowell Discovery Telescope (LDT), 4.3m, Anderson Mesa, AZ

**Software base:** `sdss-archon` Python actor library (https://github.com/sdss/archon), editable install via `pip install -e .`
**NOTE:** The sdss-archon SDK will likely be replaced by an SDK provided directly by STA. Design the ScienceCamera interface to be SDK-agnostic where possible.

**Key dependencies:** `sdss-clu` ≥2.5.3 (AMQP/RabbitMQ actor framework), `numpy` ≥2.0, `astropy` ≥6.0

**Why:** New instrument project at Weizmann Institute, deployed at Lowell Discovery Telescope. The Archon library handles communication with STA Archon CCD controllers.

**How to apply:** When discussing the project, refer to it as WILDS. Suggestions and changes should be framed in the context of a spectrograph instrument control system integrating with LDT infrastructure. The archon codebase is being adapted (not used generically) for the WILDS Archon controller component. The ScienceCamera singleton should be designed to be SDK-agnostic in anticipation of switching to the STA-provided SDK.

---

## LDT Infrastructure

- **Message broker:** Apache ActiveMQ Classic 5.x at telescope site
  - STOMP on port 61613 (use this from Python)
  - AMQP on 5672, OpenWire on 61616
  - Auth not currently required
- **Python stack:** `stomp.py` ≥4.1.21, `xmltodict`, `xmlschema`, `ligmos` (https://github.com/LowellObservatory/ligmos)
- **XML serialization:** `pydantic-xml` v2.19+

### Broker Hosts
- **Hostnames on the VPN:** Lowell IT requires internal machines to be addressed as `<host>.lowell.local`, not `.lowell.edu` (they have no external IPs) — per Tim, 2026-04-28. E.g. the TCS-simulator VNC host is `nysa.lowell.local` (VNC password: ask Tim; not recorded here)
- **Real LDT broker (Anderson Mesa):** hostname `joe`, STOMP port 61613 (no auth required)
- **Test broker (Mars Hill):** `tanagra.lowell.edu`, port 61616 (OpenWire) — use STOMP port 61613 for Python
  - Admin UI: http://tanagra.lowell.edu:8161/admin/topics.jsp (admin/admin)
  - Has **MCB (Message Conversion Bridge)** — intermediary between Shared Variable Engine and broker; has UI to select which topics are bridged and in which direction
  - Has **MCU simulator** — simulates the mount; TCS will not start without it
  - Simulator startup order: (1) Start MCB, (2) Start MCU simulator, (3) Start TCS
  - `tcs.loisTelemetry` is **NOT** published by the simulator — it comes from JOE only; not available in simulator sessions
  - Individual `TCSLowLevelStatusSV.*` topics only appear once MCB is running
  - STOMP on port 61613 confirmed working with stomp.py; `reconnect_attempts_max` must be **1** (not 0 — 0 means don't connect at all in stomp.py)
- **Test broker (WebRat):** `lo-webrat.lowell.edu` / `webrat.lowell.edu` (IP: 10.10.130.155)
  - Ubuntu 20.04 VM; login: `dlytle` + Lowell password
  - Runs Apache ActiveMQ **Artemis** (NOT Classic 5.x) in `/opt/artemis`; broker instance `test-broker` in `/var/lib`; credentials `admin`/`admin`
  - Also runs Redis (compiled from source, open to all connections)

### Key ActiveMQ Topics

**Subscribe (status):**

| Topic | Rate | Source | Notes |
|-------|------|--------|-------|
| `tcs.loisTelemetry` | ~2 Hz | JOE / FacilitySummary.java | Strings/sexagesimal; easiest to use. BUG: sends each message twice ~1/min |
| `TCS.TCSSharedVariables.TCSHighLevelStatusSV.TCSTcsStatusSV` | ~1 Hz | LabVIEW shared vars | Structured XML; has offset/rate info not in loisTelemetry. Schema: **v1.9** (live on tanagra 2026-04-29) |
| `TCS.TCSSharedVariables.TCSLowLevelStatusSV.*` | ~1 Hz | LabVIEW shared vars | Individual plain-text SVs (CurrentAzSV, CurrentElSV, CurrentParAngleSV, CurrentZD_degSV, etc.) — no XML, each is its own topic |
| `deveny.loisTelemetry` / `wilds.loisTelemetry` | ~1 Hz | JOE | Instrument state (WILDS schema TBD with LIG) |
| `aos.loisTelemetry` | ~1 Hz | JOE | Active optics |
| `AOS.AOSPubDataSV.AOSDataPacket` | ~1 Hz | LabVIEW AOS | Structured XML; has totalFocusOffset (m), summaryState/detailedState, M1/M2 piston/tilt demands, comaPointingOffset, settled flags. XSD: ligmos/schemas/AOS.AOSPubDataSV.AOSDataPacket.xsd |
| `instrumentCube.loisTelemetry` | ~1 Hz | JOE | Instrument cube |
| `wrs.loisTelemetry` | ~1 Hz | JOE / WRSTelemetry.java | Weather/environment |

**tcs.loisTelemetry key fields:** Root tag `TCSTelemetry`. TimeStamp (Unix s, capital S), TCSLST, TCSUTC, DemandRa, DemandDec, CurrentHourAngle, TCSCurrentAzimuth, TCSCurrentElev, TCSCurrentZenithDistance, TCSCurrentRotatorPA, TCSCurrentRotatorIPA, TCSCurrentRotatorIAA, RotatorFrame, TargetFrame, equinox, TCSState, TCSHealth, TCSHeartBeat, TCSAccessMode, InPosition, ScienceTargetName, MountTemperature, m1CoverState, MountDomeAzimuthDifference (can be string "UNKNOWN" — use str|None), DomeOccultationWarning, CurrentParAngle, CLSLowBankState, DSSPositionStatus. Published by JOE only (~2 Hz); not available from simulator.

**aos.loisTelemetry key fields:** Root tag `AOSTelemetry`. TimeStamp (Unix s), FocusOffset (**microns** — note: AOSDataPacket uses meters). Minimal content; prefer AOSDataPacket for AOS status.

**deveny.loisTelemetry** is the template for `wilds.loisTelemetry`. WILDS will publish: Timestamp, SlitWidthMM, SlitWidthASEC, ADC stage positions, 2 calibration lamps (name, on/off state, In/Out position), shutter, detector and guide-camera state. Draft model: `wilds-bridge` `WildsTelemetry`. Schema TBD with LIG.

**instrumentCube.loisTelemetry:** Root `InstrumentCubeTelemetry`. TimeStamp, InstrumentCoverState (Unknown/Open/Closed), InstrumentCoverPosition (mm), FMA–FMD State (Unknown/Home/Extended) and Position (mm). Relevant for FITS headers.

**Weather topics:**
- `WRS.WRSPubDataSV.WRSDataPacket` — metric, sea-level corrected; only when telescope operational. Fields: airTemp_C, barPressure_mbar, dewPointCurrentValue, relativeHumidity, windSpeed (m/s), windDirection_deg, tenMinWindGustSpeed, temperatureStatistics, windSpeedStatistics. Preferred for FITS headers.
- `ldtWeatherStream` → `DCTweather` root — always-on fallback; **imperial units**, raw from station.

**Publish (commands):**

- `TCS.TCSSharedVariables.TCSSubData.TCSTcsCommandSV` — **all TCS commands from instruments**: telescope offsets and full science targets (Tim, 2026-11-02)
  - Reply on: `TCS.TCSSharedVariables.TCSLowLevelStatusSV.TCSTcsCommandResponseSV`
  - **MCB ISSUE (2026-04-29):** Broker→SVE direction causes MCB fault (LabVIEW cluster type mismatch). MCB fault kills ALL topic bridging. Publishing works; TCS receipt is unconfirmed. Need to ask Tim/Ryan about correct command path.
  - Three XML command types (root tag varies):
    - `<scienceTargetOffset>`: commandID (µs since midnight UT), offsetDef {num1: User|Handset, off1, off2 (arcsec), offsetType: Simple|TPLANE}
    - `<scienceTargetClearOffset>`: commandID, num2: User|Handset
    - `<scienceTargetAbsorbOffset>`: commandID, num2: User|Handset — bakes offset into target coords

- **Science target (slew, rotator):** send a full `ScienceTargetConfiguration` to `TCSTcsCommandSV` (above), **not** to `TCSLowLevelStatusSV.NewScienceTargetSV`. That one is TCS → broker telemetry of the current target; publishing to it reached the broker but not the TCS (2026-10-31). `Telescope.slew_to` in wilds-bridge still uses the wrong topic. Content, as in `newScienceTarget`: `<newScienceTarget>` containing demandRADec, pointingOriginX/Y, scienceTargetConfiguration (fracrate, rotator {rotPA, rotatorFrame}, target {RA/Dec, proper motion, parallax, rv, targetName, difftrack}, wl_microns), trackID

- **Rotator:** no standalone command — JIRA TCSD-131 folded it into the target command's `rotPA` (0–360°, E of N; the slit's sky PA) and `rotFrame`. **How LDT software rotates** (Tim, 2026-11-02): take the latest `NewScienceTarget` from TCS telemetry, build a `ScienceTargetConfiguration` from it replacing only the rotator (`rotPA`, `rotatorFrame`), send it to `TCSTcsCommandSV`; this keeps offsets and differential rates. "Our TCS does not, at present, expose a direct rotator-change API." `target` (TCS default) holds the field still on the instrument; `fixed` tracks in Az/El (sky rotates). `rotoffset iaa` (alignment angle) and `mccrot*` (move/stop/stow/track) exist as TCS commands but aren't on the broker interface — ask LIG whether instruments may use them. Source: TCS External Interface Definitions DCT-0720S-005-I §3.3.3.2, 3.6.3 (see [[reference_confluence]])

- **AOS Focus commands** — plain-text single-value messages (NOT XML), units **meters**:
  - `AOS.AOSSubDataSV.AbsoluteFocusOffset` — e.g. `3.1E-3`
  - `AOS.AOSSubDataSV.RelativeFocusOffset` — relative delta in meters
  - `AOS.AOSSubDataSV.ClearFocusOffset` — send `true` to reset to 0
  - **Focuser class publishes to AOS topics, not TCS**

### XML Parsing Guidance (from LIG)
- Use `xmlschema` (preferred, typed) over raw `xmltodict` for production
- XSD schemas in https://github.com/LowellObservatory/ligmos/tree/master/ligmos/schemas
- **JOE startup bug:** float fields can contain string `"UNKNOWN"` at night start — don't parse messages right at startup
- **JOE duplicate bug:** `tcs.loisTelemetry` sent twice ~once/min (known, unfixed)
- For Redis storage: flatten nested dicts with recursive flattener, period-delimited keys

### Locutus config (reference — real LDT connection)
```yaml
broker_host: [joe, 61613]
redis_host: [localhost, 6379]
agents_to_monitor:
  - mount:
      incoming_topic: TCS.TCSSharedVariables.TCSHighLevelStatusSV.TCSTcsStatusSV
  - weather:
      incoming_topic: wrs.loisTelemetry
```

### Existing LDT systems
- **LOIS** — C/TCL instrument control daemon
- **LOUI** — Java/Eclipse RCP observer UI
- **JOE** — Java Operation Executive (drives OMS motors, publishes telemetry to broker)

### Locutus — LDT metadata aggregator (for FITS headers)
Running since ~2026-09 (Tim, 2026-09-08). Caches the latest telemetry and, on request, returns a named **FITS dictionary**: per keyword `val`, `comment`, `valid` (false = could not obtain; value is then the default). It does not write FITS files.
- Broker topics (facility broker `joe`): `lorax.ldt.locutus.inforequest` → `.infobroadcast` (readiness + dictionary names); `lorax.ldt.locutus.dictrequest` → `.dictresponse`
- Asynchronous: subscribe to the response topic first; filter responses on both `recipient` and a fresh `request_id` (the response topic is shared)
- Request close to header finalisation; keep the dictionary name and its `KWDICT` entry in the product
- Dictionaries are TOML files in Lorax-TNG `lorax/locutus/fits_dicts` (repo is **private**); existing: `deveny_sv`, `ldt_facility`, `ldtboresight_*`. WILDS would need its own (e.g. `wilds_*`) — ask LIG; new source topics must be added to Locutus's `topics_to_monitor` by its owner
- Spec: `locutus_fits_dictionary_guide.rst` (Tim's email of 2026-09-08); local copy in `bridge/docs/`, untracked
- **Implication:** WILDS may not need to assemble FITS headers from five telemetry topics itself — request `ldt_facility` (+ a WILDS dictionary) at readout

### Access and roles at LDT (Tim, 2026-11-02)
- **No authentication of TCS commands:** they can come from anywhere on the local network, from any actor. The TO can lock out external commands at the TCS, or allow them.
- Observing machines use a **shared role-based observer login**; remote observers VNC into them and agree with the TO over Zoom before commanding. "Good actor" model.
- **EXPRES** runs a locally hosted web GUI — Tim's suggested model for WILDS (hosted at LDT, VPN only); how observers/spectators get access is up to us. RIMAS uses a LabVIEW GUI on a local Windows machine.
- **TCS `accessMode`** (Operator | Engineer) is the TCS GUI's own login mode (TCS manual §4.12), not an external-command lockout. **External Command Preview** is reported as `externalTargetCfgCmdPreviewIsTrue` in `TCSTcsStatusSV` (on by default; with it on, an external science target only fills the TCS preview until the TO accepts; manual §5.4.2.1.7). The lockout field is still unknown.
- **GUI look (user, 2026-11-05):** copy the MAST GUI's style and components (`/Users/blumzi/src/MAST/gui`, `static/css/{colors,main,notifications}.css`, `static/js/{notifications,confirm-modal,colors}.js`, `templates/components/`) into wilds-gui, adapted: dark theme by default, no accounts, pinned and bundled libraries, `textContent` instead of HTML, `--ui-*` tokens. Plan §2 "GUI stack and look".
- **WILDS decision (2026-11-05):** every telescope-state-changing operation (target, rotator, offsets, focus, …) goes through one path: TCS access badge on every page, effect label, greyed out with a reason, server-enforced, progress confirmed from telemetry (`plans/control-and-gui.md` §3.12).
- **WILDS decision (2026-11-04, refined 2026-11-05):** no user accounts. Two GUIs: `/to` (TO: status, request list, grants control to exactly one session or revokes it) and `/io` (instrument operators: multi-page panels). One control holder, any number of read-only sessions from anywhere (local, VNC, VPN). The TO grants control by matching a short code read out on Zoom; there is no engineering mode (dropped 2026-11-17): whoever holds control, granted by the TO, may also calibrate and configure, from the Engineering group of the `/io` sidebar — see `plans/control-and-gui.md` §3.11.

### Open questions from Tim (unanswered)
- Will WILDS integrate telescope slewing into its own software, or rely on LDT facility tools? Both models are used at LDT (2026-04-30). The rotator/slit angle is only settable via the target command, which argues for WILDS slewing itself. (Our plan answers: WILDS slews itself.)
- AOS simulator was offline pending updates (2026-04-30) — ask **Georgi** for status

### LIG Contacts
- **Timothy Ellsworth-Bowers (Tim)** — tbowers@lowell.edu (user's primary LDT contact)
- Ryan Hamilton — rhamilton@lowell.edu — **head of instrumentation**; maintains the ActiveMQ broker (MCB/command path questions)
- Georgi Mandushev — gmand@lowell.edu — the LDT instrument-interface expert (worked with the **RIMAS** and **EXPRES** teams on the same interface); TCS simulator access and procedure; AOS simulator status. Arranged the user's VPN account (Mar 2025)
- Dyer Lytle — dlytle@lowell.edu (WebRat login)
- Stephen Levine — sel@lowell.edu
- Kyler Kuehn — kkuehn@lowell.edu — Director of Science, Technology & Operations (runs the general WILDS meetings with Sagi Ben-Ami)

**How LDT frames the instrument interface** (Georgi/Stephen, Mar 2025): instruments exchange XML packets with the telescope via the broker and the MCB (targets, focus, offsets out; telescope/dome/pointing/environment status in). Language-agnostic — LDT has instrument GUIs in Python, LabVIEW and Java. Lowell-built instruments use a UI talking to backend services over the broker; DeVeny is the reference: https://confluence.lowell.edu/display/LDTOI/DeVeny+Optical+Spectrograph and http://www2.lowell.edu/users/tbowers/DevenyManualv18.pdf

**VPN access is personal:** the Lowell VPN account is in the user's name. Georgi asked (2025-05-09) whether other Weizmann people can use it; unresolved — others likely need their own account via Lowell IT

---

## File Storage Convention

**FITS path (archival):**
```
/lois/data/dct/<InstrumentID>/YYYYMMDD/<abbr>.NNNN.fits
```
- WILDS needs agreed instrument ID/abbreviation (e.g., `WILDS`/`wlds`) from LIG
- UT rollover at local noon (UT−5h = 19:00 UT) — "noon rule"

---

## Hardware Design (in progress)

### Detectors / Controllers
- Two STA4850 CCDs + two STA Archon controllers (one VIS, one UV)
- **Exposure sync:** Two Archons may be daisy-chained — possibly no external trigger needed at all. Starting exposure on one Archon via software may automatically trigger the second through the daisy-chain. Confirm with STA; if true, eliminates GPIO hardware requirement entirely.
- **Separate exposure durations per detector** — each Archon runs its own countdown; orchestrator fires trigger then waits on both readouts via asyncio.gather()
- Key open question with STA: does TriggerIn start integration only, or gate the full exposure?

### TCS instrument definition (what WILDS will need from LIG)
Each instrument has an entry in the TCS (TCS Command → Instrument Name). DeVeny's, read on the simulator 2026-10-31:
- **Focal length 25 715.4 mm** → plate scale **8.02″/mm** at the Cassegrain focus. Slit: 1 mm = 8.02″ (1″ ≈ 0.125 mm) — the SlitWidthMM ↔ SlitWidthASEC conversion. Guide camera at 1:1: 4.63 µm px → **0.037″/px** (matches wilds-solving)
- **Pointing origin X/Y 8.5 / −0.9 mm** — the instrument reference point (DeVeny: slit centre) relative to the rotator axis; WILDS needs its slit-centre value from commissioning
- **WILDS PDR (report of 15 Nov 2026), Table 1:** slit length **1.5′ (90″)**, slit orientation free, slit width continuously adjustable **0.5″–4″**, plate scale at the telescope focal plane **124 µm/″**, F/6.1, two spectroscopic units / six channels, detector plate scale 0.21″/px. So the optics calibration's measuring gap is at most 4″ (default 4″, then 2″); the simulator's slit is 90″ long. **The slit stage's range is fixed by hard stops** (Arie, 2026-11-16): 0.5″–4.0″ (62.345–498.76 µm), so the slit cannot close fully; the `closed` preset is the narrowest gap (0.5″) and `open` the widest (4″), and a move past the stops is refused. Darkening the guide camera is the instrument cover's job, not the slit's
- **WILDS slit: only one jaw moves** (Arie, 2026-11-16) — the gap opens from a fixed edge, so its centre moves with half the width. The guide-camera calibration's slit pixel is that fixed edge, plus `slit_side` (which way the gap grows), both measured from frames at two widths; the telescope points at the middle of the *working* (≈1") gap
- **IAA 6.0°** (LMI: 185.2°) — slit orientation vs the rotator; WILDS needs its own, measured per Confluence "IAA and center of rotation measurement". Switching instruments re-applies it: the rotator swung ~180° while the sky PA stayed 0
- **rotI 1** — meaning unknown; ask LIG
- WILDS needs its own TCS instrument entry, configured by LIG
- Open: our newScienceTarget sends `pointingOriginX/Y = 0.0` (as LDT's example does) — does that override the instrument's pointing origin? If so WILDS must send the slit position

### Motorized Stages (confirmed by user 2026-10-13)
- **ADC:** 2 stages on a SmarAct MCS2. Driven autonomously by TCS telemetry (parallactic angle + elevation). The stages **rotate the ADC prism pairs; they do not insert or remove the ADC**. Whether the ADC is installed is a **configuration value** (user, 2026-12-06): the live operational setting `adc.conf.installed` in wilds-control, already implemented (default yes). The optical PDR (WILDS-PDR-OPT-0001, Nov 2026, p. 12-13, 67, 77) says the ADC shifts the focal plane by 3.55 mm; with it absent the LDT secondary needs **310 µm** of piston to recover the same plane (with it present, ~11 µm std scatter about nominal). So the LDT↔WILDS focus offset must be keyed to the installed/not-installed config. Sign and the mapping to the AOS `AbsoluteFocusOffset` unconfirmed
- **Slit:** a stage sets the slit **width**; the spectrograph (science) cameras see the light that passes through the slit. **SmarAct** stage (confirmed by user 2026-10-25)
- **Calibration lamps:** **2 lamps**, each switched on/off **and** moved In/Out of the optical path by its own stage. The lamp stages are SmarAct too, on the shared MCS2 (ch 3, 4; user, 2026-11-04). Power switching **TBD**. Lamp types not yet known
- **Shutter:** single, driven by the Archon controller
- **Five SmarAct stages: slit, 2 ADC, 2 lamp In/Out**, all on **one 6-channel MCS2** with **Ethernet** (user, 2026-11-04; replaces the 3-channel MCS2-C-0006 decided 2026-10-25; 6-channel part number to confirm). Channels: **0 = slit, 1 = ADC 1, 2 = ADC 2** (so ADC channel = `AdcIndex`), **3 = lamp 1, 4 = lamp 2**, 5 spare
- **Every stage has `presets: dict[str, int]`** (name → position in native MCS2 units: pm linear, n° rotary; API/GUI convert to mm/arcsec/deg) and **`close_enough: int`** — the tolerance for stages that stop a few ticks before/after the target while reporting it reached; also decides `at_preset` (user, 2026-11-04). Lamp stages require presets `in` and `out`
- **Stage part numbers** (user, 2026-10-25):
  - Slit (ch 0): SmarAct `EX-0045566-000-CLS3232-4th` — CLS-3232 linear stage. CLS is newer than the 2018 MCS2 positioner-type list, so its MCS2 type code isn't in that list; `-4th` suffix not yet understood
  - ADC 1 & 2 (ch 1, 2): SmarAct `EX-0018664-003-SRM120-S` — SR-120-class rotary stage with S-sensor. Per the 2018 MCS2 Positioner Types list, SR120 maps to MCS2 type code **320** (`SR...T1S8S`, large rotary, single reference mark) — inferred, confirm against the controller's configured type
  - `EX-…` prefixes look like SmarAct custom/order numbers
- **Control path: SCPI over TCP from Linux** — no SmarAct SDK on the instrument computer. Ethernet-only model means the ASCII interface is available; the USB variant (C-0002) would have required the native SDK. Pulling the network cable stops all positioners, so use a private/direct wired link; change the default IP before deployment
- Software: SmarAct's SDK (SmarActCTL) is a native library (Windows DLL / Linux .so, no macOS) plus a generated CFFI Python file; it comes only from SmarAct with the controller, under their EULA — not on PyPI. MCS2 units with an Ethernet port also speak **SCPI over raw TCP, port 55551** (`<CR><LF>` termination, default IP 192.168.1.200; MCS2 Programmer's Guide ch. 6), which needs no vendor library

### Guide Camera
- **Focus decisions (user, 2026-10-31):**
  - The guide camera and the science cameras are **parfocal by design** — WILDS will ensure that in focus on the guide camera means in focus on the science cameras. Autofocus uses only the guide camera; no guide↔science focus offset is stored (parfocality is a commissioning check).
  - There may be a fixed **offset between LDT's focus** (set via LDT's own guider/AOS) **and WILDS's best focus** — measured at commissioning, stored as configuration. Use it as the autofocus starting point (narrow scan around LDT focus + offset) and to log focus drift. Focus is commanded via AOS `AbsoluteFocusOffset` (metres).
- **ZWO ASI294-class** camera. Sees the sky surrounding the slit, reflected by a **static mirror** — i.e. a slit-viewing camera used for acquisition and guiding
- Open item: the slit's reference position (pixel) on the guide-camera image, needed to put targets on the slit
- `wilds-solving` plate-solves its frames (scale hints assume ASI294MM, 4.63 µm pixels)

## Proposed Software Architecture

Three main components, all running on the instrument computer:

1. **Archon Actor** (sdss-clu/AMQP → RabbitMQ) — CCD control (expose, read, flush, status, etc.)
2. **LDT Bridge** (stomp.py/ligmos → ActiveMQ STOMP:61613) — subscribe to telemetry topics, publish wilds.loisTelemetry, send TCS commands
3. **WILDS GUI** (Django + Django Channels, ASGI) — TO-facing web interface

FITS headers assembled from tcs/aos/instrumentCube/wrs telemetry topics + Archon internal state. Alternative now available: request the facility keywords from Locutus (see above).

### Singleton Control Objects
- **Telescope** — wraps TCS commands (offsets, focus, etc.) via LDT Bridge
- **Focuser** — wraps focus commands
- **ADC** — 2 channels of the shared MCS2; manual control initially, auto mode using `currentParAngle` from TCS telemetry when confidence is established
- **SlitStage** — slit width stage, 1 channel of the shared MCS2 (one SCPI connection shared by all stages)
- **CalibrationLamps (×2)** — power on/off (TBD) + In/Out stage per lamp (MCS2 ch 3, 4)
- **ScienceCamera (×2)** — Archon VIS + UV CCD controllers
- **GuideCamera** — ZWO ASI294-class slit-viewing camera

### GUI Architecture
`wilds-gui`, probably Django — **details still to be discussed with the user**.
Current design (`control/docs/architecture.md`): Django (:8000) serves the page; control
(POST /acquire /slit /lamps /adc /focus /solve), telemetry (SSE) and guide-camera video (WS, JPEG
frames) go to `wilds-control` (FastAPI/Uvicorn :8001). This supersedes an earlier idea of
Django + Channels owning the process and calling the hardware singletons directly.

**GUI features (TO-facing):**
- Guide camera canvas: start/stop streaming, acquisition onto the slit, focus checks
- Stage controls: slit width, ADC rotation (manual override)
- Calibration lamps: on/off and In/Out for each of the 2 lamps
- ADC auto mode: drives stages from `currentParAngle` telemetry once validated
- Component status panel: TCS state, health, Az/El, PA, LST; camera status; stage positions
- Science exposure controls: parameters (exptime, etc.), start/stop

---

## Confluence Resources
- **Overall software interfaces overview:** https://confluence.lowell.edu/display/LIGS/DCT+Science+Instrument+Software+Interface
- **TCS Simulator guide (Operator Training):** https://confluence.lowell.edu/display/DCTDOC/Operator+Training — useful for testing against simulator and on-the-hill broker; ignore "Other LDT Applications" section (operator training only)
- **LIG Software Products + Interface Documents:** https://confluence.lowell.edu/display/LIGS/Lowell+Instrument+Group+Software+Products — includes Interface Documents section describing TCS and AOS (active optics) packet formats (send/receive)
- deveny.loisTelemetry schema: https://confluence.lowell.edu/pages/viewpage.action?pageId=44597486
- tcs.loisTelemetry: https://confluence.lowell.edu/pages/viewpage.action?pageId=44597457

## External Repos
- https://github.com/sdss/archon — Archon actor (this codebase)
- https://github.com/LowellObservatory/ligmos — LDT Python messaging + XSD schemas
- https://github.com/LowellObservatory/LDTObserverTools — LDT observer tools

---

## Instrument Computer
Recommended: Supermicro SYS-E300-13AD (mini-1U, Intel 13th Gen, up to 64 GB DDR4, IPMI).
Fanless option: SYS-E302-12D-8C (Xeon D, 8 cores, passive cooling — preferred for observatory).
**Not bought yet (2026-11-05).** Until a SuperMicro is bought and Ubuntu installed on it, preliminary development runs on the user's Mac (macOS) — see [[project_dev_environment]].
