## Context

Primer servicio del proyecto de ejemplo. Debe ser simple, sin base de datos y fácil de probar.

## Goals / Non-Goals

**Goals:**
- Fuente única y versionada de feriados.
- Respuestas deterministas, sin dependencias de red.

**Non-Goals:**
- Administrar feriados por API.
- Soporte multi-país.

## Decisions

- **Fuente de datos: archivo JSON en el repo (`feriados-cl.json`)**, cargado al iniciar. Alternativas descartadas: base de datos (sobredimensionado para datos que cambian una vez al año) y API externa (agrega dependencia de red y punto de falla).
- **Regla de día hábil en una clase de dominio pura** (sin framework), para poder probarla con tests unitarios sin levantar el servidor.
- **Fechas en ISO 8601** en toda la API, para evitar ambigüedad de formato.

## Risks / Trade-offs

- Cambios de feriados decretados a mitad de año requieren un nuevo despliegue. Aceptable por ahora; revisar si ocurre con frecuencia.
