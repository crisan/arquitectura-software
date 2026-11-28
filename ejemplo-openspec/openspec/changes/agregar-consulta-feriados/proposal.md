## Why

Los sistemas de cálculo de plazos (por ejemplo, vencimiento de pago de cotizaciones) necesitan saber si una fecha es día hábil. Hoy cada equipo mantiene su propia lista de feriados, con inconsistencias entre sistemas.

## What Changes

- Nueva API REST de solo lectura para consultar feriados de Chile por año y verificar si una fecha es día hábil.
- Fuente única de feriados cargada desde un archivo versionado en el repo.
- Fuera de alcance: administración de feriados vía API, otros países, feriados regionales.

## Capabilities

### New Capabilities
- `consulta-feriados`: consulta de feriados por año y verificación de día hábil.

### Modified Capabilities
<!-- Ninguna: es el primer cambio del proyecto. -->

## Impact

- Nuevo servicio Java (API REST) sin dependencias externas en tiempo de ejecución.
- Consumidores: sistemas de cálculo de plazos.
