# Changelog

## v0.2.0 — 2026-12-02

- New: `gas_boiler_stats.yaml` with five `history_stats` sensors for today (from 00:00) on `sensor.boiler_servicecodenumber`: hours in heating (200), DHW charging (201) and pause (204), and the number of DHW and pause periods.

## v0.1.0 — 2026-12-02

- New: `sensor.gas_boiler_status` («Газовий котел — статус») shows the EMS-ESP service code number as Ukrainian text (codes 200, 201, 202, 203, 204, 208, 358; any other code as «Код N»). Attributes `code` and `service_code`. Unavailable when EMS-ESP gives no code number.
- Repository setup: README, yamllint, CI with the Home Assistant config check.
