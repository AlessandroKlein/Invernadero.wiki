# Frontend (style guide / preview)

> **Tipo:** Web | **Estado:** Estable | **Fecha:** 2026-09-28

## 1. Descripción

Página HTML **autocontenida** que muestra los estilos y componentes visuales del
frontend del proyecto. Sirve como referencia del **design system** compartido
entre:

- el **dashboard local del ESP32** (web embebida en `include/web/WebAssets.hpp`), y
- el **dashboard central del servidor** (rama `server`, PHP + PostgreSQL + MQTT).

## 2. Ubicación

- Rama `main`: `docs/frontend-preview.html`.
- No requiere build ni servidor: se abre directamente en el navegador.

```text
start docs\frontend-preview.html
```

## 3. Contenido

- Paleta de color (tokens CSS `--bg/--panel/--panel2/--text/--muted/--accent/--warn/--danger`).
- Tipografía (Fraunces / JetBrains Mono / system-ui).
- Botones (primario / secundario / peligroso / dispositivo).
- Estados (dots `online/offline/warn/alarm`).
- Barra de aplicación, navegación lateral.
- Tarjetas de sensor (tiles), actuadores, alarmas, tablas.
- Roles (RBAC), chips de selección, login, modal, formularios.
- Tema claro/oscuro (toggle + persistencia en `localStorage`).
- Composición completa de la vista de dispositivo y la variante embebida del ESP32.

## 4. Release asociado

- **`frontend-preview-v1.1.0`** con el HTML adjunto como artefacto (tema claro/oscuro).
  La preview vive en `main`; la rama `frontend-preview` fue eliminada por ser
  redundante con `main`.

## 5. Design System

El estándar visual y de ingeniería está documentado en `DESIGN-SYSTEM.md`
(paleta slate + verde, tokens claro/oscuro, patrones de módulos). La preview es
la referencia visual de ese estándar.

## 6. Repositorio

- https://github.com/AlessandroKlein/Invernadero (rama `main`).
