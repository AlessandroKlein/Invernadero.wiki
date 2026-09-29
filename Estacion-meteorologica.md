# Estación meteorológica externa

> **Tipo:** Firmware (ESP32) | **Estado:** Estable | **Fecha:** 2026-09-29

## 1. Descripción

El ESP32 puede consultar una **estación meteorológica externa** que publique sus
datos en un **URL en formato JSON**. La petición la hace el ESP32 (la estación solo
publica el JSON) y el ESP32 decide qué campos escucha, porque cada estación publica
un esquema propio y puede enviar más datos de los necesarios.

## 2. Configuración

Se configura por web o por `PUT /api/v1/config`:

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

| Campo | Descripción |
|-------|-------------|
| `enabled` | Activa/desactiva la consulta |
| `url` | URL que publica el JSON (HTTP o HTTPS) |
| `interval_ms` | Frecuencia de consulta (por defecto 60000 = 1 min) |
| `root` | Subobjeto raíz dentro del JSON (opcional, p. ej. `"weather"`) |
| `key_temp` | Nombre del campo de temperatura (p. ej. `temp`) |
| `key_hum` | Campo de humedad (p. ej. `hum`) |
| `key_wind` | Campo de viento (p. ej. `ane`) |
| `key_rain` | Campo de lluvia (p. ej. `pluv`) |
| `key_pressure` | Campo de presión (p. ej. `pres`) |
| `key_light` | Campo de luz/radiación (p. ej. `lux`) |

Los nombres de campo (`key_*`) son **libres**: se adaptan al esquema real de cada
estación. Si un campo no aparece en el JSON, esa magnitud queda sin valor (sin error).

## 3. Lectura

```bash
curl http://invernadero.local/api/v1/weather
```

Respuesta (ejemplo):

```json
{
  "enabled": true,
  "available": true,
  "url": "http://192.168.1.50/weather.json",
  "temperature": 23.5,
  "humidity": 71,
  "wind_speed": 12.2,
  "rain": 0,
  "pressure": 1012.4,
  "light": 642
}
```

También se incluye en `/api/v1/status` (claves `weather`, `ext_temp`, `ext_hum`,
`wind`, `rain`, `pressure`).

## 4. Integración MQTT

Si MQTT está configurado, el ESP32 publica el resultado en:

```text
greenhouse/{device_id}/weather
```

El worker del servidor central lo guarda en `device_shadow.reported.weather`.

## 5. Usos previstos

Ventilación, techo (cerrar por lluvia/viento), sombreado, riego, alarmas y
predicción. Ver secciones 244–246 del `README.md`.
