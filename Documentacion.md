# Documentación y wiki (estándar)

> **Tipo:** Referencia | **Estado:** Estable | **Fecha:** 2026-10-02
>
> Estándar reutilizable para documentar cualquier proyecto de forma profunda y
> uniforme. Documento fuente completo:
> [`docs/ESTANDAR-DOCUMENTACION.md`](https://github.com/AlessandroKlein/Invernadero/blob/main/docs/ESTANDAR-DOCUMENTACION.md).

## 1. Estructura mínima de la wiki

| Página | Contenido |
|--------|-----------|
| `Home` | Resumen, características, acceso rápido, índice |
| `Arquitectura` | Diagrama de capas/módulos y estructura de carpetas |
| `Hardware-y-Conexiones` | Mapa de pines + **conexiones detalladas** |
| `Decisiones` | ADRs con contexto y consecuencias |
| `Registro-de-cambios` | Modificaciones por archivo (qué/por qué/cómo) |
| `Compilacion`/`Deploy` | Cómo compilar, flashear, desplegar |
| `Glosario` | Términos en lenguaje simple |
| `Evolucion`/`Roadmap` | Estado actual (✅/❌) y plan |

## 2. Conexiones (hardware/electrónica)

Cada componente se documenta con una ficha que responde:

```text
Interfaz · pines/dirección · resistencias (pull-up, divisor) ·
capacitores (desacople/filtro) · tensión · protecciones · estado seguro
```

Ejemplo:

```markdown
### SHT31
| Elemento | Valor |
|----------|-------|
| Interfaz | I²C 0x44 |
| Resistencia | pull-up 4,7 kΩ en SDA/SCL |
| Capacitor | 100 nF de desacople |
| Conexión | VDD→3,3 V · SDA→21 · SCL→22 |
```

## 3. Registro de cambios por archivo

```markdown
### `ruta/al/archivo`
- **Qué:** …
- **Por qué:** …
- **Cómo:** …
- **Impacto:** …
- **Referencia:** issue #N / commit / ADR-NNNN
```

## 4. Cómo se publica

- **Wiki nativa de GitHub**: por repositorio (`.wiki.git`), rápida pero no compartida.
- **Docs-as-code**: Markdown en git + MkDocs/Docusaurus → GitHub Pages/ReadTheDocs.
- **Repositorio de documentación compartido** (recomendado): un único repo `wiki/`
  con una carpeta por proyecto y MkDocs Material.

Ver el detalle en el documento fuente.
