# MQTT y WebSocket

> **Tipo:** API/Red | **Estado:** Estable | **Fecha:** 2026-09-28

## 1. MQTT

Se activa si `mqtt_host` está configurado. Tópicos con prefijo
`greenhouse/<device_id>`:

| Tópico | Dirección | Contenido |
|--------|-----------|-----------|
| `greenhouse/GH001/state` | ESP32 → broker | Estado general |
| `greenhouse/GH001/sensors` | ESP32 → broker | Lecturas de sensores |
| `greenhouse/GH001/actuators` | ESP32 → broker | Estado de actuadores |
| `greenhouse/GH001/weather` | ESP32 → broker | Estación meteorológica externa (si `weather.enabled`) |
| `greenhouse/GH001/cmd` | broker → ESP32 | Comandos (suscripción) |

Publicación cada 10 s en `loop()`. Estructura jerárquica prevista para el
servidor central: `.../telemetry`, `.../events`, `.../alarms`, `.../config`,
`.../commands`, `.../ota`, `.../rs485/#`.

## 2. WebSocket

Endpoint `ws://<IP>:81/ws` para datos en tiempo real (el dashboard se actualiza
sin recargar). Eventos previstos:

```json
{ "type": "sensor_update", "sensor": "TEMP-01", "value": 24.7, "unit": "C" }
{ "type": "alarm", "severity": "WARNING", "message": "Sin caudal" }
{ "type": "device_state", "state": "RUN" }
```

## 3. Telemetría (modelo común)

```json
{
  "timestamp": "2026-09-28T12:00:00-03:00",
  "device_id": "GH001",
  "resource_id": "TEMP-01",
  "value": 24.6,
  "unit": "C",
  "quality": "GOOD"
}
```

`quality`: `GOOD | WARNING | INVALID | TIMEOUT | OUT_OF_RANGE | CALIBRATION | DISCONNECTED`.

## 4. Autonomía

Si MQTT/HTTPS fallan, el dispositivo sigue funcionando con la última
configuración válida almacenada localmente; los históricos se conservan y se
sincronizan al recuperar la conexión.
