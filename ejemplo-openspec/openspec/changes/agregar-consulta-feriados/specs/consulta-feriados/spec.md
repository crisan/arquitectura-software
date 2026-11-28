## ADDED Requirements

### Requirement: Listar feriados por año
El sistema SHALL exponer `GET /feriados/{anio}` y devolver la lista de feriados de Chile de ese año, ordenados por fecha ascendente.

#### Scenario: Año con feriados cargados
- **WHEN** el cliente consulta `GET /feriados/2026`
- **THEN** el sistema responde 200 con la lista de feriados de 2026, cada uno con fecha (ISO 8601) y nombre

#### Scenario: Año sin datos
- **WHEN** el cliente consulta un año que no está cargado
- **THEN** el sistema responde 404 con un mensaje que indica el año no disponible

### Requirement: Verificar día hábil
El sistema SHALL exponer `GET /dias-habiles/{fecha}` y devolver si la fecha es día hábil. Un día hábil es lunes a viernes que no sea feriado.

#### Scenario: Día laboral normal
- **WHEN** el cliente consulta un martes que no es feriado
- **THEN** el sistema responde 200 con `habil: true`

#### Scenario: Fin de semana
- **WHEN** el cliente consulta un sábado o domingo
- **THEN** el sistema responde 200 con `habil: false` y motivo `FIN_DE_SEMANA`

#### Scenario: Feriado en día de semana
- **WHEN** el cliente consulta un feriado que cae de lunes a viernes
- **THEN** el sistema responde 200 con `habil: false`, motivo `FERIADO` y el nombre del feriado

#### Scenario: Fecha inválida
- **WHEN** el cliente envía una fecha que no cumple ISO 8601
- **THEN** el sistema responde 400
