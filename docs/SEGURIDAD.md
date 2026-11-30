# Seguridad y controles

1. **Paper only**: no dinero real. NinjaTrader y Codex **desconectados** por decisión explícita del proyecto.
2. **Fail closed**: sin precios recientes, fuente o contrato verificable, zona horaria confirmada, stop, objetivo, cálculo de costes o estado de sesión -> `NO_OPERAR`.
3. **Risk gate**: motor determinista independiente; límite 0,25% por trade, 1% por día, 3 por sesión, una posición abierta; no modificar stops para encajar operaciones.
4. **Aprobación**: no ejecutar siquiera órdenes en plataformas demo externas hasta que se autorice expresamente.
5. **Inmutabilidad**: registrar la propuesta original y sus cambios por eventos, no reescribir una decisión pasada.
6. **Datos**: no versionar cuentas, tokens, cookies, API keys, estados privados, ni grabaciones completas de pantalla sin revisar.
7. **Estadística**: backtesting sin look-ahead; comisiones, spread, deslizamiento y rollovers; separar evaluación fuera de muestra.
8. **Sin promesas**: los filtros y stops no garantizan pérdidas máximas exactas por gaps o deslizamiento.
