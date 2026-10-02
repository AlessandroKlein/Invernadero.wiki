# Configuración

> **Tipo:** Web/API | **Estado:** Estable | **Fecha:** 2026-10-02

## 1. Principio

La configuración se guarda en **NVS** como JSON y es editable por la página web y
por la API (`PUT /api/v1/config`). No es necesario recompilar el firmware.

Deshabilitar un elemento significa "no se utiliza" (no provoca GPIO flotante ni
salidas accidentales). Al arrancar, todas las salidas van a estado seguro y luego
se carga configuración → hardware → sensores → automatización.

## 2. Fuente de configuración

| `configuration_source` | Quién administra |
|------------------------|------------------|
| `LOCAL` | Página web del ESP32 |
| `CENTRAL` | Servidor central (la web local queda en solo lectura) |

## 3. Versionado y rollback

- `config_version` se incrementa en cada cambio.
- Se guardan **CONFIG ACTUAL** y **CONFIG ANTERIOR** (rollback).
- Rollback vía `POST /api/v1/config/rollback`.

## 4. Niveles de reset

`POST /api/v1/reset` con `{"level": "..."}`:

| Nivel | Efecto |
|-------|--------|
| `network` | Restaura solo red/servidor/RS485 |
| `automation` | Restaura solo funciones y control |
| `factory` | Restablecimiento total de fábrica |

## 5. Valores por defecto (seguros)

- Temperatura: 18 / 24 / 28 °C (emergencia 35 °C), histéresis 2 °C.
- Humedad: 55 / 70 / 85 %, histéresis 5 %.
- Suelo: 35 / 55 / 70 %.
- Riego automático deshabilitado hasta configuración.
- CO₂, calefacción, techo e iluminación deshabilitados por defecto.

## 6. Conectividad inicial

1. ESP32 sin SSID configurado → arranca **Access Point** `Invernadero-AP` / `invernadero`.
2. El usuario configura WiFi → se une a la red local.
3. `mDNS`: `http://invernadero.local` (hostname configurable).
4. Si no conecta en 15 s, vuelve al AP de configuración.

## 7. Modo simulación

`simulation = true` genera datos sintéticos (temperatura, humedad, pH, EC, CO₂,
nivel, caudal) sin hardware, para probar la plataforma.

## 8. Estación meteorológica externa

El ESP32 puede consultar una estación meteorológica que publique JSON en un URL.
Los nombres de campo son configurables:

```json
{
  "weather": {
    "enabled": true,
    "url": "http://192.168.1.50/weather.json",
    "interval_ms": 60000,
    "root": "",
    "key_temp": "temp",
    "key_hum": "hum",
    "key_wind": "ane",
    "key_rain": "pluv",
    "key_pressure": "pres",
    "key_light": "lux"
  }
}
```

Ver [Estación meteorológica](Estacion-meteorologica).

## 9. Token de API (servidor central)

La web local tiene una sección **API / Servidor central** para **generar/revocar** un
token de API. Este token autoriza `PUT/POST/DELETE` desde el servidor central sin
depender de la sesión interactiva del administrador:

- Se almacena en una key NVS separada (`api_token`) y **nunca** se exporta en el JSON
  de configuración.
- Se genera aleatorio (128 bits) y se muestra **una sola vez** al crearlo.
- Endpoints: `POST /api/v1/token/rotate`, `POST /api/v1/token/revoke`,
  `GET /api/v1/token/status`. Se envía como `Authorization: Bearer <token>` o
  `X-Auth-Token: <token>`.
