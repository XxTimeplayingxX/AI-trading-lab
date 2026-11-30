# AI Trading Lab

Laboratorio de investigación, análisis técnico y **paper trading** para futuros sobre índices de EE. UU., con asistencia de Codex.

**Estado:** fase documental / prototipo. Ningún bot de ejecución está activo.

## Propósito

Construir y medir un agente que:
1. Consulte noticias y calendario económico con fuentes y fechas.
2. Analice gráficos 30m/15m/5m y señales 1m.
3. Dibuje zonas rectangulares de oferta y demanda en TradingView cuando Computer Use esté habilitado.
4. Proponga **comprar, vender o no operar**, y explique las evidencias observables, los cálculos y la regla aplicada.
5. Valide riesgo mediante un módulo independiente.
6. Registre todas las propuestas y descartes, y evalúe sus resultados con datos reproducibles.

**No es un sistema rentable demostrado. No utiliza dinero real. NinjaTrader permanece DESCONECTADO hasta una decisión explícita.**

## Estado inicial

- Estrategia en estudio: [`strategies/ts-inspired/ESTRATEGIA.md`](strategies/ts-inspired/ESTRATEGIA.md) (v0.2, sin modificar).
- Contexto para Codex: [`AGENTS.md`](AGENTS.md).
- Visión y criterios: [`docs/VISION.md`](docs/VISION.md).
- Arquitectura: [`docs/ARQUITECTURA.md`](docs/ARQUITECTURA.md).
- Etapas: [`docs/ROADMAP.md`](docs/ROADMAP.md).
- Seguridad: [`docs/SEGURIDAD.md`](docs/SEGURIDAD.md).
- Documentación de fuentes: [`research/FUENTES.md`](research/FUENTES.md).
- Plantillas de auditoría: [`templates/DECISION.md`](templates/DECISION.md) y [`templates/INFORME-SESION.md`](templates/INFORME-SESION.md).
- Configuración inicial: [`config/lab.example.json`](config/lab.example.json).

## Convenciones

La explicación de una decisión registra **evidencia, condiciones, cálculos, reglas y resultado**. No solicita ni almacena razonamientos internos privados del modelo.

Cada decisión debe indicar `strategy_version`, `data_timestamp`, `source`, `risk_check` y `decision`; nunca modificar entradas históricas retrospectivamente.

## Siguientes pasos

Crear motor de datos reproducible, pruebas del riesgo y replay antes de cualquier ejecución paper. Mantener fuera de Git credenciales, datos sensibles y snapshots voluminosos.

## Fuentes

Lección 7 de Efinancial Academy, capturas compartidas por el usuario; la relación con la estrategia actual de Trader Sociologist **no está confirmada**. Ver `research/FUENTES.md`.