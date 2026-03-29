---
name: daikin-rx12axvju-skill
description: Reference knowledge for the Daikin RX12AXVJU outdoor unit (12,000 BTU mini-split, 208/230V single phase). Use when estimating heat pump power draw, integrating with Home Assistant, diagnosing energy anomalies, or modelling energy costs for this specific unit. Covers nameplate specs, real-world inverter modulation behaviour, outdoor-temperature power model, and Home Assistant template sensor patterns.
---

# Daikin RX12AXVJU — Field Reference

Practical reference for the Daikin RX12AXVJU outdoor unit derived from nameplate data, official submittal sheets, and real-world field measurements. Applies to the matching indoor unit (FTXB12AXVJU / FTXB12BXVJU).

## Nameplate Specifications

| Parameter | Value |
|---|---|
| Model | RX12AXVJU (outdoor) |
| Capacity | **12,000 BTU/h (1-ton)** |
| Voltage | 208/230V single phase 60 Hz |
| Refrigerant | R410A (2.09 lb / 0.95 kg) |
| Max overcurrent protection | 15 A |
| Min circuit ampacity (MCA) | 8.7 A |
| Outdoor fan motor FLA / output | 0.47 A / **41 W** |
| Compressor RLA | **8.50 A** |
| Compressor LRA | 8.50 A |
| Max circuit draw | ~8.50 A × 230 V + 41 W ≈ **2,000 W** absolute maximum |

## AHRI Rated Performance

AHRI heating: 47°F (8.3°C) outdoor / 70°F indoor.
AHRI cooling: 95°F (35°C) outdoor / 80°F indoor.

| Mode | Capacity | Rated Input | Efficiency |
|---|---|---|---|
| Heating | 11,300 BTU/h | **~1,004 W** | COP 3.30 |
| Cooling | 11,000 BTU/h | **~1,294 W** | EER 8.5 |
| SEER2 | — | — | 18.0 |
| HSPF2 | — | — | 9.0 |

> **Critical:** Rated power is at one AHRI test point only. Real-world typical draw is 30–60% of rated during normal operation, dropping to 15–25% when maintaining setpoint on a mild day.

## Real-World Power Model

The inverter compressor modulates continuously. **Outdoor temperature is the dominant variable** — fan speed setting is a weak proxy for compressor load.

### Heating Power vs Outdoor Temperature

Linear model derived from field data and Daikin submittal specs:

```
W_heating = clamp(550 − 38 × outdoor_°C, 200, 1600)
```

| Outdoor Temp | High fan (base) | Medium (×0.90) | Low (×0.75) |
|---|---|---|---|
| +10°C | ~170 W | ~155 W | ~130 W |
| +5°C | ~360 W | ~325 W | ~270 W |
| 0°C | ~550 W | ~495 W | ~410 W |
| −5°C | ~740 W | ~665 W | ~555 W |
| −10°C | ~930 W | ~837 W | ~698 W |
| −15°C | ~1,120 W | ~1,008 W | ~840 W |
| −20°C | ~1,310 W | ~1,180 W | ~983 W |
| −25°C | ~1,500 W | ~1,350 W | ~1,125 W |

Cap at **1,600 W** (reflects compressor RLA limit with margin).

### COP by Outdoor Temperature (Heating)

| Outdoor Temp | COP | Notes |
|---|---|---|
| +8°C | ~3.30 | AHRI rated |
| 0°C | ~2.90 | Typical cold-climate winter |
| −10°C | ~2.35 | Cold snap |
| −15°C | ~2.00 | Near limits for standard unit |
| −25°C | ~1.50–1.70 | Aurora/cold-climate series only |

> The standard FTXB series loses significant capacity below −10°C. The Aurora (FTX12NMVJU / RXL12QMVJU), rated to −25°C / −13°F, is preferred for cold-climate regions.

### Cooling Power vs Outdoor Temperature

```
W_cooling = clamp(400 + 20 × (outdoor_°C − 20), 300, 900)
```

| Outdoor Temp | High fan | Low fan (×0.75) |
|---|---|---|
| 20°C | ~400 W | ~300 W |
| 25°C | ~500 W | ~375 W |
| 30°C | ~600 W | ~450 W |
| 35°C | ~700 W | ~525 W |

