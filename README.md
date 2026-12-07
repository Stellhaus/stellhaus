# Stellhaus

**Design your model railway at scale. Operate it like a real signal box — in any browser.**

[**Website**](https://stellhaus.com) · [**Free Track Planner**](https://stellhaus.com/planner) · [**Dispatcher Game**](https://stellhaus.com/play) · [**Calculators**](https://stellhaus.com/calculators) · [**Getting Started**](https://stellhaus.com/getting-started) · [**Download**](https://stellhaus.com/download)

Deutsch: [stellhaus.com/de](https://stellhaus.com/de) · Français: [stellhaus.com/fr](https://stellhaus.com/fr) · Nederlands: [stellhaus.com/nl](https://stellhaus.com/nl)

---

## Free in the browser (no account, no installation)

Even if you never install Stellhaus, three parts on **stellhaus.com** are free to use in your browser on Windows, macOS, Linux and tablets:

- **[Free Online Track Planner](https://stellhaus.com/planner)** — Draw layouts at scale across 17 track systems (Z, N, TT, H0 and Gauge 1), check minimum radii and gradients, calculate helixes, generate a parts list, print 1:1 full-size templates, and **test-run trains** with real block signalling right in the browser.
- **[Train Dispatcher Game](https://stellhaus.com/play)** — 15-minute signal-box scenarios on seven European rail networks plus a daily puzzle with shareable results.
- **[Model Railway Calculators](https://stellhaus.com/calculators)** — Eight standalone calculators for gradients & clearance, helixes, scale & minimum radius, scale speed, station length, bus wiring, CV29 and DCC CVs.

## Local layout control on your own computer or Raspberry Pi

Stellhaus runs locally in your home network on **Windows, macOS, Linux or a Raspberry Pi** — no cloud, no internet connection needed while running trains. You operate your layout from any browser on a PC, tablet or phone, with multiple players at the same time.

- **Signal-box safety**: Block occupancy tracking, route locking, turnout protection, overlap/overrun handling and automatic braking at red signals.
- **Read-only start on real hardware**: On a real layout Stellhaus always starts in **Read only** mode — it observes feedback sensors and bus traffic without sending a single command until you switch Read only off yourself.
- **Automatic running & timetables**: Staging yards, shuttle trains, speed profiling, graphical timetables and departure boards.
- **Smart home & throttles**: Optional [Home Assistant & MQTT discovery](https://stellhaus.com/digital-control/home-assistant) and [WiThrottle hand throttles](https://stellhaus.com/digital-control/hand-throttles).

## Supported command stations

Stellhaus works with:

- **[Märklin Central Station 2 & 3](https://stellhaus.com/command-stations/cs3)** (TCP/CAN: mfx, DCC and MM2 locomotives, turnouts and S88 feedback)
- **[Roco / Fleischmann Z21](https://stellhaus.com/command-stations/z21)** (black Z21, white z21 and z21 start with unlock code)
- **[DCC-EX](https://stellhaus.com/command-stations/dcc-ex)** (EX-CommandStation over WiFi or Ethernet)
- **[Märklin Mobile Station 2 + Gleisbox](https://stellhaus.com/command-stations/mobile-station-2)** (via a CAN-to-network bridge such as can2lan or CC-Schnitte)
- **[Lenz (XpressNet)](https://stellhaus.com/command-stations/lenz)** (via the LAN/USB Interface 23151; currently tested against an emulated interface — see [hardware test status](https://stellhaus.com/tested))

Not sure whether your setup fits? Check the **[command station guide](https://stellhaus.com/command-stations/choosing)** or the transparent **[Tested on real hardware](https://stellhaus.com/tested)** overview.

## Switching from another program?

Step-by-step migration guides and source-linked comparisons:

- [Switching from JMRI](https://stellhaus.com/guides/from-jmri) · [Switching from Rocrail](https://stellhaus.com/guides/from-rocrail) · [Switching from TrainController](https://stellhaus.com/guides/from-traincontroller) · [Overstappen van Koploper (NL)](https://stellhaus.com/nl/guides/from-koploper)
- [All software comparisons](https://stellhaus.com/compare)

## Feedback, bug reports & beta testers

This repository is the public hub for **issues, feature requests and discussions** around Stellhaus:

- Found a bug, wrong track geometry or missing locomotive? Open an **Issue** in this repository or email `info@stellhaus.com`.
- Want to help test Stellhaus on real hardware? Join the **[beta programme](https://stellhaus.com/beta)**.

## Licence

Stellhaus is proprietary software developed by Remco Brouwer (August, Dordrecht, the Netherlands) — it is not open source. Simulation mode, the layout editor, the online track planner and Read-only mode on a real layout are free forever. Driving a real layout includes a 60-day free trial, followed by a one-time payment (valid for all 1.x updates) or a non-auto-renewing annual licence. Full terms: [stellhaus.com/terms](https://stellhaus.com/terms).

*Stellhaus™ is a trademark of August. Märklin, Central Station, mfx, Trix, Minitrix, Roco, Fleischmann, Z21, PIKO, RailCom, DCC-EX, Lenz, XpressNet, Rocrail, JMRI, TrainController, Koploper, XTrackCAD and Home Assistant are trademarks of their respective owners; Stellhaus names them solely to describe compatibility and is not affiliated with them.*
