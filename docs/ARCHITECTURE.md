# Arquitectura (vista simplificada)

> Vista **conceptual de alto nivel**. No representa la implementación real ni los detalles internos.

```
   ┌──────────┐
   │ Usuario   │
   └────┬─────┘
        │
   ┌────▼──────────────┐
   │ App de escritorio   │
   │ (Windows)           │
   └────┬──────────────┘
        │
   ┌────▼──────────────┐
   │ Base de datos local │
   └───────────────────┘
```

## Principios de producto

- **100 % local**: los datos no salen del equipo; sin servidores ni nube.
- **Offline-first**: funciona sin conexión.
- **Experiencia premium**: diseño y microinteracciones cuidadas.

## Lo que NO se documenta aquí (intencionadamente)

- Estructura interna (procesos, IPC, repositorios)
- Esquema de la base de datos local
- Sistema de diseño y *tokens* internos
- Empaquetado, autenticación y configuración

> Mostrar el valor del producto sin mostrar cómo está construido.
