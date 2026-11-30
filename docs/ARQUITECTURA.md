# Arquitectura objetivo

```text
Noticias + Calendario          Feed OHLCV y contrato CME
         \                       /
          v                     v
            Snapshot de contexto
                     |
          Codex / Analista visual
         TradingView + Computer Use
                     |
         Señal estructurada JSON
                     |
          Motor de riesgo .NET
      (reglas deterministas y tests)
                     |
                Decisión
      NO_SETUP / DESCARTADA / CANDIDATA_PAPER
                     |
            Diario + evidencias
                     |
          Backtesting / métricas
```

## Módulos propuestos (implementación futura)

- `market-data/`: velas OHLCV, timestamps, contrato, frescura, sesiones y calendario.
- `analysis/`: detección de rangos, zonas rectangulares y ruptura en 1m.
- `risk-engine/`: sizing, presupuesto, max loss, comisiones, deslizamiento, bloqueo.
- `paper-engine/`: órdenes virtuales y simulación de fills; NO se implementa antes de pruebas.
- `research/`: fuentes y distinción evidencia/hipótesis.
- `journal/`: logs append-only y estadísticas.
- `dashboard/`: interfaz Angular, opcional.
- `scheduler/`: tareas acotadas; Computer Use no equivale a monitor continuo.

## Decisión de tecnología

Objetivo .NET + PostgreSQL + Angular. El repo comienza sólo con especificaciones y plantillas; evitar código prematuro hasta definir datos y contratos.

## Esquema lógico del evento

`decision_id`, `strategy_version`, `timestamp_utc`, `market_session_tz`, `instrument`, `contract`, `feed`, `observations`, `zone_ids`, `trigger`, `entry`, `stop`, `target`, `quantity`, `costs`, `risk_check`, `decision`, `reason_codes`, `evidence_refs`, `paper_result`.

Separar el **análisis narrativo** de las reglas de ejecución y los límites del motor de riesgo.
