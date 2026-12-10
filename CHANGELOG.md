# Changelog

## v0.6.0 — 2026-12-10

- New in `gas_boiler_gas.yaml`: the gas estimate split by use, `sensor.gas_boiler_gas_heating` («Газовий котел — газ на опалення», from EMS-ESP `sensor.boiler_nrgheat`) and `sensor.gas_boiler_gas_dhw` («Газовий котел — газ на ГВП», from `sensor.boiler_dhw_nrg`), m³, `device_class: gas`, `state_class: total`. For the Energy dashboard add these two instead of the total, so heating and DHW show in two colours without counting gas twice.

## v0.5.0 — 2026-12-10

- New: `gas_boiler_gas.yaml` with an ESTIMATE of the boiler gas use (not a gas meter): `sensor.gas_boiler_gas_rate` («Газовий котел — газ зараз», m³/h, from burner power % × nominal power) and `sensor.gas_boiler_gas_total` («Газовий котел — газ усього», m³, from EMS-ESP `sensor.boiler_nrgtotal`, counted since the gateway was installed). 9.5 kWh per m³. The total has `device_class: gas` and `state_class: total`, so it can be added to the HA Energy dashboard.

## v0.4.0 — 2026-12-04

- Fix: `sensor.gas_boiler_last_error` attribute `approx_time` is now computed once per error (`raw`) and kept. Before, it was re-estimated on every update and drifted later (by ~24 min in one night for the same 2965), because the UBA operating-time counter falls behind the wall clock. After an HA restart or template reload it is computed again.

## v0.3.1 — 2026-12-04

- `sensor.gas_boiler_status`: texts for the short operating codes around burner starts: 283 «Запуск пальника», 284 «Розпалювання: відкрито газову арматуру», 305 «Пауза після нагріву ГВП». They are not in the 5700i W manual; the meanings come from Bosch/Buderus code lists of the same EMS boiler family.

## v0.3.0 — 2026-12-03

- New: `sensor.gas_boiler_last_error` («Газовий котел — остання помилка») shows the code in EMS-ESP `sensor.boiler_lastcode` as Ukrainian text from the Bosch installer manual (table 74); codes not in the table show as «Код N». Attributes: `code` (number), `approx_time` (estimated from the UBA operating time, too late if the boiler was off since the error) and `raw`.

## v0.2.0 — 2026-12-02

- New: `gas_boiler_stats.yaml` with five `history_stats` sensors for today (from 00:00) on `sensor.boiler_servicecodenumber`: hours in heating (200), DHW charging (201) and pause (204), and the number of DHW and pause periods.

## v0.1.0 — 2026-12-02

- New: `sensor.gas_boiler_status` («Газовий котел — статус») shows the EMS-ESP service code number as Ukrainian text (codes 200, 201, 202, 203, 204, 208, 358; any other code as «Код N»). Attributes `code` and `service_code`. Unavailable when EMS-ESP gives no code number.
- Repository setup: README, yamllint, CI with the Home Assistant config check.
