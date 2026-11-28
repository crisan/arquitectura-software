## 1. Datos

- [ ] 1.1 Crear `feriados-cl.json` con los feriados del año vigente
- [ ] 1.2 Implementar la carga del archivo al iniciar con validación de formato

## 2. Dominio

- [ ] 2.1 Implementar la regla de día hábil (lunes a viernes, no feriado)
- [ ] 2.2 Tests unitarios: día normal, fin de semana, feriado en semana

## 3. API

- [ ] 3.1 Endpoint `GET /feriados/{anio}` con 404 si el año no existe
- [ ] 3.2 Endpoint `GET /dias-habiles/{fecha}` con 400 si la fecha es inválida
- [ ] 3.3 Tests de integración de ambos endpoints
