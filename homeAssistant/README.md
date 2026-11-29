# Home Assistant — energy, cameras, notifications

**English** | [Українська](README.uk.md) · [← Back to main docs](../README.md)

Home Assistant OS runs as **VM 100** at **http://192.168.1.41**. HA Core listens on port **80**, not the usual 8123. The IP is pinned in Keenetic (permanent address), because the cameras send events to it.

This page covers what is set up so far: inverter energy monitoring with day/night tariffs, cameras, a combined dashboard, and power outage notifications. The plan for what comes next is at the end.

## 1. Integrations

| Integration | Source | Purpose |
|---|---|---|
| Deye inverter (single-phase hybrid, 17.4 kWh battery) | **Solarman** (via the Wi‑Fi logger) | PV / grid / load / battery power, battery charge, energy counters, grid presence |
| **Hikvision Next** | HA Marketplace | Hikvision cameras: snapshot, stream, SD card status, motion events (ISAPI) |
| **Dahua** (rroller) | HA Marketplace | Dahua cameras: stream, motion events (event stream, no alarm server) |
| **Utility Meter** | built-in helper | splits grid import into day and night tariffs |
| **Telegram bot** | built-in | messages to a private family Telegram channel |
| **Mobile App** | Home Assistant app on Android | push notifications to the phone |

In this HA version, community integrations are installed from the built-in **Marketplace** (there is no separate HACS menu).

![Integrations](screenshots/integrations.png)

## 2. Energy

**Energy dashboard** (Settings → Dashboards → Energy):

| Section | Sensor | Price |
|---|---|---|
| Grid, day | `sensor.garage_inverter_grid_import_day` | 4.32 UAH/kWh |
| Grid, night | `sensor.garage_inverter_grid_import_night` | 2.16 UAH/kWh |
| Solar | Total Production | — |
| Battery | Total Battery Charge / Discharge, charge in % | — |

**Day/night tariffs.** The **Utility Meter** helper `grid_import` takes *Total Energy Import* as input and has tariffs `day` / `night` (monthly cycle). An automation switches the tariff:

```yaml
alias: Тариф день/ніч   # day/night tariff
triggers:
  - trigger: time
    at: "07:00:00"
  - trigger: time
    at: "23:00:00"
  - trigger: homeassistant
    event: start
actions:
  - action: select.select_option
    target:
      entity_id: select.grid_import
    data:
      option: "{{ 'day' if 7 <= now().hour < 23 else 'night' }}"
mode: single
```

The HA start trigger sets the right tariff after a restart. HA only counts cost from the moment a source is added to Energy, so there is no backfilled history.

![Energy](screenshots/energy.png)

## 3. Cameras

All cameras record **to their own SD cards** (continuous 0–24 recording, loop overwrite). HA shows live video, snapshots and motion events, but does not store video itself.

| Camera | Model | IP | Link | Status |
|---|---|---|---|---|
| Camera 1 | Hikvision DS-2CD2043G2-I (4 MP, AcuSense) | 192.168.1.64 | wired | ✅ working, motion → HA |
| Camera 2 | Hikvision DS-2CD2043G2-I | 192.168.1.65 | wired | ⏸ added to HA, waiting for a new SD card |
| Camera 4 | Dahua DH-IPC-HFW1435SP-W-S2 (4 MP, Wi‑Fi) | 192.168.1.67 | Wi‑Fi 2.4 GHz | ✅ working |
| Dahua #2 | Dahua DH-IPC-HFW1435SP-W-S2 | — | Wi‑Fi | ⏸ postponed: weak Wi‑Fi |

Camera IPs are pinned in Keenetic. Both Hikvision cameras run firmware V5.7.23.