### Fan-Only Mode

**~60 W** (indoor blower only, no compressor). Outdoor fan motor is 41 W; indoor blower is typically 20–40 W. Common assumption of 150 W is too high.

### Standby / Idle

**10–45 W** when powered on but not actively heating or cooling. Includes crankcase heater (if fitted) and control electronics.

## Fan Speed vs Power — Key Finding

Setting fan to **High rather than Auto reduces energy consumption 30–50%** on inverter mini-splits (documented for Daikin and Mitsubishi units). When fan is set to Auto or Low, the outdoor compressor runs harder to compensate for poor indoor airflow — increasing power draw. High fan = better heat exchange = compressor works less.

Fan speed modifiers for power estimates:
- `low` → ×0.75
- `medium` → ×0.90
- `high` / `max` → ×1.0 (base)
- `auto` → treat as ×1.0 (actual draw varies; compressor compensates for airflow)

## Home Assistant Template Sensor

If the unit is controlled via IR (e.g. Mysa GX, Sensibo, or similar) with **no electrical metering**, use a template sensor with an outdoor temperature entity:

```yaml
template:
  - sensor:
      - name: "heat_pump_estimated_power_w"
        unique_id: heat_pump_estimated_power_w
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        icon: mdi:heat-pump
        state: >
          {% set mode   = states('climate.YOUR_THERMOSTAT') %}
          {% set action = state_attr('climate.YOUR_THERMOSTAT', 'hvac_action') | default('') %}
          {% set fan    = state_attr('climate.YOUR_THERMOSTAT', 'fan_mode') | default('auto') %}
          {% set outdoor = states('sensor.YOUR_OUTDOOR_TEMP') | float(5) %}
          {% if mode == 'off' or action in ['idle', 'off', ''] %}
            0
          {% elif action == 'heating' or mode in ['heat', 'auto'] %}
            {% set base = [1600, [200, (550 - 38 * outdoor) | round(0)] | max] | min %}
            {% if fan == 'low'    %}{{ (base * 0.75) | round(0) }}
            {% elif fan == 'medium' %}{{ (base * 0.90) | round(0) }}
            {% else %}{{ base }}{% endif %}
          {% elif action == 'cooling' or mode == 'cool' %}
            {% set base = [900, [300, (400 + 20 * (outdoor - 20)) | round(0)] | max] | min %}
            {% if fan == 'low'    %}{{ (base * 0.75) | round(0) }}
            {% elif fan == 'medium' %}{{ (base * 0.90) | round(0) }}
            {% else %}{{ base }}{% endif %}
          {% elif mode == 'fan_only' %}
            60
          {% else %}
            0
          {% endif %}
        availability: >
          {{ states('climate.YOUR_THERMOSTAT') not in ['unknown', 'unavailable'] }}
```

Replace `climate.YOUR_THERMOSTAT` and `sensor.YOUR_OUTDOOR_TEMP` with your actual entity IDs.

## Diagnosing Heat Pump Load from Whole-Home Metering

Without a dedicated clamp meter on the heat pump circuit, estimate contribution using an "untracked" load calculation:

```
Untracked = Whole_Home_W − (sum of all sub-metered circuits)
```

When `hvac_action = "heating"` and no other large loads active:
- Subtract known baseline (lighting, networking, standby loads): typically 300–600 W
- Remainder ≈ heat pump + any unmetered resistance heaters (baseboards, etc.)
- Use outdoor-temp model above to cross-check plausibility

> Electric baseboard heaters (750–1,500 W each) will stack on top of heat pump draw during cold weather. They are often the larger contributor at very low temperatures.

## Sources

- Daikin RX12AXVJU nameplate (field measurement, 2026)
- Daikin FTXB12BXVJU / RXB12BXVJU Submittal Data Sheet (Daikin Comfort)
- Daikin Aurora FTX12NMVJU / RXL12QMVJU Submittal Data Sheet (Daikin AC)
- GreenBuildingAdvisor — Mini-split power consumption field reports
- The Pragmatic Steward — "Heat Pump Energy Strongly Depends on Fan Speed Setting" (2023)
- DIY Solar Power Forum — Measured mini-split watt draws
- Field data: whole-home energy monitoring, Atlantic Canada, Jan–Mar 2026
