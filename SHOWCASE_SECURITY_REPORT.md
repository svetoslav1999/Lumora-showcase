# 🔐 Informe de seguridad del showcase — Lumora

**Fecha:** 2026-06-02
**Repositorio de origen:** privado
**Repositorio público:** `Lumora-showcase`
**Demo pública:** `lumora-demo` (GitHub Pages)

---

## Clasificación de riesgo de copia

| Nivel | **BAJO** ✅ |
|---|---|
| Justificación | Solo se exponen propuesta de valor, funcionalidades de alto nivel y capturas con datos de demostración. El código (app Electron + base de datos local), la estructura interna y el empaquetado **no se publican**. La idea es replicable; la implementación, no. |

---

## Elementos eliminados respecto al repositorio privado

- ❌ **Código fuente** completo (main, preload, renderer, shared).
- ❌ **Quick-start** y comandos de desarrollo.
- ❌ **Credenciales por defecto** (`admin@lumora.app` / `admin123`).
- ❌ **Estructura de proyecto** y descripción de procesos/IPC.
- ❌ **Comandos de empaquetado** (NSIS, portable, generación de icono).
- ❌ **Lista de stack con versiones** (Electron 33, React 18, sql.js, etc.) — reducida a términos genéricos.
- ❌ Esquema de la base de datos local.

## Elementos publicados (seguros)

- ✅ Propuesta de valor, beneficios y casos de uso.
- ✅ Funcionalidades a alto nivel.
- ✅ **7 capturas reales** con datos de demostración (nombres ficticios, teléfonos *placeholder* `+34 600 100 00X`).
- ✅ Identidad de diseño a nivel descriptivo.
- ✅ Arquitectura conceptual de 3 cajas.

---

## Riesgos detectados y mitigación

| Riesgo | Detección | Mitigación |
|---|---|---|
| PII real en capturas | Auditoría visual de las 7 capturas | Datos sembrados: nombres ficticios y teléfonos *placeholder* secuenciales. Usuario "Administrador". Sin emails/direcciones reales. |
| Fuga de stack explotable | Revisión del README de origen | Reducido a términos genéricos; sin versiones. |
| Credenciales por defecto | Revisión del README de origen | Eliminadas del material público. |
| Secretos / claves | Revisión de ficheros copiados | No se copia ningún `.env` ni clave. La app es local y la demo estática. |

---

## Nivel de exposición

- **Código:** nulo. · **Base de datos:** ninguna (local en el producto; ausente en demo). · **Superficie de ataque de la demo:** nula (estática).
- **Datos:** solo datos de demostración en capturas.

## Posibilidad de ingeniería inversa

**Muy baja.** El material es descriptivo y visual; no hay artefactos del producto ni esquema de datos.

---

## Auditoría final

> *"¿Podría un desarrollador reconstruir este producto a partir de esta información?"*

**No.** Podría inspirarse en la UI y el concepto, pero tendría que implementar toda la lógica, la base de datos local y el diseño desde cero.

## Recomendaciones

- Mantener el repositorio de origen **privado**.
- Verificar datos de demostración antes de añadir nuevas capturas.
- No publicar credenciales por defecto ni el esquema de datos.
