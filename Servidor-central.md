# Servidor central

> **Tipo:** Backend/Web | **Estado:** En desarrollo | **Fecha:** 2026-10-02

## 1. Descripción

Aplicación **independiente del firmware** que supervisa y administra múltiples
invernaderos/ESP32. El ESP32 sigue siendo el controlador de campo autónomo; el
servidor es la capa de supervisión, históricos, configuración, alarmas y OTA.

## 2. Stack

| Capa | Tecnología |
|------|-----------|
| Frontend | HTML + CSS + JS (Chart.js, mqtt.js por CDN) |
| Backend / API | PHP 8.2 + Apache (front controller) |
| Base de datos | PostgreSQL 16 |
| Mensajería | Mosquitto (MQTT 1883 + WebSocket 9001) |
| Orquestación | Docker Compose |

## 3. Estructura (`server/`)

```
server/
├── docker-compose.yml
├── Dockerfile + apache.conf
├── composer.json + .env.example
├── config/config.php          # configuración (env)
├── db/init/                   # 001-003 schema + 004 seed
├── src/                       # Database, Auth, Response, Api (REST)
├── public/                    # index.php (router) + dashboard
├── mqtt/                      # mosquitto.conf + worker.php
└── docs/ARQUITECTURA.md
```

## 4. Puesta en marcha

```bash
cd server
cp .env.example .env
docker compose up -d --build
docker compose exec php php mqtt/worker.php   # bridge MQTT -> DB
```

- Dashboard: http://localhost:8080 · API: http://localhost:8080/api/v1
- Adminer: http://localhost:8081 · MQTT: 1883 / WS 9001
- Usuario por defecto: **admin / password**.

## 5. Flujo de datos

```
ESP32 ──MQTT greenhouse/{id}/#──▶ Mosquitto ──▶ worker.php ──▶ PostgreSQL
Dashboard ◀──API REST /api/v1/*── PHP/Apache ◀── PostgreSQL
Dashboard ◀──MQTT over WebSocket (9001)── Mosquitto
```

## 6. API REST (resumen)

`POST /api/v1/auth/login` (JWT) · `GET /api/v1/status` · `GET/POST /api/v1/greenhouses`
· `GET /api/v1/devices` · `GET /api/v1/devices/{id}` · `.../{id}/sensors|actuators|alarms`
· `GET/POST .../{id}/readings` · `GET/PUT .../{id}/shadow` · `GET/POST .../{id}/config`
· `POST .../{id}/ota` · `GET /api/v1/firmware` · `POST /api/v1/firmware/upload`
· `GET /api/v1/events`.

## 7. Modelo de datos

Separación **definición** vs **telemetría**: `devices`, `sensors`, `actuators`,
`zones`, `greenhouses` (definición); `sensor_readings`, `actuator_states`, `events`,
`alarms` (telemetría); `configurations` (versionada) y `device_shadow`
(desired/reported). Ver `db/init/*.sql`.

## 8. Seguridad

JWT (Bearer) · contraseñas bcrypt (`password_hash`) · MQTT anónimo solo en
desarrollo (habilitar usuario/clave + TLS/MQTTS en producción).

El servidor central puede autenticar sus órdenes de control contra el **token de
API** del dispositivo (`Authorization: Bearer <token>` o `X-Auth-Token`), generado
desde la web local del ESP32 (ver [Configuración](Configuracion) §9 y
[API REST](API-REST) §8). Guardar el token cifrado en el servidor y rotarlo
periódicamente.

## 9. Integración meteorológica

El worker MQTT también ingesta `greenhouse/{id}/weather` (estación meteorológica
externa consultada por el ESP32) y lo guarda en `device_shadow.reported.weather`.
Ver [Estación meteorológica](Estacion-meteorologica).

## 10. Tema claro/oscuro

El dashboard incluye toggle claro/oscuro (🌙/☀️) persistido en `localStorage`
(`gh_theme`), coherente con el design system (ver `DESIGN-SYSTEM.md` y [Frontend](Frontend)).

## 11. Actualización OTA (botón)

El dashboard incluye una vista **Firmware** para subir un `.bin` y actualizar
dispositivos con un clic. Ver [OTA y actualización](OTA-y-Actualizacion). El flujo
publica un comando MQTT `greenhouse/{id}/cmd` y el ESP32 descarga, verifica SHA-256 e
instala sin perder configuración (NVS) ni datos (SPIFFS), con rollback automático.

## 12. Dudas / decisiones

Ver `docs/DUDAS-Y-DECISIONES.md` y `server/docs/ARQUITECTURA.md`.