### Hikvision
- **Motion:** Event → Motion Detection (dynamic analysis, targets Human and Vehicle), schedule 0–24, linkage **Notify Surveillance Center** (notify HA).
- **Alarm server.** The camera pushes events to HA at `http://192.168.1.41:80/api/hikvision`. Hikvision Next writes this address to the camera every time the integration reloads, so change it **in HA**, not in the camera: integration → **Reconfigure** → Alarm server `http://192.168.1.41:80`. The default is `:8123`, and then no events arrive (the camera's test says "Service unavailable").
- **SD card:** format a new card in the camera first (Storage → Storage Management). Quotas: pictures 0 %, video 100 %.

![Hikvision alarm server](screenshots/hikvision-alarm-server.png)

### Dahua
- The cameras used to connect to an old phone's hotspot. That hotspot was recreated on the new phone with the same name and password, then the cameras were moved to the home Wi‑Fi in **DMSS**.
- **Recording:** Storage → Schedule → *General* 0–24 all days (by default only Event / Alarm was set, so in practice nothing was recorded).
- **Motion:** Event → Video Detection → Motion Detection, full frame.
- **For HA:** System → Safety → System Service → **CGI** and **ONVIF** enabled.
- **Wi‑Fi.** Near the main router the camera held only 11b / 1 Mbit/s and sent no video. The network is a Keenetic mesh (Hero + Speedster). In the client card (*Wi‑Fi System Nodes Open for Connection*) the camera is pinned to the closer node, and it now runs at 11n / 40 Mbit/s. To check the node and signal: `http://192.168.1.1/a` → `show associations`.

![Dahua in HA](screenshots/dahua-device.png)

## 4. "Home" dashboard

A separate dashboard (*Sections* type) with everything useful on one screen:

| Section | Shows |
|---|---|
| **Cameras** | *picture-glance* cards for Camera 1, 4, 2 with a motion icon; tap to open live video |
| **Energy now** | battery charge (gauge), grid presence, current tariff, solar / house / grid / battery power, battery state, inverter alarms |
| **Intercom** | placeholder for the intercom (empty for now) |
| **Energy over time** | date picker, energy distribution, usage graph, sources table |

![Dashboard](screenshots/dashboard.png)

## 5. Power outage notifications

When grid power goes off or comes back, a message goes to a **private family Telegram channel** and to the **Home Assistant** app on the phone (messages are in Ukrainian):

- 🔌 *Power off at 18:42. Battery 87%.*
- 💡 *Power back at 22:10. Was off for 3 h 28 min. Battery 61%.*

**Telegram:**
1. **@BotFather** → `/newbot` → get the token. The token is the bot's password: paste it only into HA and never publish it.
2. Create a private channel and add the bot as an admin with only the "Post messages" right.
3. The channel ID (`-100…`) shows in the address bar of https://web.telegram.org/a/ when the channel is open.
4. HA → Add integration → **Telegram bot** → platform **Polling**. It works behind CGNAT because HA polls Telegram itself. Then **Add allowed chat ID** with the channel ID.

**HA app:** after signing in on the phone, an action `notify.mobile_app_<phone>` appears.

Automation:

```yaml
alias: Світло зникло / з'явилося   # power off / on
mode: queued
triggers:
  - trigger: state
    entity_id: binary_sensor.garage_inverter_grid
    from: "on"
    to: "off"
    for: "00:00:10"
    id: grid_off
  - trigger: state
    entity_id: binary_sensor.garage_inverter_grid
    from: "off"
    to: "on"
    for: "00:00:10"
    id: grid_on
actions:
  - variables:
      is_off: "{{ trigger.id == 'grid_off' }}"
      battery: "{{ states('sensor.garage_inverter_battery') }}"
      at: "{{ (trigger.to_state.last_changed | as_local).strftime('%H:%M') }}"
      mins: >-
        {{ ((trigger.to_state.last_changed - trigger.from_state.last_changed)
            .total_seconds() / 60) | round(0) | int }}
      duration: >-
        {% set m = mins | int %}{% if m >= 60 %}{{ m // 60 }} год {{ m % 60 }} хв{% else %}{{ m }} хв{% endif %}
      msg: >-
        {% if is_off %}🔌 Світло зникло о {{ at }}. Батарея {{ battery }}%.
        {% else %}💡 Світло з'явилося о {{ at }}. Не було {{ duration }}. Батарея {{ battery }}%.{% endif %}
  - action: telegram_bot.send_message
    continue_on_error: true
    data:
      chat_id: -100XXXXXXXXXX   # channel ID
      message: "{{ msg }}"
  - action: notify.mobile_app_pixel_8_pro
    continue_on_error: true
    data:
      title: "{{ 'Світло зникло' if is_off else 'Світло є' }}"
      message: "{{ msg }}"
      data:
        tag: grid          # "power back" replaces "power off" in the shade
        channel: Світло    # separate Android notification channel
        importance: high
        priority: high
        ttl: 0
```

- `binary_sensor.garage_inverter_grid` is `on` while grid power is present.
- `for: 10 s` filters out single sensor glitches.
- HA polls the inverter at an interval, so the message arrives with a short delay.
- The outage duration is counted from the exact moment the state changed.

![Telegram](screenshots/telegram-channel.jpg)

![Notification](screenshots/phone-notification.jpg)

## 6. Limitations

- **No remote access (CGNAT).** The HA app opens only at home. Push notifications still arrive anywhere, because Google's service delivers them.
- **No internet, no Telegram.** If the ISP's internet also goes down during an outage, the Telegram message is lost and is not sent later.
- **Recording only on SD cards.** If a camera is stolen or its card fails, the footage is lost.
- **Wi‑Fi cameras** depend on signal: with a weak signal they fall back to 11b and video stops.
- **HA port is 80.** Everything that talks to HA (camera alarm server, the app) uses `http://192.168.1.41` without `:8123`.

## 7. Planned

| What | Notes |
|---|---|
| Camera 2 (Hikvision) | new SD card → format, recording, motion, Reconfigure alarm server `:80`; sync the clock (NTP); fix the IR glare on the left |
| Second Dahua | fix the Wi‑Fi issue (closer mesh node or a cable), pin an IP, set up like Camera 4 |
| Camera 4: H.265 or H.264 | HA warns that an H.265 stream doesn't play everywhere; keep it if live view works on the PC and phone |
| Intercom | model not chosen yet; the dashboard already has a spot for it |
| Second phone | HA app, so both parents get notifications |
| Dedicated camera users | connect the integrations with a limited user instead of admin |
| Access away from home | Tailscale or a similar VPN (see the main roadmap) |

## Changelog

| Date | Change |
|---|---|
| 2026-11-28 | Deye inverter, Energy dashboard, day/night tariffs |
| 2026-11-28 | Hikvision cameras: Hikvision Next, motion events (alarm server on port 80) |
| 2026-11-29 | Dahua camera, "Home" dashboard, power outage notifications to Telegram and the HA app |
| 2026-11-29 | Home Assistant page created |
