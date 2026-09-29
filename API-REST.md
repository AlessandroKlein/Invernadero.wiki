# API REST

> **Tipo:** API | **Estado:** Estable | **Fecha:** 2026-09-28

Base: `http://<IP>/api/v1/` (puerto 80).

## 1. Estado y lectura

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/status` | Estado general (temperatura, humedad, suelo, tanque, luz, bomba, ventilador, estado, versión) |
| GET | `/sensors` | Lista de sensores (con `quality`) |
| GET | `/weather` | Estación meteorológica externa (HTTP + JSON configurable) |
| GET | `/actuators` | Lista de actuadores |
| GET | `/zones` | Lista de zonas |
| GET | `/events` | Últimos eventos |
| GET | `/alarms` | Alarmas (severidad ≥ 2) |

## 2. Configuración

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/config` | Configuración JSON completa |
| PUT | `/config` | Actualiza configuración (JSON parcial o total) |
| GET | `/config/schema` | Esquema descriptivo |
| POST | `/config/rollback` | Restaura la configuración anterior |
| POST | `/reset` | Reset por nivel: `{"level":"network"\|"automation"\|"factory"}` |
| POST | `/factory-reset` | Restablecimiento de fábrica |

## 3. Control de actuadores

```
POST /api/v1/actuators
{"role":"pump","index":0,"output":100}   // o {"state":true}
```

Roles: `pump`, `valve`, `fan`, `extractor`, `heater`, `humidifier`, `light`,
`roof`, `window`, `shade`, `alarm`. Las órdenes manuales están sujetas a seguridad.

## 4. Identidad y capacidades

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/device` | UID, id, invernadero, perfil, firmware, hardware, esquema, canal, estado, causa de reinicio |
| GET | `/capabilities` | Lista de capacidades (`WIFI`, `I2C`, `SPI`, `ONEWIRE`, `RS485`, `MODBUS`, `PWM`, ...) |
| GET | `/diagnostics` | WiFi, RSSI, MQTT, sensores, heap, uptime, RS485 |

## 5. Red, RS485 y Modbus

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/network` | SSID, IP, MAC, RSSI, MQTT, NTP, zona horaria, DNS, servidor central, RS485 |
| GET | `/rs485` | Baudrate, paridad, TX/RX, CRC errors, timeouts, dispositivos |
| POST | `/rs485/scan` | Escaneo de bus (auto descubrimiento) |
| GET | `/modbus?slave=1&func=3&reg=0&qty=2` | Herramienta de lectura de registros |

## 6. Firmware y OTA

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/firmware` | Proyecto, versión, canal, perfil, esquema, protocolo |
| GET | `/ota` | Estado OTA y canal |

## 7. Ejemplo

```bash
curl http://invernadero.local/api/v1/status
curl -X PUT http://invernadero.local/api/v1/config \
     -H 'Content-Type: application/json' \
     -d '{"climate":{"temp_target":24}}'
```
