# API REST

> **Tipo:** API | **Estado:** Estable | **Fecha:** 2026-10-02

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
| GET | `/modbus/profiles` | Perfiles e instancias Modbus (V9: slave, registro, tipo, escala, provisioning) |

## 6. Firmware y OTA

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/firmware` | Proyecto, versión, canal, perfil, esquema, protocolo |
| GET | `/ota` | Estado OTA y canal |

## 7. Plataforma configurable (V8)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/modules` | Módulos embebidos (id, versión, estado, dependencias, capacidades) |
| GET | `/buses` | Buses registrados (I²C/SPI/UART/RS485/1-Wire/GPIO/CAN) y su estado/propietario |
| GET | `/hardware` | Catálogo de nodos de hardware (74HC595, MCP23017, ADC, SD, W5500, ...) |
| GET | `/sensors/catalog` | Catálogo configurable de sensores (id lógico, driver, bus, dirección, zona) |
| GET | `/actuators/catalog` | Catálogo configurable de actuadores (rol, tipo, bus, canal) |

## 8. Token de API (servidor central)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/token/rotate` | Genera un token nuevo (128 bits) y lo devuelve **una vez** (requiere auth) |
| POST | `/token/revoke` | Revoca el token actual (requiere auth) |
| GET | `/token/status` | `{"configured":bool,"length":n}` — nunca revela el token (requiere auth) |

El token autoriza `PUT/POST/DELETE` contra el dispositivo. Se envía como
`Authorization: Bearer <token>` o `X-Auth-Token: <token>`, igual que la sesión de
admin local. Se gestiona desde la página web (sección "API / Servidor central").

## 9. Salud, almacenamiento y observabilidad

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/health` | Health monitor: heartbeat por tarea, `stack_hwm`, `free_heap`/`min_free_heap`, uptime |
| GET | `/boot` | Contadores de reinicio (`boot_count`, `watchdog_count`, `brownout_count`, ...) |
| GET | `/storage` | Almacenamiento (LittleFS/SPIFFS/SD): montado, backend, bytes usados/totales |
| GET | `/logs` | Logs estructurados (nivel, módulo, mensaje) |

## 10. Ejemplo

```bash
curl http://invernadero.local/api/v1/status
curl -X PUT http://invernadero.local/api/v1/config \
     -H 'Content-Type: application/json' \
     -d '{"climate":{"temp_target":24}}'
curl -X POST http://invernadero.local/api/v1/token/rotate -H 'X-Auth-Token: <session>'
curl http://invernadero.local/api/v1/health
```
