# TNA-OS (Canaan Edition) — HTTP API Reference

**Firmware:** v0.6.0 · **Updated:** 2026-12-22 · **Applies to:** Avalon Nano 3s, Avalon Q, Avalon Mini 3

REST/JSON API for **every Canaan board running TNA-OS-CANAAN**. This is the integration
contract for building monitoring dashboards, control panels, fleet managers, and automation
against a miner.

**One API, all boards.** The endpoints, request/response shapes, auth and error handling are
**identical** across the supported boards — a client written against one works against the
others unchanged. This is deliberate: all boards run the same firmware from the same source
tree, and the board is a compile-time identity, not a different API.

| Board | ASICs | Power |
|---|---|---|
| **Avalon Nano 3s** | 12× A3197S | USB-C PD |
| **Avalon Q** | 160× A3197S | Mains PSU (series-string rail) |
| **Avalon Mini 3** (new in 0.6.0) | 66× A3197S | Mains PSU (one 66-chip series string) |

Where hardware genuinely differs, the **fields** differ — not the endpoints. Those cases are
called out per-board in the tables below (chiefly **Power & voltage**, and the size of
`boards[].chips`). Fields that don't apply to the connected board read `0` / `false`.
**Detect the board from `board`** (`nano3s`, `q` or `mini3`) in `GET /api/system/info`; do not infer it from chip
count or from which fields are non-zero.

- **Base URL:** `http://<miner-ip>` (default HTTP port **80**)
- **Content type:** `application/json` (request bodies and all responses)
- **Firmware:** the running version is in `GET /api/system/info` → `version`
- **Web UI:** the same server also serves the Angular dashboard at `/`

> **Conventions in this doc:** `<miner-ip>` is your miner's LAN address (e.g. `192.168.1.32`).
> Fields most apps need are documented inline; rarely-needed internal/diagnostic
> fields are collected in **Appendix A** to keep the main reference clean.

---

## 0. Security model

**The HTTP API is intentionally unauthenticated** — no token, no login — so any app on
the LAN can monitor and control the miner (3rd-party dashboards, fleet tools, automation).
Treat the API as fully open to everyone on the network: anyone who can reach the miner can
read telemetry **and** change settings (pools, frequency, voltage, Wi‑Fi), restart/reboot it, and
start a firmware update (§3.10; only to a newer, free, official release for that board).

---

## 1. Getting started

```bash
# Read everything (the primary telemetry endpoint)
curl http://<miner-ip>/api/system/info

# Set frequency + voltage
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{"frequency": 300, "coreVoltage": 3650}'
```

```python
import requests
BASE = "http://192.168.1.xx"

info = requests.get(f"{BASE}/api/system/info").json()
print(f"{info['hashRate']/1000:.2f} TH/s | {info['temp']}°C | {info['power']:.0f} W")

requests.patch(f"{BASE}/api/system", json={"frequency": 300, "coreVoltage": 3650})
```

### 1.1 Authentication
**None.** All endpoints are open. The miner is intended to run on a **trusted LAN**.
There is no HTTPS and no token. Do not expose it directly to the internet — put it
behind your own firewall/reverse-proxy if remote access is needed.

