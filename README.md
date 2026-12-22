# TNA-OS Canaan

### The firmware your Avalon was supposed to ship with.

**Version 0.6.0** · Avalon Nano 3s · Avalon Q · Avalon Mini 3 · Free, with a 2 % dev fee

---

Stock firmware treats your miner like an appliance. TNA-OS treats it like a **machine you
own.**

It rips out the stock software down to the metal and rebuilds the whole thing — the mining
engine, the dashboard, the network stack, the safety system — into one fast, modern,
self-hosted operating system. No cloud account. No phone-home. No leash. It boots straight
into a slick web control centre served **by the miner itself**, and it answers to nobody but
you.

One firmware. Three machines. Total control.

> **⚡ Flash it now → [TNA Flasher](https://lnbits.molonlabe.holdings/tnaflasher/public)**
> · 📊 [Nano 3s engineering report](https://github.com/CryptoIceMLH/Nano3S)
> · 📊 [Avalon Q engineering report](https://github.com/CryptoIceMLH/AvalonQ)

> **🧪 Honest heads-up:** TNA-OS Canaan is under active, ongoing development. The core mining,
> monitoring, pool, power and safety features below are solid and in daily use — but anything
> tagged **🧪 experimental** is still being hardened and may change or misbehave build to build.
> The hype is real; where something's still cooking, it says so.
>
> **🧪 Avalon Mini 3 support is new and experimental.**

---

## This is what control feels like

**160 hash chips. All the power in your hands.**
The Avalon Q packs 160× A3197S — **24,320 cores and 194,560 SHA-256 hashing units** of muscle. TNA-OS
gives you full control of the chain: global frequency, voltage and presets — plus
**🧪 per-ASIC tuning** to walk a single chip to its own clock while the rest hold steady, and a
**🧪 per-chip Autotuner** that does it for you.
Balance a board. Nurse a weak die. Push a strong one. This is control stock firmware won't
even show you.

> 🧪 **Per-ASIC tuning — manual and the Autotuner — is experimental.** Setting a chip's clock by
> hand, and the Autotuner that does it for you, are two halves of the same work-in-progress:
> the capability is live and genuinely powerful, but still being hardened build to build.
> **Global frequency, voltage and presets are the rock-solid, everyday path**; treat per-chip
> tuning (manual or auto) as the bleeding edge.

**Sub-second telemetry. Watch every core breathe.**
Live hashrate. Per-chip die temperatures. Per-chip health. Four independent fan tachometers
on the Q, each read live. Power draw, efficiency in J/TH, share counts per pool — refreshed
**every second**, smoothed across 1-minute, 10-minute, hourly and daily windows, and drawn
straight onto built-in history charts. No external logger. No spreadsheet. Just open a
browser and *see everything.*

**Stratum V2, native.**
Run up to **8 pools at once** — V1 and V2 side by side. Failover that catches a dead pool
without dropping a beat, or quota-weighted multipool that splits your hashpower exactly how
you want and instantly redistributes it when a pool falls over. Modern protocol, modern
routing, zero compromise.

**Kill the rail. Bring it back. No reboot.**
Cut power to the hashboard and the *brain stays alive* — dashboard, network, telemetry, all
still up. Bring it back and watch voltage and frequency ramp from a safe floor and reconnect
to your pools with a fresh session, automatically. Instant on/off for the part that burns
watts, zero downtime for the part that runs the show.

**A safety system that never sleeps.**
A layered thermal ladder that ramps the fans, then steps the clock down, then slams the board
into reset before anything cooks. A hardware watchdog that resurrects a stuck board on its
own. A PID fan controller holding your target temperature to the degree. Immersion-cooling
mode for the tank builds. It's engineered to run **unattended, for months, and not care.**

**Built for Bitcoin.**
Point a pool at non-Bitcoin SHA-256 work and TNA-OS catches it straight from the chain's own
network difficulty. Checked *per pool*, so a decoy can't sneak past. Your miner keeps running
at full speed, but while a shitcoin pool is connected the dev fee is 4 % instead of 2 %, and a
small 😢 on the screen and dashboard says why. Mine Bitcoin and you'll never see it.

**Open to everything. Owned by you.**
A clean REST/JSON API on the same address as the dashboard. A cgminer-compatible endpoint so
your existing tools just work. Home Assistant in three lines of YAML.
And the whole thing runs **100% local** — pull the internet cable and it keeps right on
mining and reporting.

**Update in one click. No cable.**
From 0.5.0 the miner updates itself: a newer release shows up on the System page, you press
**Install**, and it downloads, checks and installs it, then reboots, in about two minutes. Your
settings, pools and WiFi stay put. The USB flasher is still there for first installs and recovery.

**Runs on your phone.**
Every page is laid out for a phone too: a ☰ menu, cards sized to their content, one-column
settings with full-size buttons. Check on the miner or change its pools from the sofa.

---

## Three machines, one brain

| | **Avalon Nano 3s** | **🧪 Avalon Mini 3** | **Avalon Q** |
|---|---|---|---|
| Hash chips | 12× A3197S | 66× A3197S | 160× A3197S |
| Cores (152 per chip) | 1,824 | 10,032 | 24,320 |
| SHA-256 hashing units (8 per core) | 14,592 | 80,256 | 194,560 |
| Power | USB-C PD (140 W limit, settable up to 200 W) | Mains PSU (750 W limit) | Mains PSU (1750 W limit) |
| Voltage setting | 3100–3900 mV core voltage | 19.5–21.5 V string | 21.5–26.0 V string |
| Screen | Colour LCD | 22 × 13 LED matrix, two touch pads | OLED |
| Network ([supported dongles](#3--get-it-online-wifi-or-wired)) | WiFi dongle or USB Ethernet | WiFi dongle | Ethernet port or WiFi dongle |
| Sounds | Yes | Yes | No buzzer |
| At boot | Starts mining | Idle until Power ON | Idle until Power ON |

Same firmware. Same dashboard. Same API. Same controls. All three are built **from the same
source**; the only things that differ are the parts and limits of each machine. Learn one, you
know them all.

---

## Free, with a 2 % dev fee

TNA-OS is free to install. In return, **2 % of mining goes to the TNA-OS developer**: the
developer's pool takes part in the normal pool rotation with a 2 % quota, and your pools share
the other 98 % by your own quotas. Nothing else changes: your pools, quotas, failover and settings
work exactly as before, and idle time costs nothing.

- **Always visible.** The Pools card on the dashboard shows "Dev fee 2 % → TNA-OS" with the
  fee's live hashrate and share count, and the API reports the same (`devFeePct`,
  `devFeeState`, `devFeeHashrate`, `devFeeShares`).
- **Fixed.** The fee has no settings, cannot be changed or switched off, and is not one of
  your 8 pool slots.
- **Solo miners:** a block found during a dev-fee turn belongs to the developer's pool. That
  is 2 % of your mining time, so 2 % of your block chances.
- **One anonymous worker per miner.** Each miner shows on the developer's pool as its own
  worker: `df` + `3s`/`m3`/`q` + the firmware version without dots + a random 6-character ID (for
  example `df3s056o47umf` on 0.5.6). The ID is made once from random data
  (nothing from your hardware, network or wallet) and is kept across firmware updates, so the
  developer can see how many miners run TNA-OS and nothing about who owns them.
- **Backup pool.** If the developer's main pool (ViaBTC) can't be reached, the fee switches to a
  backup pool (Braiins) and goes back to the main pool once it is reachable again.
- **Blocking it does not give the time back.** If neither of the developer's pools can be
  reached, the dev-fee turns still happen and that work is lost, and the dashboard says
  **"Dev Fee blocked. You are cheap!"**
- **4 % while mining a shitcoin.** TNA-OS is Bitcoin firmware. If any connected pool serves
  work that is not Bitcoin mainnet (see the shitcoin detector below), the dev fee is **4 %**
  of the whole machine instead of 2 %, for as long as that pool is connected. The miner is
  not throttled. The dashboard shows "Dev fee 4 % (shitcoin detected)" and `devFeePct`
  reports `4`. It drops back to 2 % as soon as no connected pool serves non-Bitcoin work.

### Shitcoin detector

Every pool job carries `nbits`, the network difficulty of the chain being mined. It sits inside
the hashed block header, so a pool cannot fake it without its own blocks being rejected.
Bitcoin's network difficulty is far above every other SHA-256 chain (BCH, BSV, alts, testnet,
signet). TNA-OS flags a pool once it sends **10 jobs in a row below 100 T** network
difficulty; one Bitcoin-grade job clears the flag. Each pool is checked on its own, so a
small-quota Bitcoin pool cannot hide a shitcoin pool. While a flagged pool is connected:
- the dev fee is 4 % instead of 2 % (above),
- the dashboard shows a small "😢 Shitcoin detected · dev fee 4 %" line above the hashrate
  chart, and the OLED shows a shitcoin frame once per page rotation.

---


# User Manual

Everything below is the practical, do-it guide. Skim the headers, jump to what you need.

## Getting started

### 1 · Flash the firmware

Flash your miner straight from your browser — no command line needed:

**👉 [TNA Flasher — lnbits.molonlabe.holdings/tnaflasher/public](https://lnbits.molonlabe.holdings/tnaflasher/public)**

First, grab your self a USB A male cable (other end depends on you pc)
On Windows, the browser can only claim the miner if the WinUSB driver is bound to 29F1:0230. If the Flash step can't find the device: install <a href="https://zadig.akeo.ie/" target="_blank">Zadig</a>, select the 29F1:0230 device, choose WinUSB, and click Replace/Install Driver — once. macOS and Linux need no driver step.

Then put the miner into flashing (BOOT) mode:
1. Power the miner **off**.
2. Hold the small recovery button next to the USB port on Q or in the pin hole for nano3s.
3. Keep holding it and connect the USB cable to your computer.
4. Power the miner **on**, then release the button after about 2 seconds.
5. Open the TNA Flasher, pick the image for **your board**, and follow the steps.
6. The miner reboots itself- when it does power off 
7. Remove your usb cable
8. insert wifi dongle or network cable
9. Power you miner on

> **Always flash the image that matches your board** — Nano 3s, Avalon Mini 3 and Avalon Q are
> different images.

> **From 0.5.0 on, most updates don't need the cable:** System → Firmware updates → **Install**
> downloads and installs a newer release over the network. You only need the USB flasher for the
> first install of 0.5.0, for releases that say they need it, or to recover a miner.

### 2 · Find your miner

- On first boot the miner pulls an IP address from your router automatically.
- Get that address from your router's device list, or just read it off the miner's
  screen.
- Open **`http://<miner-ip>/`** in any browser. That's your dashboard.

### 3 · Get it online (WiFi or wired)

**Wired:** the Avalon Q has a network port. The Nano 3s can use a **TP-Link UE306** USB Ethernet
adapter (ASIX AX88179) in its USB port instead of the WiFi dongle. Plug in the cable and the
miner gets its address from your router, also on a fresh install, with no setup network. Skip the
rest of this step. The Avalon Mini 3 uses a WiFi dongle.

**WiFi:** a fresh miner with a WiFi dongle broadcasts its own setup network:
1. Connect your phone or laptop to the **`TNA-Setup`** WiFi network.
2. A pop up should open on mobile devices, For pc open  `http://192.168.4.1/`.
3. Enter your home WiFi name and password.
4. The miner saves them and reboots onto your network. Done.

**Supported WiFi dongles** (all three miners). Go by the **chip**, not the brand: sellers often change the
chip inside the same model.

| Dongle chip | Usually sold as | WiFi |
|---|---|---|
| **RTL8723DU** | the adapter Canaan ships | 2.4 GHz |
| **RTL8811CU / RTL8821CU** | AC600 | 2.4 and 5 GHz |
| **RTL8812BU / RTL8822BU** | AC1200 | 2.4 and 5 GHz |

Dongles with any other chip (for example MediaTek MT7601U) don't work. Bluetooth on a combined dongle isn't used.

**If your router isn't reachable at start-up** (for example after a power cut, when the miner boots
faster than the router), the miner keeps your saved WiFi details and opens the `TNA-Setup` network
as a fallback. Every 2 minutes it switches the setup network off for up to 30 seconds and tries your
home network again; once it connects, it stays connected and the setup network stays off. It
doesn't retry while a phone or laptop is connected to `TNA-Setup`, so you can still enter new
details there (for example after changing your router password).

---

## Using the web interface

The UI has three main pages: the **Dashboard** (live monitoring), **Settings** (all
configuration), and **System** (power, reboot, firmware updates, live logs). Solar has its
own page too, and the Avalon Mini 3 has a **Heat** page for its touch pad presets.

Every page's card layout is **yours to arrange** — hit **✎ Edit layout** (top-left of the
page), then drag a card by its header and resize it from the bottom-right corner. Your layout
is saved in that browser, per machine; **↺ Reset** restores the default. Telemetry refreshes
about every 1–3 seconds.

**On a phone or small screen** (below about 1100 px wide) the top bar shows the page name and a
**☰** button; tap it for every page plus the host name, model, uptime, network and theme.
On a phone the dashboard cards stack in one column, each as tall as its content, and Settings is a
single column with each label above its field. **Edit layout** is hidden on phones; arrange the
cards on a computer.

---

## The Dashboard (live monitoring)

Each card is a tile you can move or resize. Here's what every one shows.

### Hash Rate
The headline number is the **1-minute rolling average** in TH/s. It counts every result the
chips return at their report difficulty, which is set as stock does it: the pool difficulty, capped at 4096.
On the Nano 3s that is roughly one result every 3 seconds, so the 1-minute figure moves around (like
stock's); the **10-minute** and **1-hour** figures are the steady ones. **Expected** is the chips' own
self-check rate, calculated exactly the way the stock firmware calculates the hashrate it displays (each
chip's Smart Speed pass count × 0.256). It updates about every 2 minutes and stays blank until the first
measurement after power-on.

### Miner Status
Live gauges, updated every second.

**BDOC** and **IMMERSION** badges light up when those modes are active.

The small **download icon** in the card header saves your tune as a `.txt` file to share: frequency,
voltage, per-chip pins, BDOC, power source (Nano 3s: PSU bypass with its voltage, or USB-C with your
USB power limit), fans, thermal thresholds, immersion and autotuner settings, plus the 1-minute,
10-minute and 1-hour hashrate, power and efficiency at the moment you saved it.

### Pools
A status badge per pool — connected / disconnected / dead — with its quota %. Under the badges a
small line shows the dev fee: **"Dev fee 2 % → TNA-OS"** with its live hashrate and share count
(4 % and "(shitcoin detected)" while a pool serves non-Bitcoin work). If the dev pool can't be
reached, a red **"Dev Fee blocked. You are cheap!"** banner appears at the top of the dashboard.

### Shares
**Accepted / Sent / Rejected** since the daemon started, plus a per-pool breakdown. 

### Best Difficulty
The highest-difficulty share this miner has found — **all-time** (kept across reboots) and **since
boot**, plus a per-pool breakdown in multipool. If it ever reaches the current Bitcoin network
difficulty, **you've found a block.**

### Bitcoin Network
Live network stats — block height, difficulty, estimated network hashrate — from a public
source (not your pool - on the to do to allow user to point it to their own mempool instance).
Two tabs: **Solo** shows your odds of finding a whole block at the current hashrate, plus the fiat
printed while the miner has been up; **Pool** shows sats earned per minute and the sats mined since
the miner started. Both are estimates from your current hashrate and the network hashrate. The
uptime and totals count from when the **miner** started, so refreshing the page no longer resets
them.

### Hash Rate Chart
Your hashrate over time with selectable **1m / 10m / 1h / 1d** traces plus **temperature** and
**fan** overlays (click the coloured legend dots to toggle each). If a pool ever serves
non-Bitcoin work, a small **😢 Shitcoin detected · dev fee 4 %** line appears above the chart
(see [Shitcoin detector](#shitcoin-detector)).

### Hardware Schematic
The per-board and per-chip view — and the hashboard **Power ON / OFF** buttons. Covered next.

---

## The Hardware Schematic (per-board & per-chip)

Each hashboard is drawn as a grid of chips.

- **Power card** (left column), with **Power ON / Power OFF** buttons on every machine (each asks
  to confirm):
  - **Avalon Q and Mini 3:** PSU card: output voltage and watts, efficiency in **J/TH**, standby state.
  - **Nano 3s:** measured power and efficiency in **J/TH** (lower is better), plus GH/W. In PSU
    bypass the title shows **POWER • BYPASS** with the measured volts and amps; on USB-C it shows the PD
    contract (volts, amps) and your USB power limit.
  - J/TH is shown twice, `1m … · 10m … J/TH`: live power divided by the 1-minute hashrate (reacts
    fast, jumps around more) and by the 10-minute hashrate (steady, slow after a change). For the
    first 10 minutes after a start the 10-minute figure includes the ramp, so it reads high.
- **Chip display dropdown** (per board): choose what every chip cell shows — **Health**,
  **Hashrate**, **Temp °C**, **Freq MHz**, **Fail %** (Smart Speed self-check fail rate),
  **HW errors**, or **Chip ID**.
- **Avalon Mini 3:** all 66 chips sit in one series string, so the rail voltage is shared between
  them; the board card shows the volts per chip. If a safety trip cuts the power, the power card says why.
- **Click any chip** for its full diagnostics: clocks and how its cores are split across them,
  Smart Speed fail rate, proven hashrate, valid / hardware-error / stale / duplicate nonces,
  nonces per ntime step, UART link health, chip error counters and bin grade. **Reset counters** zeroes the per-chip counts.
- **Per-board controls:**
  - **↻ Reset** — a 200 ms reset pulse to that board; chips re-init and mining restarts (asks to
    confirm first).
  - **Freq override**🧪 — run this board at its own frequency (slider 200–600 MHz) instead of
    following the global setting.
  - **✓ Apply / Cancel** — board controls *stage* your change; Apply pushes it to hardware.
- **Chip temperature bars** show the coldest and hottest die on the board, plus hashboard air
  **intake** (cold side) and **exhaust** (hot side). A ⚠ marks a board whose temp probe stopped
  responding. Each board also shows its state (ACTIVE / DISABLED / RE-INIT / OVERHEAT / FAILED /
  EMPTY) and thermal zone (WARN / HOT / DANGER).

### 🧪 Per-chip frequency editor — beta
The schematic has a **⚙ Per-chip freq** button (tagged **BETA**). It opens a grid where each chip
can be set to **Global** or a fixed **100–600 MHz** (up to 1200 MHz in BDOC), with Apply / Cancel / **Reset to global**. Pinned
chips slew to their new clock gradually. It's locked while the Autotuner is on (the Autotuner sets
every chip itself).

**Smart Speed.** Each A3197S runs its 152 cores (8 SHA-256 hashing units each) across 4 clock
levels, set about 20 MHz apart, and moves cores between them on its own, based on a built-in
self-check: a core that makes errors drops to a slower clock and climbs back when it is clean. The
chip's Freq is its top clock; the diagnostics show how many of the 152 cores sit on each level (the
four counts always add up to 152) and the fail rate that drives it. Effective MHz = Σ(cores × clock
MHz) ÷ 152. A well-tuned chip has nearly all 152 cores on its top clock with a low fail rate.

---

## Settings — performance tuning

The **Settings** page (titled *MINER CONFIGURATION*) holds all configuration. Most controls
**stage** together and are pushed by the top **Save** button. A red **"Reboot required after
save"** appears when a change (hostname, pool mode, auto power-on..) needs a
reboot to take effect.

**Complexity levels.** A small ⚠ toggle in the Mining card header switches the UI between
**Safe**, **Advanced** and **Pro** levels — single-click cycles Safe ↔ Advanced, double-click
jumps to Pro. Safe gives you dropdowns of factory-tested values; Advanced lets you free-type
numbers and reveals the Difficulty card; Pro unlocks BDOC (below).

- **Frequency (MHz)** — the target clock all boards ramp to. Higher = more hashrate, more heat,
  more power. In Safe mode you pick from the chip's factory profile (unsafe values show in red);
  in Advanced you can type any value.
- **Voltage** — labelled **Core Voltage (mV)** on the Nano 3s, **String Voltage (V)** on the
  Avalon Q (21.5–26.0 V across each 16-chip series string; the Q has 10 strings) and the Avalon Mini 3 (19.5–21.5 V across its one 66-chip string). **It must match the factory profile
  for your chosen frequency** — too low starves the chips, too high can damage them. Only change
  it if you know the V/F table.
- **Custom presets** — save the current frequency + voltage pair under a name and recall it in
  one click later. Pick a preset to load it into the form, then **Save** to apply; **Delete**
  removes it.
- **PSU Mode (Nano 3s only)** — **USB-C PD** or **Bypass** (you feed your own DC supply and enter
  its inject voltage, 26–30 V; the miner measures the real volts, amps and watts itself). In USB-C PD mode, **USB PSU
  limit** sets the power cap: default 140 W, up to 200 W for a USB-C charger rated higher (e.g. a
  180 W laptop charger). If the charger can't deliver what you set, it will cut out.

### 🔥 BDOC — expert overclocking (Pro level)
**BDOC (Balls-Deep Overclocking)** raises the frequency and voltage limits for full manual
control: frequency up to **1200 MHz** (normal 600), Nano 3s core voltage up to **4500 mV** (normal
3900) with no USB power cap, Avalon Q string voltage up to **27.0 V** (normal 26.0) with an
**1850 W** PSU limit (normal 1750 W), Avalon Mini 3 string voltage up to **22.0 V** (normal 21.5)
with the same 750 W limit. Turning BDOC off brings everything back inside the normal
limits. It's gated behind three escalating confirmations (the last one literally
"FUCK AROUND AND FIND OUT"), because **wrong values can instantly destroy chips or brick the
board.** With BDOC on, the normal Warn/Hot/Danger ladder is disabled and a single **BDOC
overheat temp** (50–120 °C) is the only reset trigger. Experts only, entirely at your own risk.

---

## Settings — pools & work distribution

**Pool Mode** decides how your hashpower is shared:

- **Fallback (Primary + Backup)** — mine on Pool 1; if it dies, auto-switch to Pool 2, and
  switch back when Pool 1 recovers. Only the first two pools are used.
- **Multipool (up to 8 pools with quotas)** — split hashrate across up to 8 pools by quota.

**Adding pools.** In multipool mode, **Add Pool** creates another slot (up to 8; you can delete
down to a minimum of 2). Each pool has:

| Field | What to enter |
|---|---|
| **Stratum Host** | Pool hostname only — no `stratum+tcp://` prefix, no port. |
| **Stratum Port** | The pool's TCP port (commonly 3333, 4444, 25). |
| **Username** | Your worker/username — usually your BTC address, optionally with a `.worker` suffix. |
| **Password** | Most pools accept `x`. |
| **Quota** | 1–100. This pool gets **Quota ÷ (sum of all quotas)** of the hashrate. Equal values = even split; e.g. **2 : 1 : 1 = 50% / 25% / 25%**. |
| **Protocol** | **Auto-detect** (tries V2, falls back to V1), **Stratum V1**, or **Stratum V2**. |
| **Pool Authority Key** | **V2 only** — the pool's authority public key, from its Stratum V2 connection page. Without it the miner can't verify the pool. |

Extras: **Enable Extranonce Subscribe** (V1 pools push fresh work without reconnecting) and
**Stratum TCP Keepalive** (heartbeat for pools that drop idle clients — safe to leave on).

**How pools take turns.** All pools stay connected at once. Each time the chips take new work
(about every 0.37 s), the next pool is picked by quota, so every pool mines continuously in short
slices and its share shows up steadily on the pool side. Shares always go to the pool that sent
that work. The dev fee takes part in the same picking (see
[Free, with a 2 % dev fee](#free-with-a-2--dev-fee)): about one slice in every 50, so it gets
about 1.2 s of every minute.

**What happens when a pool goes down.** In **multipool**, that pool's quota is **redistributed to
the survivors** automatically — the per-pool card shows the *effective* quota next to your
*configured* quota so you can see it happen. In **fallback**, the miner moves to the backup and
returns to the primary when it recovers. A dead pool shows a grace-period alert, then
"not connected".

**When every pool is down: mining stops.** If none of your pools has been reachable for 2 minutes
(for example the internet or WiFi dropped), the miner stops hashing: power drops to idle
and the dashboard shows "No pool reachable. Mining stopped". On the Nano 3s the chip power is cut; on
the Avalon Q and Mini 3 the chips are held in reset with the rail still on. The pools keep retrying at
least every 30 s; the moment one connects again, the chips are re-enumerated and
mining resumes at your frequency, voltage and per-chip settings. The dev pool does not count here:
if only the dev pool is unreachable you keep mining (its 2 % slice is lost).

> A worker the pool doesn't recognise shows up as rejects — that's an account / worker-name issue
> with the pool, not the miner.

---

## Settings — fans & cooling

**Fan Controller** runs in one of two modes:

- **Manual** — two duty sliders (0–100%). Your setting is applied as soon as the hashboard
  powers on and held there while mining; only the thermal ladder overrides it (Warn and above),
  and it comes back as soon as the board is back to Normal. On the Q they're **Front Fans (1-2)** and **Back Fans
  (3-4)**, on the Mini 3 there is one **Fan** slider; in immersion mode they become **Pump** and **Radiator**. Below **40%** you get a
  ⚠ *Danger* badge (usually too little airflow for normal mining); at **100%** a *MAX* badge
  (no headroom left for the thermal ladder to push harder).
- **PID (Auto)** — set a **Target Temp** (°C, 40–90) and the controller holds the *hottest* board
  at that temperature by varying fan duty. The **P / I / D** gains come pre-tuned; only touch them
  if you see fans hunting (oscillating) or responding slowly — **P** = how hard fans react, **I**
  = corrects long-term drift, **D** = damps rapid swings.
- **Invert Fan Polarity** (Pro) — flip this if a fan runs backwards (0% spins fast, 100% slow).

---

## Settings — thermal thresholds (the temperature cards)

This is the per-board **thermal ladder** in Normal mode — each a °C value (40–100):

| Threshold | Default | What happens at it |
|---|---|---|
| **Warn** | 80 °C | Fans forced to **100%** and a warning is logged. |
| **Hot** | 85 °C | That board's frequency is cut **−25 MHz**. |
| **Danger / Reset** | 90 °C | The chips are **held in reset and the hashboard power is cut** (the same as Power OFF). Press **Power ON** once it has cooled. |

Plus:
- **Immersion offset** (default **+15 °C**) — added to all three thresholds when immersion mode
  is on.
- **BDOC reset** (50–120 °C) — the single trigger used while BDOC is active (the Warn/Hot ladder
  is disabled then).
- **Reboot cooldown** (default **50 °C**) — before a full reboot, the miner waits for every board
  to cool to this temperature (hard timeout 120 s).
- **HB-Out trip** (Avalon Q and Mini 3, off by default) — also fire the Danger cutoff on the hashboard-outlet
  (hot-side) sensor, on top of the ASIC die temps.

**🧪 Avalon Mini 3 extra protection (always on).** Hashboard power is also cut when the PSU reports an
error or stops answering, when it delivers more than 800 W for 5 seconds, when the hashboard
controller stops answering, or when the fan stops. The reason shows on the screen and the dashboard,
and an alarm sounds. Press **Power ON** once the cause is fixed.

Live, each board shows its zone (WARN / HOT / DANGER) and toasts as it crosses each step
("Entering HOT — freq dropping", "DANGER — board reset imminent", "Cooled, back to NORMAL").
**Save thresholds** applies immediately.

---

## Settings — behaviour, network & display

**Behaviour**
- **Auto Power-On** — ON = energise the rail and start mining at boot; OFF = boot **idle** (UI and
  telemetry up, hashboard off until you press Power ON). The Avalon Q and Mini 3 ship **OFF**, the
  Nano 3s ships **ON**. Takes effect on the next boot (needs a reboot).
- **Immersion Mode** — dielectric-fluid cooling: raises every thermal threshold by the offset and
  remaps PWM so one channel drives a fixed-duty **pump** and another a **PID radiator fan**.
  Sub-config: pump channel + duty, radiator channel, and temp offset.
- **🧪 Tip-over Protection (Avalon Mini 3 with a tilt sensor)** — off by default. Stand the miner
  upright, then turn it on. Leaning it 30° or more to either side for about a second cuts the hashboard power, and it stays off until **Reboot Control Board**. A siren sounds and the screen flashes
  **TILT** without a break until then, or until you press **Silence**. It has its own switch on the Sounds card and
  still sounds in night mode.
- **Ignore Temp Sensor Fault** — keep hashing through temp-sensor (I²C) errors. Use **only** if the
  probe is genuinely absent — with a real probe, a fault means a real cooling problem.

**Difficulty (Advanced/Pro)** — **Initial Suggested Stratum Difficulty** (default 1000; the pool
has final say), plus **Job Interval** (default 20 ms), **VR-Frequency**, and **Proxy Miner
Difficulty** (default 10000). Leave these alone unless you know why you're changing them.

**Network** — **Hostname** (shown in the header and pool worker reports; reboot to apply) and
**IP Assignment**: **DHCP** (automatic, recommended) or **Static** (you set IP / gateway / subnet
/ DNS). Static applies after a reboot. The card also shows your Ethernet status, IP and MAC.

**Display & lights**
- **Display (OLED / LCD / LED matrix)** — Screen On/off, brightness (40–255), push a text **message to
  the screen**, and **rotate 90°** (not on the Mini 3). **Screen On off is night mode:** it is saved, survives reboots,
  skips the boot splash, and on the Nano 3s also switches the backlight off.
- **🧪 Touch pads (Avalon Mini 3):**

  | Pad | Action |
  |---|---|
  | Power, tap | Screen on / off |
  | Power, hold 2 s | Mining on / off |
  | Function, tap | Next page on the screen |
  | Function, double tap | Next heat preset |
  | Both, hold 2 s | WiFi setup network |

- **🧪 Heat presets (Avalon Mini 3, Heat page)** — three presets for the function pad, each with its own
  name, frequency (100–600 MHz) and voltage (19.5–21.5 V). They start as Eco 250 MHz / 19.5 V, Medium
  350 MHz / 20.5 V and High 450 MHz / 21.5 V; change them
  and press **Save**. Double tapping the pad
  switches to the next preset and replaces the frequency and voltage on the Settings page. If you change
  those on Settings instead, the screen shows **CUSTOM** until the pad is used again. The pad does not
  switch presets while the Autotuner is on.
- **Sounds (Nano 3s and Mini 3)** — the buzzer plays on boot (Morse "BTC"), pool lost / restored, network
  lost, thermal Warn / Hot / Danger, fan stalled, tipped over (Mini 3), board fault, block found and air filter due.
  One switch per sound plus a ▶ test button, all on by default; **Silence** quiets the alarms
  sounding now until their problem clears. In night mode only Danger, Fan stalled, Tipped over and Find Me
  sound. The Avalon Q has no buzzer.
- **Find Me** — flashes the screen and LED bar (and beeps on the Nano 3s and Mini 3) for 60 s so you can spot
  this miner on a shelf. Works with the screen off.
- **Air Filter** — mining minutes since the filter was last cleaned; 120,000 minutes = 100 %
  (the stock scale). Clean the filter, then press reset (available from 50 %).
- **LED Bar (ARGB)** (Nano 3s and Avalon Q) — by default the LED follows the thermal zone (green → yellow → orange →
  red). Tick **Override** to set a fixed colour instead; the brightness slider (0–255) applies
  either way — so you can keep the thermal colours but dim them. **DANGER red is always full
  brightness** as a safety signal.

---

## 🧪 Autotuner (WIP)

The Autotuner finds the best clock for **every chip separately**, and keeps tuning while the miner
runs; it doesn't calibrate once and stop. Turn it on in the **Autotuner** card on Settings (the
card starts folded; click its title to open it).
While it is a work in progress it is **locked**: enter the unlock code next to the switch first.
The lock comes back after every reboot, and the tuner is always off after a reboot. Every
field there has its own help text, plus "How it works" and "What protects the miner" sections.

**Goals**
- **Max hashrate** — the most hashrate within your power limit.
- **Efficiency** — the best hashrate per watt (needs a working power reading).
- **Heater** — holds the hottest chip near your **Heater target** (°C).
- **Overclock** — like Max hashrate, but keeps even small gains.

**Limits**
- **Max power (W)** — the tuner uses all of it. 0 means the board's own limit: Nano 3s your USB PSU
  limit (default 140 W), Avalon Q 1750 W, Avalon Mini 3 750 W. A value you set is capped at that limit, except in **BDOC**,
  where a higher value is allowed (Avalon Q up to its BDOC PSU limit of 1850 W). Nano 3s in PSU
  Bypass: only your value applies.
- **Max voltage** — the highest voltage the tuner may use; 0 means the board's maximum.
- **Ladder shaping** — experimental, off by default (see step 6).

**How it works**
1. Every chip starts at your global frequency (or the learned tune, step 5) and moves in **10 MHz
   steps**, each chip on its own. A chip that starts past its limit searches down first.
2. Each step is judged on the chip's own **Smart Speed** readings, which the chip updates every few
   seconds: how many of its cores run on each of its 4 clocks (the chip moves a core down when it
   makes errors) and how many fail the self-check. After a step the tuner waits 30 s (Avalon Q and Mini 3: 60 s)
   for the chip to react. A chip keeps a step only if its output really improved and its failures
   stay under 5 %, and holds at its best clock once it stops improving.
3. Holding chips are still watched: a chip whose output drops two checks in a row steps down 10 MHz,
   and a chip that has held for 5 minutes with almost no failures tries one step up.
4. Once every chip holds, it **searches the voltage**: it measures your goal at a few voltages within
   6 steps of your setting and narrows in on the best (golden-section search, about 5 measurements),
   toward the target for Heater. Every measurement lets the chips find their speed again first.
5. When the search finishes, every chip's clock and the voltage are **saved as the learned tune**.
   The next time the tuner starts with the same frequency and goal, it starts from that tune instead
   of searching from scratch. Turning the tuner off puts your own frequency, per-chip and voltage
   settings back.
6. **Ladder shaping (optional):** a chip whose cores almost all sit on its top clock with no
   failures gets that top clock raised 5 MHz at a time (up to +20 MHz), and lowered again if cores
   start dropping off it.

**What protects the miner**
- **Temperature stays with the fans and the thermal ladder.** The tuner follows it: in **Warn** the
  hottest chip steps down every 5 s; in **Hot** every chip does. It climbs again once the board is
  back to Normal.
- **Over the power limit:** every chip steps down every 5 s and the voltage one step every 10 s,
  and they stay capped at the cut point. It resumes as soon as power is back under the limit. While
  the tuner is on, it alone controls power (the Nano 3s USB cap loop stands down).
- No power reading: power-based steps hold, and the card says so.

**Watching it.** The hashboard card shows how many chips are climbing / holding / stepped down, the
voltage phase and the last thing the tuner did. Each chip's box animates while it climbs, glows
while it holds and gets an amber ring when stepped down. Smart Speed readings are slow (minutes per
step on the Avalon Q), so give it time.

---

## The System page — power & maintenance

- **Power ON** — energise the ASIC rail, enumerate the chips and start mining (~15 s). The control
  board and UI are already up.
- **Power OFF** — stop mining and cut the rail. The control board, UI, network and telemetry stay
  fully online — only the "heater" goes off. (Asks to confirm.)
- **Reboot Control Board** — a full reset of the K230D (both cores), ~60–90 s of downtime.
  Required for boot-time settings like Auto Power-On.
- **Firmware updates** — shows the version you run and whether a newer TNA-OS Canaan version is
  on the TNA web flasher, with its notes and a link to the flasher. **Check for updates** checks
  now; it also checks every 6 hours while the page is open. When a newer version appears, the
  dashboard pops it up once with a **Go to update page** button that brings you here (Dismiss hides
  it until the next one). The check runs from your browser, not the miner.
- **Install** (next to each newer release, from 0.5.0) — updates the miner over the network, no USB
  cable. The miner downloads the release from the TNA flasher itself, checks it (checksums, right
  board, newer version), stops hashing, installs it and reboots, about 2 minutes in all. The card
  shows the progress. Your settings, pools, WiFi and SSH keys are kept. **Don't power the miner off
  while it says Installing**: a power cut during the ~20 s write means re-flashing over USB. Only
  free releases can be installed this way, and a release that changes the kernel, boot loader or root
  filesystem is refused with a message to use the USB flasher instead.
- **Realtime Logs** — a live log stream you can filter by source (main, chain, controller, rx,
  stratum, psu, safety, api, config), flip to **Errors only**, text-filter, pause, and **capture +
  download** for support.
- **Full report** (on the logs card) — saves one encrypted file to send to TNA-OS support when
  something goes wrong: status, chips and the full miner log, also from before the last reboot. Only
  the developer can open it. Your WiFi name and password, pool users and passwords, and network addresses are left out.

> The hashboard is a heater you switch on and off independently of the "brain" —
> Power OFF stops the burn while everything else stays online, and Power ON ramps voltage and
> frequency back up from a safe floor and reconnects your pools automatically.

---

## Saving changes

Most Settings controls stage together — click **Save** at the top of the page to push and persist
them. A red **"Reboot required after save"** means the change needs **Reboot Control Board** to
take effect. A few controls save on their own dedicated buttons and apply immediately: **Thermal
thresholds**, **Immersion config**, **LED**, **Display/OLED**, and **Presets**.

---

## Automation & integrations

TNA-OS serves a full REST/JSON API right alongside the dashboard:

```bash
# Read everything
curl http://<miner-ip>/api/system/info

# Change frequency + voltage
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{"frequency": 300, "coreVoltage": 3650}'
```

Great for custom dashboards, fleet tools, and **Home Assistant** (a REST sensor is three
lines of YAML). There's also a **cgminer-compatible** endpoint so existing miner-monitoring
software works with little or no change.

---

## Security — read this

The miner's API is **open by design** so any app on your network can monitor and control it.
That's powerful, and it means:

- ✅ **Run TNA-OS on a trusted home network.**
- ⛔ **Never expose the miner straight to the internet.** For remote access, use your own VPN
  or firewall.
- Anyone who can reach the miner on your LAN can read its telemetry and change its settings,
  and start a firmware update (only to a newer, free, official release for that board).

Your pool and WiFi passwords live on the miner and are **never** returned by the API. Your pool username and WiFi
name are: the dashboard shows them.

---

## Troubleshooting

| Symptom | What to do |
|---|---|
| Can't find the miner | Check your router's device list, or read the IP off the OLED. |
| Dashboard won't load | Confirm the IP, then hard-refresh the browser (clear site data). |
| No WiFi yet | Join the `TNA-Setup` network and provision it (see Getting Started). |
| No `TNA-Setup` network, or the screen says "No WiFi adapter" | The dongle's chip isn't supported, or it isn't plugged in properly. See [supported WiFi dongles](#3--get-it-online-wifi-or-wired). |
| Update says it needs the USB flasher | That release changes the kernel, boot loader or root filesystem, which can't be written over the network. Flash it with the [TNA Flasher](https://lnbits.molonlabe.holdings/tnaflasher/public). |
| Update failed while Installing / miner won't come back after an update | Re-flash with the USB flasher (BOOT mode, see Getting Started). This only happens if the write was interrupted, e.g. a power cut. |
| Low hashrate right after Power ON | Normal — give it a few seconds; voltage and frequency ramp up from a safe floor. |
| Shares getting rejected | Usually a pool account / worker-name issue — double-check your worker with the pool. |
| Dev fee shows 4 % / "Shitcoin detected" | A connected pool is serving non-Bitcoin work. Point it at a Bitcoin pool and the fee returns to 2 %. |
| 🧪 Mini 3 says "POWER CUT" | A safety trip cut the hashboard power; the text says why. Fix the cause and press Power ON (after a tip-over, reboot first). If the reason looks wrong, send a **Full report** from the System page. |
| Running hot | Fans go to 100% automatically; check airflow and ambient temp. A Danger trip holds the chips in reset and cuts the hashboard power; press Power ON once it has cooled. |

---

## What's next — and what's on the bench 🧪

TNA-OS Canaan is under active development. Everything in the feature list above is **shipping
and working today, except the items tagged 🧪**. Here's what's still cooking:

- **🧪 Avalon Mini 3** — new in 0.6.0.
- **🧪 Per-ASIC tuning (manual + Autotuner)** — live now, but experimental; the manual per-chip
  editor and the Autotuner are being hardened build to build.
- **🧪 Solar integration** — mine straight from your solar/battery setup, with PV, battery and
  charger telemetry built into the dashboard.
- **Dashboard polish** — ongoing refinement of the editable layout and per-chip views.

The 🧪 features are in the firmware and improving fast — powerful, but treat them as
experimental until they lose the flask.

---

## Resources

- **⚡ Flash your miner:** [TNA Flasher](https://lnbits.molonlabe.holdings/tnaflasher/public)
- **📊 Engineering report — Avalon Nano 3s (A3197S ASIC):** [github.com/CryptoIceMLH/Nano3S](https://github.com/CryptoIceMLH/Nano3S)
- **📊 Engineering report — Avalon Q:** [github.com/CryptoIceMLH/AvalonQ](https://github.com/CryptoIceMLH/AvalonQ)

---

## Mission & support

The mission is to liberate Bitcoin infrastructure from corporate dependencies through energy
independence, sovereign communications, and experimental technology.

If you find TNA-OS useful and would like to support continued research and development, please
consider supporting:

**👉 [molonlabe.holdings/#funding](https://www.molonlabe.holdings/#funding)**

Every sat helps. ⚡

---

**This build:** v0.6.0 — free, with a 2 % dev fee (4 % while a pool serves non-Bitcoin work).

**TNA-OS Canaan — your miner, your rules.**
