# Visión del proyecto

## Problema

El análisis discrecional puede ser inconsistente por emociones, falta de registros o variación de criterios. Queremos estudiar si un agente asistido por Codex puede observar datos, aplicar reglas estables y documentar decisiones de forma reproducible.

## Hipótesis

Un proceso de análisis con zonas de oferta/demanda, ruptura en 1m, medición del último retroceso y gestión de riesgo determinista puede producir **decisiones más consistentes**, aunque no se presupone rentabilidad.

## Alcance inicial

- MES como mercado inicial; MNQ como estudio separado.
- TradingView para observación y rectángulos 30m/15m/5m.
- 1m para señales y evaluación del stop.
- Noticias/eventos previos a la sesión.
- Paper trading, reportes, diario, backtesting y estadísticas.
- Estrategia v0.2 **no validada**.

## Fuera de alcance por ahora

- Dinero real, ejecución autónoma live, copy-trading.
- Integración NinjaTrader, Tradovate o bróker.
- Promesas de éxito o optimización retrospectiva sin evaluación fuera de muestra.

## Éxito inicial

100% de señales con fuente, timestamp, versión, decisión, regla y cálculo; 0 operaciones que superen los límites en pruebas controladas; replay reproducible sin datos futuros; 60 sesiones históricas y 30 nuevas paper como plan de evaluación.
