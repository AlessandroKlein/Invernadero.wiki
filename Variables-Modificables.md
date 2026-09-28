# Variables modificables (configuración JSON)

> **Tipo:** Configuración | **Estado:** Estable | **Fecha:** 2026-09-28

Estructura completa del JSON de configuración (editable por `PUT /api/v1/config`).

## 1. Dispositivo e identidad

| Campo | Tipo | Valor por defecto |
|-------|------|-------------------|
| `device.id` | string | `GH001` |
| `device.name` | string | `Invernadero` |
| `device.type` | int (0 interior, 1 exterior, 2 mixto) | `1` |
| `device.greenhouse_id` | string | `GREENHOUSE-001` |
| `config_version` | int | `1` (auto incrementado) |
| `configuration_source` | `LOCAL`/`CENTRAL` | `LOCAL` |
| `simulation` | bool | `false` |
| `update_channel` | `stable`/`beta`/`development` | `stable` |

## 2. Funciones habilitadas (`features`)

`climate`, `irrigation`, `lighting`, `co2`, `heating`, `humidification`, `roof`,
`windows`, `shade` (bool). Por defecto: `climate=true`, `irrigation=true`, resto `false`.

## 3. Clima (`climate`)

| Campo | Valor por defecto |
|-------|-------------------|
| `temp_min` / `temp_target` / `temp_max` | 18 / 24 / 28 |
| `temp_emergency` | 35 |
| `temp_hysteresis` | 2 |
| `hum_min` / `hum_target` / `hum_max` | 55 / 70 / 85 |
| `hum_hysteresis` | 5 |

## 4. Riego (`irrigation`)

| Campo | Valor por defecto |
|-------|-------------------|
| `soil_min` / `soil_target` | 35 / 55 |
| `max_time_ms` | 900000 (15 min) |
| `flow_min` | 1.0 (L/min) |
| `flow_check_delay_ms` | 5000 |

## 5. Ventilación / techo / iluminación

| Bloque | Campos |
|--------|--------|
| `ventilation` | `on_temp` 28, `off_temp` 25, `hum_max` 85 |
| `roof` | `open_temp` 28, `close_temp` 24, `close_on_rain` true, `close_on_wind` true, `wind_max` 30 |
| `lighting` | `min_lux` 5000, `start_hour` 6, `end_hour` 22, `intensity` 80 |

## 6. Calibración (`calibration`)

| Campo | Descripción |
|-------|-------------|
| `soil_dry[]` / `soil_wet[]` | ADC seco/húmedo por zona |
| `ph4` / `ph7` / `ph10` | Tensión de patrones pH |
| `flow_lpp` | Litros por pulso |
| `rain_mmp` | mm por pulso |
| `wind_khpp` | km/h por pulso |
| `tank_depth` | Profundidad del tanque (cm) |

## 7. Red (`network`)

`ssid`, `pass`, `hostname` (`invernadero`), `ap_ssid` (`Invernadero-AP`),
`ap_pass` (`invernadero`), `mqtt_host`, `mqtt_port` (1883), `mqtt_user`,
`mqtt_pass`, `ntp`, `tz` (-3), `timezone` (`America/Argentina/Buenos_Aires`),
`dns1` (8.8.8.8), `dns2` (1.1.1.1), `central_managed` (false), `central_url`,
`central_port` (443), `central_token`, `rs485_baud` (9600), `rs485_parity` (0),
`rs485_stop` (1).

## 8. Sensores habilitados (`sensors`)

`sht31`, `ds18b20`, `soil`, `light`, `co2`, `rain`, `wind`, `tank`, `flow`, `ph`,
`ec`, `exterior` (bool). Por defecto: `sht31/ds18b20/soil/light/tank/flow=true`.

## 9. Actuadores (`actuators`)

`pump` (bool), `valves` (4), `fans` (2), `extractors` (1), `lights` (1),
`heater`/`humidifier`/`roof`/`window`/`shade` (bool, `false`).

## 10. Zonas (`zones`)

Array de nombres: `["Zona 1","Zona 2","Zona 3","Zona 4", ...]` (máx. 8).