### 1.2 CORS
Fully open — every response includes:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,POST,PATCH,DELETE,OPTIONS
Access-Control-Allow-Headers: *
```
Browser apps can call the API directly. `OPTIONS` preflight returns `204 No Content`.

### 1.3 Status codes & errors
Every **`/api/*`** request returns **HTTP 200** (one exception: `/api/system/report`, §2.3a) — there are no 4xx/5xx codes on the API;
check the JSON body instead. (The static file server is separate: it returns `404` for a
missing file and `403` for a path-traversal attempt.)
- Success: the requested data, or `{"ok": true}` for writes.
- Failure: `{"ok": false, "err": "<reason>"}` (e.g. `bad json`, validation error).
- Unknown `/api/*` path: `{"ok": true}` (treated as a no-op).

Always treat a write as **fire-and-forget** and re-read `GET /api/system/info` to
confirm the effect.

### 1.4 Polling rate
Telemetry refreshes **once per second**. Polling faster than 1 Hz just returns the
same snapshot. **1–5 s** is the sensible range for dashboards.

### 1.5 Unit conventions
| Quantity | On the wire | Convert for display |
|---|---|---|
| Hashrate | **GH/s** (number) | `/ 1000` → TH/s |
| Voltage setting (`coreVoltage` and its min / max / default) | **mV** on the Nano 3s, **V** on the Q and Mini 3; `voltageUnit` says which | — |
| Temperature | **°C** (number) | — |
| Frequency | **MHz** (number) | — |
| Power | **Watts** (number) | — |
| Network rate | **kbps** (number) | — |
| Network total | **MB** (number) | since daemon start |
| Difficulty | share difficulty (number) | — |

---

## 2. Monitoring endpoints (read)

### 2.1 `GET /api/system/info`
The primary snapshot — everything the dashboard shows, refreshed every second.

```bash
curl http://<miner-ip>/api/system/info
```

Returns one large JSON object. The fields apps typically use:

#### Identity
| Field | Type | Example | Notes |
|---|---|---|---|
| `version` | string | `"0.6.0"` | TNA-OS firmware version |
| `ASICModel` | string | `"A3197S"` | A3197S on every board |
| `board` | string | `"nano3s"` | Board this firmware is built for: `nano3s`, `q` or `mini3` |
| `deviceModel` | string | `"Canaan Avalon Nano 3s"` | Display name. Use `board` to tell the miners apart |
| `asicCount` | int | `12` | Chips enumerated on the board. `0` while the hashboard is off (Power OFF / idle) |
| `smallCoreCount` | int | `1824` (3s), `10032` (Mini 3), `24320` (Q) | Total cores (152 per chip × `asicCount`). Each core has 8 SHA-256 hashing units, so hashing units = 8 × this |
| `eepromSerial` | string | | Board serial from EEPROM (Nano 3s only) |
| `hostname` | string | `"nano3s"` | |
| `hostip` | string | `"192.168.1.32"` | Active interface IP |
| `macAddr` | string | `"40:a5:ef:12:34:56"` | Device MAC |
| `uptimeSeconds` | int | | Miner daemon uptime |
| `systemUptimeSecs` | int | | Since kernel boot |

#### Hashrate & shares
| Field | Type | Notes |
|---|---|---|
| `hashRate` | number | Current, **GH/s** — the 10-minute rate while the hashboard is on, `0` while it is off. |
| `hashRate_1m` | number | 1-minute average |
| `hashRate_10m` | number | 10-minute average |
| `hashRate_1h` | number | 1-hour average |
| `hashRate_1d` | number | 1-day average |
| `hashEfficiency` | number | GH/s per Watt |
| `sharesAccepted` | int | Total accepted (all pools) |
| `sharesRejected` | int | Total rejected |
| `sharesSubmitted` | int | Total submitted |
| `bestDiff` | number | Best share difficulty ever seen. Persisted to `/data`; survives reboot and power cycle (cleared by a firmware flash, like all saved settings) |
| `bestSessionDiff` | number | Best since this boot. Resets to 0 on every restart |
| `poolDifficulty` | number | Current pool difficulty. Reads `1000` until a pool has sent one |

> **How hashrate is measured:** every valid result the chips return is counted at the chips'
> report difficulty × 2^32 / time. The report difficulty is the pool difficulty, capped at 4096.

#### Power & voltage

The boards are powered differently, so this is the one part of the API
that is genuinely board-specific. **Nano 3s** = USB-C PD (a powered brick). **Avalon Q and Mini 3** = mains
PSU driving a series-string rail. Fields not applicable to a board read `0` / `false`. Identify the
board from `board`.

**Common**
| Field | Type | Unit | Notes |
|---|---|---|---|
| `power` | number | W | Board power. 3s: measured input. Q and Mini 3: PSU measured output. |
| `maxPower` | number | W | Gauge full scale: 3s 134, Q 4000, Mini 3 750. Not the power limit. |
| `powerValid` | bool | | Readings are meaningful. `false` → treat `power`/`current`/`hashEfficiency` as invalid. |
| `hashEfficiency` | number | GH/W | Hashrate per watt. |
| `voltageUnit` | string | | `"mV"` on the Nano 3s, `"V"` on the Q and Mini 3. Unit of the five voltage fields below. |
| `coreVoltage` | number | `voltageUnit` | Voltage **setpoint**: ASIC Vcore on the 3s, string voltage on the Q and Mini 3. Writable. |
| `coreVoltageActual` | number | `voltageUnit` | 3s: **live Vcore read back from the DC/DC**, so it differs from `coreVoltage` while a change is ramping in. Q and Mini 3: the voltage currently commanded to the PSU; the measured one is `psuVoutActualV`. |
| `defaultCoreVoltage` | number | `voltageUnit` | Firmware default (3s `3650`, Q `21.5`, Mini 3 `21.0`) |
| `minVoltage` / `maxVoltage` | number | `voltageUnit` | 3s 3100 / 3900, Q 21.5 / 26.0, Mini 3 19.5 / 21.5 |
| `powerState` | string | | `running` while the hashboard is on, `idle` while it is off |
| `hashboardOn` | bool | | Hashboard power is on |

**Nano 3s only (USB-C PD)**
| Field | Type | Unit | Notes |
|---|---|---|---|
| `current` | number | A | Input current |
| `voltage` | int | mV | Input bus voltage × 1000 |
| `vcoreV` / `psuVoltageV` | number | V | Measured input voltage, on USB-C and in bypass |
| `psuPdActive` | bool | | USB-C PD contract negotiated |
| `psuBypass` | bool | | PSU-bypass mode (external DC injection instead of USB-C PD) |
| `bypassVoltage` | number | V | Injected voltage as entered by the user (26–30, default 28). Only used when `psuBypass` is on and the input voltage can't be measured |
| `usbPowerLimitW` | number | W | Nano 3s USB-C PD power cap (default 140) |
| `usbPowerLimitMaxW` | number | W | Highest value `usbPowerLimitW` accepts (200) |

**Avalon Q and Mini 3 only (mains PSU string rail)**
| Field | Type | Unit | Notes |
|---|---|---|---|
| `psuVoutV` | number | V | String-rail voltage currently commanded to the PSU. Change it with `coreVoltage`. |
| `psuVoutActualV` | number | V | String-rail voltage **measured** |
| `psuIoutA` | number | A | String-rail current **measured** |
| `psuPoutW` | number | W | Output power **measured**. Same value as `power`. |

> **The API gives PSU OUTPUT figures only (Q and Mini 3) — no mains/input telemetry.** So there is no `Vin`,
> `Iin`, `Pin`, or PSU conversion-efficiency figure exposed by the API. Mining efficiency is
> reported instead as **J/TH** (`power / (hashRate/1000)`), the industry convention — **lower is
> better**.


#### Temperature
| Field | Type | Unit | Notes |
|---|---|---|---|
| `temp` | number | °C | Headline temp = `hottestTemp` |
| `vrTemp` / `boardtemp1` / `boardtemp2` | number | °C | Aliases of `temp` |
| `hottestTemp` | number | °C | Hottest live sensor: ASIC die and air out while hashing; air out while idle (Q); air in as the last fallback |
| `hottestSource` | string | | Which sensor `hottestTemp` came from: `ASIC <n>`, `Air Out`, `Air In`, or `--` |
| `tMax` / `tAvg` | number | °C | Hottest / average **ASIC die** temp. `0` while the hashboard is off — chips are unpowered, there is no die reading |
| `airInTemp` | number\|null | °C | Intake air = the control-board NTC (room air). Always live. Same value as `boardProbeTemp`. `null` if unreadable |
| `airOut1Temp` / `airOut2Temp` | number | °C | Hashboard sensors read from the hashboard MCU, live whether the hashboard is on or off. Avalon Q: the two outlet sensors (top and bottom of the board). Mini 3: its one board sensor in `airOut1Temp`, `airOut2Temp` is `0`. Both `0` on the Nano 3s |
| `airOutTemp` | number | °C | **Avalon Q and Mini 3.** The hotter of `airOut1Temp` / `airOut2Temp` |
| `boardProbeTemp` | number\|null | °C | Control-board NTC. Same value as `airInTemp` |
| `iTemp` | int | °C | `airInTemp` rounded (stock cgminer `ITemp`). `-273` if unreadable |
| `overheat_temp` | number | °C | Active danger/shutdown threshold |

> **Three sources.** Air in (control-board NTC), air out (hashboard sensors: two on the Q, one on the Mini 3),
> and per-chip ASIC die temps (`tMax`, `tAvg`, `boards[].chipTemps`). Die temps exist only
> while the hashboard is powered.


#### Fans
| Field | Type | Notes |
|---|---|---|
| `fanspeed` | int | **Live** duty cycle 0–100 % (what the fans are being driven at right now, including a thermal override) |
| `manualFanSpeed` | int | Your saved manual fan setting (front pair on the Q). |
| `manualFan1Speed` | int | Avalon Q: saved manual setting of the back fan pair |
| `fanDuty` | int[2] | Internal, reads `[0,0]`. Use `fanspeed` |
| `fanRpm` | int | **Live tach RPM** (e.g. `960`). Nano 3s and Mini 3: the single fan. Q: the fastest of `fanRpms`. |
| `fanRpms` | int[] | **Avalon Q only** — the four individual fan RPMs (front pair + back pair). Zeros on the Nano 3s and Mini 3 (single fan → read `fanRpm`). |
| `autofanspeed` | int | `0` = manual, `1` = thermal-auto |

> In thermal-auto (`autofanspeed:1`) fans are driven by a PID controller —
> see the `pid*` fields in **3.1** to tune it.

#### Mining integrity
| Field | Type | Notes |
|---|---|---|
| `shitcoinDetected` | bool | `true` when a connected pool serves **non-Bitcoin** SHA-256 work — detected from the job's nbits network difficulty (< 100 T for 10 jobs in a row; one Bitcoin-grade job clears it). While `true`, the dev fee is 4 % instead of 2 % (`devFeePct`); the miner is not throttled. Detected **per-pool**, so a low-quota decoy BTC pool can't mask a shitcoin pool. |

#### Network
| Field | Type | Notes |
|---|---|---|
| `ethRxKbps` / `ethTxKbps` | number | Live throughput (kbps) on the active interface |
| `ethRxTotalMB` / `ethTxTotalMB` | number | Cumulative since daemon start (MB) |
| `ethIPv4` | string | Active IP |
| `ethMac` | string | Interface MAC address |
| `networkMode` | string | Active network: `"ethernet"` \| `"wifi"` \| `"ap"` |
| `ethAvailable` / `ethLinkUp` / `ethConnected` | int | `1` when the miner has an IP address and is not on WiFi or the setup AP, else `0`. Worked out from the network state, not read from an Ethernet chip |
| `ssid` | string | WiFi SSID (empty in AP/setup mode) |
| `wifiStatus` | string | `"ap"` while the setup AP is active, otherwise `"connected"` (also on cable). Use `networkMode` to tell WiFi from cable |
| `wifiChipset` | string | WiFi dongle in use: `RTL8723DU`, `RTL8811CU` (also RTL8821CU dongles) or `RTL8812BU` (also RTL8822BU). Empty with no dongle. See the list below. |
| `wifiSignalPct` | int | **WiFi signal strength, 0–100.** The field to render as a bar. `0` = no adapter / not associated / Ethernet. |
| `wifiLinkQualityPct` | int | WiFi link quality, 0–100. Same source as `wifiSignalPct`. |
| `wifiRSSI` | int | Signal in **dBm** — but **only from adapters that actually report dBm**, else `0`. See the note below; prefer `wifiSignalPct`. |
| `wifiPass` | string | Always `""` — a compatibility stub; the stored WiFi password is **never** returned by the API |
| `apMode` | bool | `true` = captive setup AP active (no WiFi configured) |
| `apSsid` | string | Setup-AP SSID (`"TNA-Setup"`) while `apMode`, else empty |
| `apIp` | string | Setup-AP IP (`"192.168.4.1"`) while `apMode`, else empty |

**Supported WiFi dongles (all boards)**

| Dongle chip | Usually sold as | WiFi | `wifiChipset` |
|---|---|---|---|
| RTL8723DU | the adapter Canaan ships | 2.4 GHz | `RTL8723DU` |
| RTL8811CU / RTL8821CU | AC600 | 2.4 and 5 GHz | `RTL8811CU` |
| RTL8812BU / RTL8822BU | AC1200 | 2.4 and 5 GHz | `RTL8812BU` |

Dongles with any other chip don't work. Bluetooth is not used.

> **Use `wifiSignalPct`, not `wifiRSSI`.** WiFi adapters don't agree on units: some report true
> dBm, others a relative 0–100 quality. The firmware detects which and normalises, so
> `wifiSignalPct` is always a 0–100 bar on **any** supported adapter. `wifiRSSI` is only
> populated when the adapter genuinely reports dBm — the Realtek parts these boards ship with
> (the RTL8723DU, RTL8811CU and RTL8812BU dongles) report relative quality, so they
> leave `wifiRSSI` at `0` rather than publish a raw quality number as a nonsensical positive dBm.

#### Frequency
| Field | Type | Unit | Notes |
|---|---|---|---|
| `frequency` | int | MHz | Current PLL frequency (ramps toward target) |
| `defaultFrequency` | int | MHz | Configured target |
| `chipFrequencies` | int[] | MHz | Per-chip **measured** effective clock (length = `asicCount`): the core-weighted average of the chip's four clocks, Σ(cores on clock k × clock k MHz) / total cores, read back from the chip every second. `0` = not read yet. |
| `chipCoreCounts` | int[][4] | cores | Per chip, how many cores run on each of the chip's four clocks. The chip's Smart Speed moves cores between clocks by their error rate; the four entries sum to the chip's core count (152 on a healthy A3197S). |
| `chipClocks` | int[][4] | MHz | Per chip, the four programmed clock frequencies, read back from the chip. |
| `chipSsFailPct` | number[] | % | Per chip, the failed share of the chip's last Smart Speed measurement window: fail / (pass + fail) × 100. The figure to watch when tuning a chip — it climbs as the chip is pushed past what it can hold. `0` before the first window completes. |
| `expectedHashrate` | number | GH/s | The chips' self-check rate, calculated exactly as the stock firmware calculates the hashrate it displays: the sum over chips of each chip's Smart Speed pass count (register 0x42C, last window) × 0.256 MH/s. Same constant and window on both boards. Updates once per Smart Speed window (~2 min); `0` until the first window after power-on and whenever the board is not mining. Pool-side (share) hashrate is `hashRate`. |
| `trueFrequency` | number | MHz | Board effective clock: Σ over all chips and clocks of (cores × MHz) / total cores. `0` while idle. |

#### Per-chip work (from the nonces each chip returns)
Every nonce a chip returns is checked on the control board and counted against that chip. Counters start at Power ON and reset with `POST /api/asic/reset-counters`.

| Field | Type | Unit | Notes |
|---|---|---|---|
| `chipHashrateGhs` | number[] | GH/s | Per chip, hashrate proven by its valid nonces: Σ(report difficulty) × 2³² / `chipWorkSecs`. The real work the chip does, independent of what its registers report. |
| `chipValidNonces` | int[] | count | Per chip, nonces that verify (difficulty ≥ 1). |
| `chipHwErrors` | int[] | count | Per chip, nonces that fail to verify — the chip returned a wrong result. |
| `chipPvtV` | int[] | — | Per chip, the chip's voltage sensor converted exactly as stock does (`decode_pvt_volt`: (raw × 1000 + 19144.2) / 3434.4847) and reported unitless, as stock cgminer's `PVT_V`. Its physical unit is not confirmed. |
| `chipWorkSecs` | int | s | Length of the counting window behind `chipHashrateGhs`. |

#### Dev fee (read-only)
TNA-OS is free with a 2 % dev fee: the developer's pool takes part in the normal pool rotation with a 2 % quota, and the user's pools share the other 98 % by their own quotas. While any connected pool serves non-Bitcoin work (`shitcoinDetected: true`), the fee is 4 % of the whole machine instead. These fields only report it; there is nothing to set.

| Field | Type | Unit | Notes |
|---|---|---|---|
| `devFeePct` | int | % | `2`, or `4` while `shitcoinDetected` is `true` |
| `devFeeState` | string | | `idle` (hashboard off) · `connecting` · `mining` · `blocked` (the dev pool cannot be reached; dev-fee turns still happen and that work is lost) |
| `devFeeHashrate` | number | GH/s | Average hashrate credited to the dev fee since start |
| `devFeeShares` | object | | `{ accepted, rejected }` at the dev pool |
| `noPoolStop` | bool | | `true` while mining is stopped because none of your pools has been reachable for 2 minutes (Nano 3s: chip power cut; Q and Mini 3: chips held in reset); `false` again once a pool is back and the chips are re-enumerated. The dev pool does not count. |
| `safetyTrip` | string | | Why the hashboard power was cut by a safety trip (Mini 3: PSU error, PSU or hashboard controller silent, over-power, fan stopped, tipped over); empty when there is none. Cleared by the next Power ON. |
| `psuError` | int | | Mini 3 PSU error code, `0` = none |
| `heatModes` | object | | Mini 3 only, `null` on the others: `{ current, modes, defaults, minFrequency, maxFrequency, minVoltage, maxVoltage }`. `current` is the name of the preset in use, `CUSTOM`, or `AUTO TUNE`. `modes` holds 3 × `{ name, frequency, voltage }` (MHz, V). Save with `POST /api/heat-modes` (§3.14). |
| `tilt` | object | | `{ sensor, enabled, tripped, angle, tripAngle, error }`. `sensor` is `false` on miners without one. `angle` is degrees from upright (the miner standing on its base), `null` when the sensor gives no reading. `tripAngle` is 30: protection trips when the miner leans 30° or more to either side for 6 readings in a row (about 1.2 s). `error` says what is wrong (empty when fine). Protection can only be turned on while the miner stands upright. After a trip the hashboard stays off until a full system reboot. |

The dev fee is not part of `stratum.pools`, is not a pool slot, and is not listed by the cgminer `pools` command.

#### Autotuner (WIP) — `tuner` object
| Field | Type | Notes |
|---|---|---|
| `tuner.enabled` | bool | Autotuner on/off (writable). Can only be set `true` after `POST /api/tuner/unlock`; always `false` after a reboot. |
| `tuner.unlocked` | bool | `true` once the unlock code was accepted this boot |
| `tuner.goal` | string | `max_hashrate` · `efficiency` · `heater` · `overclock` (writable) |
| `tuner.maxPowerW` | number | Power limit in W, `0` = none (writable) |
| `tuner.heaterTarget` | number | Chip temperature to hold in `heater` goal, °C (writable) |
| `tuner.ladder` | bool | Ladder shaping, experimental, default `false` (writable): raises a chip's top clock up to +20 MHz in 5 MHz steps while almost all its cores sit on it with no failures |
| `tuner.maxVoltage` | number | Highest voltage the tuner may set, in the board's unit (3s mV, Q V); `0` = board maximum (writable) |
| `tuner.voltagePhase` | string | `waiting for chips` · `searching for the best voltage` · `settled` · `needs a power reading` |
| `tuner.state` | string | `off` · `idle` (hashboard off) · `paused` (thermal protection) · `tuning` · `holding` · `limited` |
| `tuner.limitedBy` | string | `temperature` · `power` · empty |
| `tuner.round` | int | Tuning rounds completed this session |
| `tuner.lastEvent` | string | Last thing the tuner did, plain text |
| `tunerChipState` | string[] | Per chip: `climb` · `hold` · `down`. Empty when off |

How it works: each chip searches from `frequency` in 10 MHz steps, on its own. A chip that starts past its limit (half or more of its cores on the slowest clock and 15 % or more failing) searches downward first; the others search upward, and a chip whose first step brings no gain tries the other direction once. After each step the tuner waits a fixed dwell (Nano 3s 30 s, Avalon Q and Mini 3 60 s) for the chip's Smart Speed to move its cores, then compares the chip's output (Σ cores × clock MHz × (1 − fail rate)) from the live core spread (`chipCoreCounts` / `chipClocks`). A chip keeps climbing while its output rises by more than the goal's margin (`efficiency` 2 %, `max_hashrate` and `heater` 0.5 %, `overclock` 0.25 %) and its fail rate stays at or under 5 %, otherwise it returns to its best step and holds. A holding chip whose output drops more than 3 % for 2 checks steps down 10 MHz; one that has held 5 minutes with under 1 % fail and 90 % of cores on the top clock tries one step up. The tuner has no temperature limit of its own: temperature is left to the fans and the thermal safety ladder, and the tuner follows the ladder. In Warn it stops climbing and steps the hottest chip down 10 MHz every 5 s; in Hot (or Danger) it steps every chip down 10 MHz every 5 s, because pinned chips do not follow the ladder's global-frequency cut. Power limit: `maxPowerW` is used up to 100 %; `0` means the board's own limit (Nano 3s `usbPowerLimitW`, default 140 W; Avalon Q 1750 W PSU limit; Mini 3 750 W). A value above the board limit is capped to it, except in BDOC, where it is allowed (Avalon Q board limit 1850 W in BDOC); in Nano 3s PSU-bypass mode `maxPowerW` is used as is. Over the limit it steps **every** chip down 10 MHz every 5 s and the voltage down one step every 10 s; each chip may then not climb above the frequency it was cut to until the voltage next changes, and the voltage search may not go above the voltage it was cut to. Climbing resumes as soon as the board is back to Normal and power is back under the limit. While the tuner is on, the separate 3s USB-C cap loop stands down. The tuner restarts its search when you change `frequency` or `goal`, not when a safety loop moves it. In `heater` the hottest chip is held at `heaterTarget` (back off above it, resume 1 °C under). Results go into `perChipFreq` for the session. When the tuner is turned off, or after a reboot, your own `perChipFreq` and `coreVoltage` are restored; the saved settings are never overwritten by the tuner.

Voltage: once every chip holds and every chip has completed a Smart Speed window since the last voltage change, the tuner runs a golden-section search over the voltages within 6 steps of the current one (3s 26 mV steps, Q and Mini 3 0.1 V steps), never above `maxVoltage` or a power-limit cut. Each measured voltage lets every chip search again before it is scored: output per watt for `efficiency`, total output for the other goals. In `heater` it steps toward `heaterTarget` instead. When the search narrows to its best voltage it settles there; it is re-checked when the hottest chip moves 5 °C from the settled value or 3 chips have stepped down since. `efficiency`, and any other goal with a power limit, needs a valid power reading; without one the voltage is left alone (`voltagePhase` = `needs a power reading`). The tuned voltage is shown in `coreVoltage` while the tuner runs.

Learned tune: when the voltage search settles and the chips have settled at that voltage, every chip's clock, the voltage and (with `ladder`) each chip's top-clock offset are saved to `/data/tna-os/tuner_profile.json`. The next time the tuner starts with the same `frequency` and `goal` and the same chip count, it starts from that tune with chips holding instead of searching from scratch.

No-pool stop (not part of the tuner): when none of your pools has been reachable for 2 minutes, mining stops: on the Nano 3s the chip power is cut, on the Q and Mini 3 the chips are held in reset with the hashboard rail still on. `noPoolStop` is `true`, and the tuner and the Nano 3s USB-C cap loop pause. When a pool connects, the chips are re-enumerated and mining resumes at your settings.

#### Pools — `stratum` object
Supports **up to 8 pools**, **V1 (stratum+tcp) and V2 (Stratum V2 / `sv2://`) mixed**,
with quota-weighted work distribution.

```json
"stratum": {
  "poolMode": 1,
  "activePoolMode": 1,
  "totalBestDiff": 31560000.0,
  "pools": [
    {
      "connected": true,
      "status": "alive",
      "protocol": "v1",
      "url": "stratum+tcp://stratum.braiins.com:3333",
      "host": "stratum+tcp://stratum.braiins.com:3333",
      "port": 3333,
      "user": "bc1q...worker",
      "pass": "x",
      "quota": 25,
      "effectiveQuota": 25,
      "poolDifficulty": 1000.0,
      "accepted": 342,
      "rejected": 0,
      "submitted": 342,
      "bestDiff": 125000.0
    }
  ]
}
```

| Pool field | Type | Notes |
|---|---|---|
| `poolMode` | int | `0` = failover, `1` = multipool (quota) |
| `pools[].protocol` | string | `"v1"` or `"v2"` |
| `pools[].status` | string | `"alive"` \| `"disconnected"` \| `"dead"` |
| `pools[].quota` | int | Configured weight |
| `pools[].effectiveQuota` | int | Live weight (redistributed when a pool dies) |
| `pools[].accepted` / `rejected` / `submitted` | int | Per-pool share counters |
| `pools[].poolDifficulty` | number | That pool's current difficulty |

> Pool index in this array is **0-based**; the UI labels pools 1-based (Pool 1 = index 0).

> **Legacy top-level mirror (cgminer-compat).** Alongside the `stratum` object, the info
> response also emits flat fields mirroring the *active* pool, kept for older cgminer-style
> clients — **prefer `stratum.pools[]`**: `stratumURL`, `stratumPort`, `stratumUser`,
> `stratumDifficulty`, `stratumEnonceSubscribe`. A single legacy fallback pool is exposed as
> `fallbackStratumURL` / `fallbackStratumPort` (default `3333`) / `fallbackStratumUser` /
> `fallbackStratumEnonceSubscribe`, with `usingFallback` (bool). These are superseded by the
> multipool `pools[]` array and normally empty/unused.

#### Per-board / per-chip — `boards[]`
Always **exactly one entry** (id `0`) on every board. The example is a Nano 3s; the per-chip arrays are as
long as the board's chip count (12, 66 or 160).

```json
"boards": [
  {
    "id": 0,
    "state": "active",
    "runtimeState": "active",
    "chips": 12,
    "frequency": 300.0,
    "hashrate": 3500.0,
    "temp1": 54.0,
    "temp2": 54.0,
    "thermalZone": "normal",
    "enabled": true,
    "faultReason": null,
    "targetFreqMhz": 300.0,
    "requestedVoltageMv": 3650,
    "voltageActual": 3648,
    "chipNonces30s": [12,11,13,12,11,12,13,12,11,12,11,13],
    "chipNonceWindowSecs": 30,
    "chipTemps": [54.5,55.1,54.8,55.3,54.9,55.0,55.2,54.7,55.1,54.8,55.0,54.9],
    "chipTempWindowSecs": 5
  }
]
```

| Board field | Type | Notes |
|---|---|---|
| `state` | string | `empty` \| `initializing` \| `active` \| `failed` |
| `runtimeState` | string | `empty` \| `initializing` \| `active` \| `failed` \| `overheatShutdown` \| `recoveryPending` \| `userDisabled` |
| `faultReason` | string\|null | e.g. `OVERTEMP_SHUTDOWN`, `ASIC_INIT_FAILURE`, `WATCHDOG_NONCE_STALL` |
| `chips` | int | Chips responding (healthy: 12 on the 3s, 66 on the Mini 3, 160 on the Q) |
| `minerModel` | string | Same as `deviceModel` |
| `frequency` / `hashrate` | number | MHz / GH/s for this board |
| `thermalZone` | string | `normal` \| `warn` \| `hot` \| `danger` |
| `chipNonces30s` | int[] | Accepted shares credited to each chip since Power ON (despite the name, not a 30 s window; the sum equals `sharesAccepted`). Use it to compare chips, not as a rate. |
| `chipTemps` | number[] | Per-chip die temps (°C) |

> **Hashboard off (Power OFF, overheat shutdown, watchdog reset):** all per-chip values —
> `chipTemps`, `chipNonces30s`, top-level `chipFrequencies` — and `chips` / `asicCount` read `0`,
> and the board 30 s counters (`nonces30s`, `rxBytes30s`, `regResponses30s`, `dropped30s`) reset.
> Fans on automatic control drop to **20 %** when the hashboard goes off and when the miner boots idle
> (re-applied every 10 s while idle); a manual fan setting is left as set.

History series for charts are not part of this response: read them from `GET /api/history/data` (§2.4).

Other top-level objects: `led` (RGB state), `solar` (solar-mining telemetry),
`immersionConfig`, `thermalThresholds`, `army`. See **Appendix A** for full field lists.

---

### 2.2 `GET /api/system/asic`
Static model capabilities + the tuning envelope (use to build a tuning UI).

```bash
curl http://<miner-ip>/api/system/asic
```
```json
{
  "ASICModel": "A3197S",
  "board": "nano3s",
  "deviceModel": "Canaan Avalon Nano 3s",
  "asicCount": 12,
  "chipsPerBoard": 12,
  "swarmColor": "orange",
  "minFrequency": 100,
  "maxFrequency": 600,
  "defaultFrequency": 100,
  "absMaxFrequency": 600,
  "frequencyOptions": [100,150,200,250,300,350,400,450,500,550,600],
  "voltageUnit": "mV",
  "minVoltage": 3100,
  "maxVoltage": 3900,
  "defaultVoltage": 3650,
  "voltageOptions": [3200,3250,3314,3350,3400,3450,3500,3550,3600,3650,3700,3750,3800,3850,3900],
  "userPresets": [ { "name": "Efficient", "frequency": 300, "voltage": 3650 } ]
}
```
On the Q and Mini 3 the voltages are in V (`voltageUnit: "V"`): Mini 3 `minVoltage` 19.5, `maxVoltage` 21.5,
`voltageOptions` `[19.5,20.0,20.5,21.0,21.5]`; Q 21.5 to 26.0 in 0.5 V steps.

`frequencyOptions` / `voltageOptions` are the suggested UI steps; any value within
`min…max` is accepted by `PATCH /api/system`. `asicCount` and `chipsPerBoard` are the chips found, `0` while the hashboard is off. `absMaxFrequency` is the normal-mode limit (BDOC allows up to 1200). Manage `userPresets` via the presets endpoints.

### 2.3 `GET /api/system/logs`
Last 100 lines of the daemon log.
```json
{ "logs": "[2026-06-06T20:08:27Z INFO ...] ...\n..." }
```

### 2.3a `GET /api/system/report` — full report for support
Returns one **encrypted** file (`application/octet-stream`; save it as `*.tnareport`) with the status, chip data and the
full miner log, also from before the last reboot. Only the TNA-OS developer can open it. Returns HTTP `503` with a plain-text
reason if it can't be made.
```bash
curl -o miner.tnareport http://<miner-ip>/api/system/report
```

### 2.4 `GET /api/history/len` and `GET /api/history/data`
`/api/history/len` returns the number of points in the 10-minute hashrate series:
```json
{ "len": 742 }
```
`/api/history/data` returns the hashrate series for charts:
```json
{
  "hashrate_1m": [3480.2, 3501.7],
  "hashrate_10m": [3480.2, 3501.7],
  "hashrate_1h": [3490.0],
  "hashrate_1d": [3495.5],
  "timestamps": [0, 1000],
  "timestamps_1m": [0, 1000],
  "timestamps_1h": [0],
  "timestamps_1d": [0],
  "timestampBase": 1794312000000
}
```
| Field | Notes |
|---|---|
| `hashrate_1m` / `hashrate_10m` / `hashrate_1h` / `hashrate_1d` | GH/s series (`hashrate_1m` is the last 60 points of `hashrate_10m`) |
| `timestamps` / `timestamps_1m` / `timestamps_1h` / `timestamps_1d` | Matching time points, ms after `timestampBase` (`timestamps` goes with `hashrate_10m`) |
| `timestampBase` | Epoch ms the time points count from |

### 2.5 `GET /api/asic/diag?chip=N` — one chip, everything
Full diagnostics for one chip (0-based). Hashboard must be on; otherwise `{"ok": false, "err": "chip out of range or hashboard off"}`. Without `?chip=` it returns `{"ok": false, "err": "missing ?chip=N"}`.
```json
{
  "ok": true, "chip": 0,
  "pinMhz": 0, "globalMhz": 300, "effectiveMhz": 318,
  "coreCounts": [1, 0, 0, 151], "clocks": [258, 276, 297, 318], "ssFailPct": 0.7,
  "tempC": 71, "pvtV": 305,
  "hashrateGhs": 291.4, "validNonces": 812, "hwErrors": 0, "staleNonces": 3, "duplicateNonces": 0,
  "nonces30s": 7,
  "engineNonces": [81, 79, 84, 80, 77, 83, 82, 80, 85, 81, 0, 0, 0, 0, 0, 0],
  "link": { "regOk": 51230, "regNoReply": 0, "regCrc": 0, "pollSilent": 0, "pollBad": 0 },
  "chipErrors": { "linkResets": 0, "fsmTimeout": 0, "dataTimeout": 0, "checkFail": 0, "startError": 0, "glitch": 0, "riError": 0 },
  "binGrade": 3,
  "workSecs": 1830
}
```
| Field | Notes |
|---|---|
| `pinMhz` | Per-chip pin (`perChipFreq`), `0` = follows `globalMhz` |
| `globalMhz` | The board frequency (`frequency` in §2.1) |
| `effectiveMhz`, `coreCounts`, `clocks`, `ssFailPct` | As the `chip*` arrays in §2.1 |
| `tempC` | Die temperature, °C (as `boards[0].chipTemps`) |
| `pvtV` | Voltage sensor value (as `chipPvtV`) |
| `nonces30s` | As `boards[0].chipNonces30s` |
| `workSecs` | As `chipWorkSecs` |
| `hashrateGhs` … `duplicateNonces` | Per-chip work counters (§2.1). `staleNonces` = nonce for a job no longer held; `duplicateNonces` = same nonce returned twice |
| `engineNonces` | Valid nonces per ntime roll step (16 slots). The chip rolls the block time forward while it searches and each nonce reports the step that found it (Canaan SDK `toast_nonce.ntime`). These are not SHA engines; the field name is kept for compatibility. Steps 0 to about 12 fill; the spread follows the roll time (reg `0x214`) and frequency |
| `link.regOk` / `regNoReply` / `regCrc` | Register reads from this chip over the chain UART: answered / no answer / answer with a bad checksum |
| `link.pollSilent` / `pollBad` | Nonce polls to this chip: no answer at all / answer corrupt (bad preamble, header or word checksum) |
| `chipErrors` | Error counters the chip control keeps for this chip: `linkResets` (chip link re-established), `fsmTimeout`, `dataTimeout`, `checkFail`, `startError`, `glitch`, `riError`. Each stops at 65535 |
| `binGrade` | The chip's factory bin grade read from its efuse; `null` if not read |

Link and error counters run since the chain was last enumerated (Power ON). The values above are illustrative.

### 2.6 `POST /api/asic/reset-counters`
Zeroes the per-chip work counters (`chipValidNonces`, `chipHwErrors`, stale, duplicate, ntime-step counts) on every chip and restarts the `chipHashrateGhs` window. Use it to compare a chip before and after a change.

---

## 3. Control endpoints (write)

### 3.1 `PATCH /api/system`
The main control endpoint. Send only the fields you want to change. Returns
`{"ok": true}`. Changes apply immediately and persist to the config file
(survive reboot).

```bash
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{"frequency": 300, "coreVoltage": 3650, "fanspeed": 80}'
```

#### Writable fields
| Field | Type | Unit | Effect |
|---|---|---|---|
| `frequency` | number | MHz | Target PLL freq. Clamped **100–600** (BDOC: **100–1200**). Triggers a managed ramp. |
| `tuner` | object | | `{ enabled, goal, maxPowerW, heaterTarget, maxVoltage, ladder }` — see the Autotuner table in 2.1. |
| `perChipFreq` | number[] | MHz | Ignored while the autotuner is on. Per-chip frequency targets, index = chip (up to `asicCount` entries). `0` = follow the global `frequency`. Non-zero clamped **100–600** (BDOC: **100–1200**); the chip ramps to its own target in 10 MHz steps (one per second) while the rest of the chain holds. Pins are applied once the global frequency has finished ramping; a change of the global `frequency` walks pinned chips with it, then back to their pin. Read the result in `chipFrequencies` / `chipSsFailPct`. |
| `autoPowerOn` | bool | | Energise the hashboard automatically at boot. Default: 3s `true`, Q and Mini 3 `false`. Reboot required (see 3.7). |
| `tiltProtection` | bool | | Mini 3 with a tilt sensor only. `true` arms the tip-over protection (the miner must be standing upright); it cuts the hashboard power when the miner leans 30° or more to either side. Default `false`. If it can't be turned on, the reply is `{"ok":false,"err":"..."}` with the reason (`no tilt sensor found`, `tilt sensor gives no reading`, `the miner is not standing upright`); any other fields in the same request are still applied. |
| `coreVoltage` | number | mV / V | Nano 3s Vcore in mV, clamped **3100–3900** (BDOC: **3100–4500**). Avalon Q string voltage in V, clamped **21.5–26.0** (BDOC: **21.5–27.0**). Mini 3 string voltage in V, clamped **19.5–21.5** (BDOC: **19.5–22.0**). |
| `fanspeed` | int | % | 0–100, immediate. Sets the manual fan setting (both pairs unless `fan1speed` is also sent). |
| `fan1speed` | int | % | Avalon Q: manual setting of the back fan pair (send together with `fanspeed`). |
| `autofanspeed` | int | | `1` → thermal-auto (fans managed by temp). |
| `poolMode` | int | | `0` = failover, `1` = multipool. |
| `pools` | array | | Full pool list — **see 3.2**. |
| `hostname` | string | | Device hostname. |
| `displayBrightness` | int | | Screen brightness 0–255, higher values are capped at 255 (`oledBrightness` does the same). |
| `oledEnabled` | bool | | Screen on / off (night mode). Saved. |
| `oledMessage` | string | | Show a message on the screen, up to 200 characters. |
| `led` | object | | `{ "r","g","b","brightness","override" }` (0–255, higher values capped at 255). The Mini 3 has no LED bar. |
| `bdocMode` | bool | | Raises the limits: frequency up to 1200 MHz, Nano 3s Vcore up to 4500 mV with no USB power cap, Avalon Q string up to 27.0 V with an 1850 W PSU limit, Mini 3 string up to 22.0 V with the same 750 W limit; single reset threshold (`bdocOverheatTemp`). Setting it `false` brings frequency, per-chip and voltage back inside the normal limits. |
| `bdocOverheatTemp` | number | °C | BDOC reset threshold (50–120). |
| `immersionMode` | bool | | Raises thermal thresholds; remaps fans to pump+radiator. |
| `immersionConfig` | object | | `{ pumpChannel, pumpSpeed, radiatorChannel, tempOffset }`. Channels `0`–`2` (a number or a numeric string; other values are ignored), `pumpSpeed` 0–100, `tempOffset` 0–50. |
| `overheat_temp` | number | °C | Normal-mode danger threshold. Clamped **50–120**. |
| `ignoreTempSensorFault` | bool | | Keep mining if the NTC probe faults (use with care). |
| `solar` | object | | Solar integration config (see Appendix A). |
| `pidTargetTemp` | number | °C | Fan-PID target temp (thermal-auto mode). Clamped **40–90**. |
| `pidP` / `pidI` / `pidD` | number | | Fan-PID gains (thermal-auto mode). Defaults `5` / `0.2` / `0`. The controller adds on top of the 20 % minimum, so fans start responding as soon as the hottest chip passes `pidTargetTemp`. |
| `psuBypass` | bool | | Enable PSU-bypass mode (external DC injection vs USB-C PD). |
| `bypassVoltage` | number | V | Injected voltage for bypass mode. Clamped **26–30**. |
| `usbPowerLimitW` | number | W | Nano 3s USB-C PD power cap. Clamped **30–200**, default 140. Not used in bypass or BDOC. |
| `oledRotation` | int | | Screen rotation in quarter turns: `0`, `1` (90°), `2` (180°), `3` (270°). Not used on the Mini 3. |

> **Verify writes** by re-reading `GET /api/system/info`. `PATCH` returns `{"ok":true}` for any valid JSON object (out-of-range values are clamped, unknown fields ignored). It returns `{"ok":false,"err":"bad json"}` when the body is not a JSON object, and `{"ok":false,"err":"..."}` when `tiltProtection` is refused.
>
> **Persistence:** every writable setting is loaded from the saved config at boot, before
> the hashboard is powered, so `GET` returns your saved values whether the miner is idle or hashing.
> A miner with BDOC or immersion saved boots **in** that mode.

### 3.2 Configuring pools (V1 + V2)
Send the **full** pool list in one `PATCH`. Up to 8 pools; mix V1 and V2 freely.

```bash
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{
    "poolMode": 1,
    "pools": [
      { "url": "stratum.braiins.com", "port": 3333, "user": "bc1q...w1", "pass": "x", "quota": 50, "protocol": "v1" },
      { "url": "stratum.braiins.com","port": 3333, "user": "acct.worker","pass": "x", "quota": 25, "protocol": "v1" },
      { "url": "stratum.braiins.com","port": 3333, "user": "",           "pass": "x", "quota": 25, "protocol": "v2",
        "sv2Key": "<pool-sv2-authority-key>" }
    ]
  }'
```

| Pool field | Type | Notes |
|---|---|---|
| `url` | string | Host **without** scheme (the firmware adds it). |
| `port` | int | Pool port. |
| `user` | string | Worker/username (pool-specific). |
| `pass` | string | Password (use `"x"` if the pool ignores it). |
| `quota` | int | Relative weight in multipool (`poolMode:1`). |
| `protocol` | string | `"v1"` (stratum+tcp) or `"v2"` (Stratum V2). |
| `sv2Key` | string | **V2 only** — the pool's SV2 authority public key (get it from your pool's docs). Stored as `sv2://host:port/<key>`. |

Notes:
- `poolMode: 0` (failover) mines the first alive pool, falling back on disconnect.
- `poolMode: 1` (multipool) splits work by `quota`; if a pool dies its quota is
  redistributed to the survivors.
- A worker that the pool doesn't recognise yields rejects (e.g. `SNotAuthorized`) —
  that's a pool-account/worker-name issue, not a miner bug.

### 3.3 `POST /api/presets` and `DELETE /api/presets/:name`
Named frequency/voltage pairs (shown in `/api/system/asic` → `userPresets`).
```bash
curl -X POST http://<miner-ip>/api/presets \
  -H "Content-Type: application/json" \
  -d '{"name":"Efficient","frequency":300,"voltage":3650}'

curl -X DELETE "http://<miner-ip>/api/presets/Efficient"
```
`frequency` and `voltage` accept decimals (the Avalon Q and Mini 3 voltage is in V, e.g. `24.5`). Returns `{"ok":true}`, or `{"ok":false,"err":"..."}` (`missing frequency`, `missing voltage`, `not found` on delete miss).

### 3.3a `POST /api/tuner/unlock`
Unlocks the autotuner until the next reboot.
```bash
curl -X POST http://<miner-ip>/api/tuner/unlock \n  -H "Content-Type: application/json" -d '{"code":"<unlock code>"}'
```
Returns `{"ok":true}` or `{"ok":false,"err":"wrong code"}`. Until it succeeds, `PATCH` with `tuner.enabled: true` is ignored.

### 3.4 `PATCH /api/thermal/thresholds`
Tune the thermal ladder.
```bash
curl -X PATCH http://<miner-ip>/api/thermal/thresholds \
  -H "Content-Type: application/json" \
  -d '{
    "normal":    { "warn": 80, "hot": 85, "danger": 90 },
    "immersion": { "warn": 85, "hot": 87, "danger": 90, "offset": 15 },
    "bdoc":      { "bdocOverheat": 95 },
    "rebootCooldown": 50
  }'
```
All sub-objects optional. `bdocOverheat` clamps 50–120 °C, `rebootCooldown` 20–80 °C. `"hbTempTrip": true|false` is also accepted (hashboard temperature trip). Returns `{"ok":true}` or `{"ok":false,"err":"bad json"}`.

### 3.5 `POST /api/board/0/{action}`
Per-board control. Board id is **0** (the only board).
```bash
# Re-enumerate the board (200 ms reset pulse, re-inits all chips)
curl -X POST http://<miner-ip>/api/board/0/reset

# Disable: stop hashing, chips held in reset (rail stays on) / enable: re-enumerate and mine.
curl -X POST http://<miner-ip>/api/board/0/enable \
  -H "Content-Type: application/json" -d '{"enabled": false}'

# Per-board frequency override
curl -X POST http://<miner-ip>/api/board/0/frequency \
  -H "Content-Type: application/json" -d '{"override": true, "mhz": 300}'
```

### 3.6 `POST /api/system/power` — hashboard ON / OFF (no reboot)
Energise or de-energise the hashboard while the control board, UI, network and telemetry stay up.
This is the idle-gate power control — the miner boots idle on the Q and Mini 3 (energise deliberately) and
straight into hashing on the 3s (`autoPowerOn` default: 3s ON, Q and Mini 3 OFF).
```bash
curl -X POST http://<miner-ip>/api/system/power -H "Content-Type: application/json" -d '{"on": true}'   # Power ON
curl -X POST http://<miner-ip>/api/system/power -H "Content-Type: application/json" -d '{"on": false}'  # Power OFF
```
- **Power ON** — energise the hashboard and start mining (~15 s). Voltage and frequency both
  restart from their safe floor and ramp back up to your configured values, exactly as they do on
  a cold boot — so expect `frequency` / `coreVoltageActual` to climb for a few seconds before
  hashrate returns to its pre-OFF level. Pools connect with a **fresh session** at Power ON
  (subscribe, difficulty, job — like a cold boot).
- **Power OFF** — stop mining and de-energise the hashboard. The chips are parked and the rail
  is cut within a few seconds. **All pool connections are closed** and stay
  closed while the board is off — expect every `stratum.pools[].connected` to read `false` until
  the next Power ON. The control board, UI, network and telemetry stay fully online — only the
  hashboard and its pool traffic go off. Fans on automatic control drop to 20 %.
- **Avalon Q: leave the hashboard off for a few minutes before Power ON.** A Power ON within
  roughly 2–3 minutes of a Power OFF can fail to find the chips (`asicCount` 0, board `failed`).
  A cold boot or a control-board reboot followed by Power ON always works.
- Every OFF arms a 6 s safety check that cuts the rail if the mining loop failed to. It stands down
  when a newer power command arrives.
- After Power ON, `hashRate` reflects only the time since Power ON. `hashRate_1h` / `hashRate_1d` keep
  idle time as zero.

### 3.7 `POST /api/system/restart` and `POST /api/system/reboot` — full control-board reset
Both endpoints do the **same** thing: a **full reboot of the control board** (a complete reset, not
just the mining process), ~60–90 s downtime.

```bash
curl -X POST http://<miner-ip>/api/system/reboot
```
Response: `{"ok":true,"msg":"rebooting (full control-board reset)"}`.

A reboot is **required** for boot-time settings such as `autoPowerOn` to take effect.

> `POST /api/system/power-cycle` exists but returns `{"ok":false,...}` and is not supported — use
> `power` (OFF/ON) for the hashboard rail, or `reboot` for the whole control board.

### 3.8 `POST /api/system/ping`
Ping a host from the miner (handy for testing pool reachability).
```bash
curl -X POST http://<miner-ip>/api/system/ping \
  -H "Content-Type: application/json" -d '{"target":"stratum.braiins.com"}'
```
```json
{ "success": true, "rtt": 24.8 }
```
Accepts `target` or `host`; stratum/sv2 URL prefixes are stripped automatically.
`{"success": false, "rtt": 0.0}` if unreachable.

### 3.9 `POST /api/wifi/configure`
Set WiFi credentials (used from the captive setup AP when `apMode: true`).
```bash
curl -X POST http://<miner-ip>/api/wifi/configure \
  -H "Content-Type: application/json" -d '{"ssid":"MyNet","password":"MyPassword"}'
```
Validates `ssid` non-empty and `password` ≥ 8 chars, then saves and reboots.
Returns `{"ok":true,"msg":"credentials saved, rebooting"}` or `{"ok":false,"err":"..."}`.

> **Setup flow:** a freshly-flashed/un-provisioned miner broadcasts AP `TNA-Setup` at
> `192.168.4.1`. Connect, open the UI (or POST here), and it reboots onto your network.

### 3.10 `POST /api/system/ota` and `GET /api/system/ota` — firmware update over the network
Installs a newer TNA-OS Canaan release straight from the TNA web flasher. The miner fetches the
image itself; only free releases can be installed this way.

```bash
curl -X POST http://<miner-ip>/api/system/ota \
  -H "Content-Type: application/json" -d '{"version":"v0.6.0-Nano3s"}'
```
`version` is the release name exactly as the flasher lists it (`vX.Y.Z-Nano3s`, `vX.Y.Z-Q` or `vX.Y.Z-Mini3`).
Response: `{"ok":true,"version":"v0.6.0-Nano3s"}` when the update has started, or
`{"ok":false,"err":"..."}` (for example when an update is already running).

Then poll `GET /api/system/ota` (about once a second):
```json
{ "state": "downloading", "version": "v0.6.0-Nano3s", "message": "Downloading v0.6.0-Nano3s",
  "received": 12582912, "total": 45645824, "updated": 1794312000,
  "current": "0.5.7", "board": "nano3s", "rootfsRev": 1 }
```

| `state` | Meaning |
|---|---|
| `idle` | No update since boot |
| `checking` | Looking the release up on the flasher |
| `downloading` | Downloading the image; `received` / `total` in bytes |
| `verifying` | Comparing the image with this miner's flash |
| `ready` | Verified; the miner is stopping hashing |
| `writing` | Writing the app partition. **Do not power off** |
| `rebooting` | Written; the miner is rebooting into the new version |
| `error` | Not installed; `message` says why |

What it checks before writing anything: the image header and partition checksums, that it is built
for this board, that it is newer than the running version, and that the kernel, cpu1 system, boot
loaders (same bytes as on this miner's flash) and root filesystem revision are unchanged. If any of
those differ, it stops with `state: "error"` and a message that the release needs the USB flasher.
Only the app partition (miner, cpu1 code, web UI) is rewritten; `/data` (settings, pools, WiFi, SSH
keys, best difficulty, learned tune) is never touched.

If the miner fails before writing (for example a busy mount), nothing is changed and the hashboard is
left off: send Power ON to resume. A failure or power cut during `writing` needs the USB flasher.

> Like every other endpoint this needs no login (see §0), so anyone on your network can start an
> update, but only to a newer, free, official release for this board.

### 3.11 Air filter counter — `POST /api/system/filter/reset`
The miner counts the minutes it has spent mining (hashboard on and hashing) since the air filter was
last cleaned. **120,000 minutes = 100 %**, the same scale as the stock firmware. The count is kept
in `/data`, survives reboots and updates, and is saved every 10 minutes.

`GET /api/system/info` fields:

| Field | Type | Meaning |
|---|---|---|
| `filterMinutes` | int | Mining minutes since the last reset |
| `filterPercent` | float | `filterMinutes` ÷ 120,000 × 100, one decimal; can pass 100 |
| `filterFullMinutes` | int | `120000` |
| `filterResetAllowed` | bool | `true` from 50 % |

Reset after cleaning the filter (works from 50 %, like stock):
```bash
curl -X POST http://<miner-ip>/api/system/filter/reset
```
Response: `{"ok":true,"filterMinutes":0,"filterPercent":0.0}`, or below 50 %
`{"ok":false,"err":"filter reset is available from 50 % (now 12.3 %)"}`.

### 3.12 Find Me — `POST /api/system/locate`
Flashes the screen ("FIND ME") and the LED bar (3s and Q) for 60 s, and on the Nano 3s and Mini 3 also beeps. It works
with the screen turned off. Body `{"on":true}` starts it, `{"on":false}` stops it early.
Response: `{"ok":true,"locateActive":true,"locateSeconds":60}`.
`GET /api/system/info` shows `locateActive` and `locateSecondsLeft`.

### 3.13 Sounds (Nano 3s and Mini 3) — `POST /api/sound/test`, `POST /api/sound/silence`
The Nano 3s and Mini 3 have a buzzer; the Avalon Q has none (`soundAvailable: false`, nothing plays).
`GET /api/system/info` returns `soundAvailable` and `sound`, the saved settings (all `true` by
default):

| Key | Plays when |
|---|---|
| `enabled` | Master switch for everything below (Find Me always sounds) |
| `boot` | Hashing starts after boot (Morse "BTC") |
| `poolLost` | No pool for 60 s, then every 5 min |
| `poolRestored` | A pool comes back after `poolLost` played |
| `netLost` | No IP address for 30 s, then every 5 min |
| `warn` | Entering the Warn thermal zone |
| `hot` | In the Hot zone, every 30 s |
| `danger` | In the Danger zone, continuously |
| `fanStall` | Fan at 0 RPM for 10 s while driven, then every 30 s |
| `tilt` | Mini 3: tip-over protection tripped; a siren without a break until it is silenced or the miner is rebooted |
| `boardFault` | The hashboard goes to `failed` |
| `blockFound` | A share beats the network difficulty |
| `filterFull` | Air filter counter at 100 %, once a day |

With the screen off (`oledEnabled: false`, night mode) only `danger`, `fanStall`, `tilt` and Find Me sound.

Change settings with `PATCH /api/system` and `{"sound":{"hot":false}}` (only the keys you send
change). Play one sound: `POST /api/sound/test` with `{"sound":"warn"}` (any key above, or
`findMe`). Quiet the alarms sounding now until their problem clears: `POST /api/sound/silence`.

### 3.14 Heat presets (Mini 3) — `POST /api/heat-modes`
Saves the three presets the touch pad switches between. Always send all three, in pad order.
```bash
curl -X POST http://<miner-ip>/api/heat-modes \
  -H "Content-Type: application/json" -d '{"modes":[
    {"name":"ECO","frequency":250,"voltage":19.5},
    {"name":"MEDIUM","frequency":350,"voltage":20.5},
    {"name":"HIGH","frequency":450,"voltage":21.5}]}'
```
`name` up to 12 plain characters (stored in capitals), `frequency` 100–600 MHz, `voltage` 19.5–21.5 V. Returns
`{"ok":true}` or `{"ok":false,"err":"..."}`; values outside the limits are refused, not clamped.
Saving does not change what the miner is running. To run a preset, `PATCH /api/system` with its `frequency` and `coreVoltage`. Read them back in `heatModes` (§2.1).

---

## 4. Legacy monitoring-tool compatibility (port 4028 and `POST /api`)

Farm and monitoring tools read miners with the classic cgminer command format. TNA-OS answers
those commands so such tools can show the miner. This is read-only: nothing can be changed this way.
Two ways in, same answers:

- **TCP port 4028** — the port these tools use. Send the JSON command, read the reply, the
  connection closes:
  ```bash
  echo '{"command":"summary"}' | nc <miner-ip> 4028
  ```
- **HTTP `POST /api`** on port 80:

```bash
curl -X POST http://<miner-ip>/api -H "Content-Type: application/json" \
  -d '{"command":"summary"}'

# multiple commands with '+'
curl -X POST http://<miner-ip>/api -d '{"command":"summary+pools+devs"}'
```

Supported commands: **`version`**, **`summary`**, **`devs`**, **`pools`**, **`stats`**.
Unknown commands return a generic `STATUS: S` OK envelope. Responses follow the
cgminer `{ "STATUS":[...], "<SECTION>":[...], "id":1 }` shape, e.g.:
```json
{ "summary": [ { "STATUS":[{"STATUS":"S","Code":11,"Msg":"Summary"}],
  "SUMMARY":[{"Elapsed":459,"GHS 5s":3500.0,"GHS av":3500.0,"Accepted":172,
              "Rejected":0,"Hardware Errors":0,"Temperature":54.0}], "id":1 } ] }
```
> `MHS 5s` in `devs` is GH/s × 1000. `GHS *` fields are already GH/s.

Limits (use the HTTP API above for the full picture):
- `GHS 5s` and `GHS av` are both the current `hashRate`.
- `pools` lists one pool (the first configured), always `"Alive"`, with the whole machine's
  accepted/rejected totals. Use `stratum.pools[]` in `/api/system/info` for every pool.
- `devs` reports one device, always enabled.
- `stats` gives `Type`, `chain_acn1` (chip count), `temp1` and `GHS 5s`.

---

## 5. Stub endpoints
Present for UI/tooling compatibility; features not active on this hardware:
| Endpoint | Response |
|---|---|
| `GET /api/army/status` | `{ "mode":0, "enabled":false, "port":2121, "connectedSoldiers":0, "totalSoldierHashrate":0.0 }` |
| `GET /api/army/soldiers` | `[]` |
| `GET /api/stratum_proxy/status` | `{ "running": false }` |
| `GET /api/stratum_proxy/clients` | `[]` |
| `GET /api/alert/info` | `{ "enabled": false }` |
| `GET /api/influx/info` | `{ "enabled": false }` |
| `GET /api/otp/status` | `{ "enabled": false }` |

---

## 6. Integration recipes

### Home Assistant
```yaml
sensor:
  - platform: rest
    name: "Nano3s Hashrate"
    resource: http://192.168.1.32/api/system/info
    value_template: "{{ (value_json.hashRate_10m / 1000) | round(2) }}"
    unit_of_measurement: "TH/s"
    scan_interval: 10
  - platform: rest
    name: "Nano3s Temp"
    resource: http://192.168.1.32/api/system/info
    value_template: "{{ value_json.temp }}"
    unit_of_measurement: "°C"
    scan_interval: 10
```

### Poll + control (Python)
```python
import requests
BASE = "http://192.168.1.32"

s = requests.get(f"{BASE}/api/system/info").json()
print(f"{s['hashRate_10m']/1000:.2f} TH/s  {s['power']:.0f}W  {s['temp']}°C  "
      f"A:{s['sharesAccepted']} R:{s['sharesRejected']}")
for p in s["stratum"]["pools"]:
    print(f"  {p['protocol']} {p['url']} q{p['quota']} {p['status']} "
          f"A:{p['accepted']} R:{p['rejected']}")

# apply a preset
requests.patch(f"{BASE}/api/system", json={"frequency": 300, "coreVoltage": 3650})
```

### curl cookbook
```bash
HR=http://MINER/api/system/info
curl -s $HR | jq '.hashRate_10m/1000'                 # TH/s
curl -s $HR | jq '.boards[0].chipTemps'               # per-chip temps
curl -s $HR | jq '.stratum.pools[] | {url,protocol,status,accepted,rejected}'
curl -s $HR | jq '{th:(.hashRate_10m/1000), w:.power, c:.temp, rpm:.fanRpm}'
```

---

## 7. Gotchas (read this)
- **Single board.** `boards[]` always has one entry (id 0); `asicCount` is 12 (3s), 66 (Mini 3) or 160 (Q).
- **The voltage unit depends on the board.** Nano 3s mV (`coreVoltage: 3650` = 3.65 V), Q and Mini 3 V (`24.5`). Check `voltageUnit`.
- **Hashrate is GH/s.** Divide by 1000 for TH/s. Use `hashRate_10m` for a stable figure.
- **Multipool hashrate is noisy short-term.** Per-pool share counts settle to the quota
  ratio over minutes, not seconds.
- **Pools array is 0-indexed; the UI shows 1-based.** Pool 1 in the UI = `pools[0]`.
- **Stratum V2 pools** need `protocol:"v2"` + `sv2Key`. SV2 accepts are reported by the
  pool in **batches**, so `accepted` ticks up in steps, not per share.
- **No SoC die-temp field.** Use `airInTemp` (intake air), `airOut1Temp` / `airOut2Temp` /
  `airOutTemp` (hashboard, Q and Mini 3), and `tMax` / `boards[0].chipTemps` (ASIC die, hashing only).
- **Writes are fire-and-forget** → always re-GET to confirm.
- **`restart` == `reboot`** here (both full reboot). There is no daemon-only restart and
  no `power-cycle`.
- **Monitoring tools** that speak the classic cgminer format can read the miner on TCP port
  4028 (§4).
- **AP/setup mode:** if `apMode:true`, configure WiFi via `/api/wifi/configure` first.

---

## Appendix A — Advanced / diagnostic fields

These appear in `GET /api/system/info` but most apps can ignore them. Listed for
power users and deep tooling.

**PSU / PD internals:** `psuVoltageV`, `psuCurrentA`, `psuWatts`, `psuFault`,
`psuFaultCode`, `psuStatus0`, `psuStatus1`, `minPower`, `maxPower`, `vcoreV`, `vcoreMv`.

**Control board:** `cpuLoad1m`, `cpuLoad5m`, `cpuLoad15m`, `cpuFreqMhz` (= `cpu0FreqMhz`), `cpu1FreqMhz`,
`ramTotalMb`, `ramUsedMb`,
`freeHeap`, `freeHeapInt`.

**Diagnostic temps:** `oTemp` (alias of `boardProbeTemp`, `-273` when flagged stuck),
`boardProbeStuck` (Nano 3s dead-NTC flag). `iTemp`, `tMax`, `tAvg` are documented under
**Temperature**.

**Per-board diagnostics (`boards[]`):** `nonces30s`, `rxBytes30s`, `regResponses30s`,
`dropped30s`, `connector`, `sensorFault`, `freqOverride`, `freqOverrideMhz`,
`voltageActual`, `attempt`, `asicModel`, `chipsPerBoard`, `domains`, `domainSize`, `uartPath`, `uartBaud`, `resetGpio`.

**LED (`led`):** `r`, `g`, `b`, `brightness`, `override` (all 0–255 / bool).
Writable via `PATCH /api/system` `{"led":{...}}`. With `override:true` the bar shows the fixed
`r/g/b` colour. With `override:false` it shows the thermal-zone colour (green/amber/orange/red) —
and `brightness` **still** applies, so you can keep the thermal colours but dim them. The DANGER
(red) state is always full brightness regardless of `brightness` — it's a safety signal.

**Solar (`solar`):** `enabled`, `pvPower`, `batterySoc`, `batteryV`, `acLoad`,
`chargerState`, `source`. Config via `PATCH /api/system` `{"solar":{...}}`
(`protocol`, `modbusHost`, `modbusPort`, `vedirectDevice`).

**Display / UI:** `oledEnabled` (bool), `oledBrightness` (= `displayBrightness`),
`defaultTheme` (`"dark"`), `swarmColor` (UI accent, `"orange"`), `invertfanpolarity`
(`0`/`1`, fan PWM polarity).

**Ping fields (always `0`):** `recentpingloss`, `lastpingrtt`, and `stratum.pools[].pingRtt` /
`pingLoss`. They are not filled in; `POST /api/system/ping` returns its result directly (§3.8).

**Aliases / fixed-value stubs:** `activeBoards` (`1` once the hashboard controller has started, `0` before), `vrFrequency` (`0`), `hashRateTimestamp` (`0`), `proxyDifficulty`
(`10000`), `stratum.pools[].poolDiffErr` (`false`), `stratumPort` (`0`), `stratumDifficulty` (as `poolDifficulty`),
`minPower` (`0`), `shutdown` (`false`), `otp` (`false`), `lastResetReason` (`"PowerOn"`), `jobInterval` (`20`),
`tachWarmingUp` (`false`), `ledRed` / `ledGreen` / `buttonIp` (`false`), `flipscreen` / `invertscreen` /
`autoscreenoff` / `invertfanpolarity` (`0`).

**`stratum_keep`** (`0`/`1`, writable) — TCP keepalive on the pool sockets. Default `1`.
When on, an idle pool connection is probed after 60 s idle, then every 20 s up to 3 times,
so a silently-dropped connection is detected in about 2 minutes instead of at the next
share submit. Applies at the next pool connect; toggling it does not disturb a live
connection. Persisted in `[miner] stratum_keepalive`.

**Other:** `army`, `immersionConfig`, `thermalThresholds` (with `hbTempTrip`), `perChipSpd` (developer test value, writable, leave alone). (Fan-PID fields `pidTargetTemp`/`pidP`/
`pidI`/`pidD` and `oledRotation` are active — writable, see **3.1**.)

---

## Appendix B — Thermal behaviour (reference)

| Zone | Trigger (normal mode, default) | Action |
|---|---|---|
| Normal | < warn | — |
| Warn | ≥ 80 °C | Fans → 100 % |
| Hot | ≥ 85 °C | Fans 100 % + step frequency down |
| Danger | ≥ 90 °C | Chips held in reset and hashboard power cut (as Power OFF); `powerState` goes to `idle`. Press Power ON once cooled. |

Hysteresis applies before exiting a zone. **Immersion mode** raises thresholds and
remaps fans to pump+radiator. **BDOC mode** disables the warn/hot ladder (single
`bdocOverheatTemp` reset) and removes V/F clamps — full manual control. Thresholds are
editable via `PATCH /api/thermal/thresholds`.
