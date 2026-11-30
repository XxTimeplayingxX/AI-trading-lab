# AI Trading Lab — Estrategia de zonas, ruptura y retroceso (v0.2)

**Fecha de actualización:** 2026-11-20  
**Estado:** investigación y paper trading; **NO VALIDADA**  
**Mercado objetivo:** futuros sobre índices (empezar por MES; estudiar MNQ por separado)  
**Plataforma de observación:** TradingView; **NinjaTrader/Codex: NO CONECTAR TODAVÍA**  
**Regla de seguridad:** ninguna operación con capital real; no hay ejecución automática hasta completar pruebas y habilitar explícitamente una cuenta de simulación.

> **Procedencia.** Esta versión conserva las decisiones de `TS-Inspired Breakout v0.1` y añade el contenido legible de las **capturas de ocho páginas distintas** de «Lección 7: Operativa – Estrategia – Aspectos fundamentales para diseñar una estrategia – La operativa y estrategia que utilizamos», **Efinancial Academy** (se recibieron once imágenes, con algunas páginas repetidas). Documento enlazado por el usuario: https://drive.google.com/file/d/1UZynDYHDw7T2RugXBMTkMuTkm0lmJw2s/view?usp=sharing . **La consulta directa al archivo de Drive falló por falta de permisos (403); el análisis se fundamenta en las imágenes adjuntas.** No está establecido que este material sea la estrategia propia de `@trader_sociologist` ni que utilice actualmente esos mismos parámetros.

## 1. Fuente, recuerdos e hipótesis: mantener separados

| Etiqueta | Qué significa | Ejemplos |
|---|---|---|
| `CURSO` | Afirmación que aparece en las imágenes de la Lección 7 de Efinancial Academy | Velas de 1 minuto; volumen; dos modalidades de entrada; horarios desde la vela 9:31 |
| `RECUERDO_USUARIO` | Recuerdo del usuario sobre Trader Sociologist, sin verificación independiente | Esperar ruptura de resistencia y medir último retroceso; no entrar si el riesgo es excesivo; referencia al 1% diario |
| `LAB_PROPUESTO` | Regla que definimos nosotros para volver la operativa medible | Rectángulos 30m/15m/5m, cierre de 1m, riesgo 0,25% por operación y mínimo 1,5R neto |
| `PENDIENTE` | Parámetro no definido en las imágenes o necesitado de validación | Tipo de volumen y umbral exacto por instrumento, horario de fin, criterios cuantitativos de confianza |

**Advertencia metodológica:** no atribuirle a Trader Sociologist los valores de la academia. No tratar resultados históricos citados por el curso como rendimientos verificados ni repetibles.

## 2. Conceptos centrales del curso (`CURSO`)

### 2.1 Operativa ≠ estrategia

- **Operativa:** forma de leer el mercado e identificar posibles operaciones; puede consistir en rebotes, rupturas, retrocesos, seguimiento de tendencia o combinaciones de ellos.
- **Estrategia:** parámetros que determinan **cómo y cuándo** se usa la operativa: capital, gestión de riesgo, entradas por día, horario, número de contratos, stops, objetivos y restricciones.
- Una misma operativa puede utilizarse con estrategias muy diferentes y resultados diferentes. Una estrategia necesita reglas explícitas, pruebas estadísticas y adaptación al capital; la claridad ayuda a reducir decisiones emocionales.
- La lección identifica **cuatro aspectos fundamentales**: **capital**, **gestión de riesgo**, **reglas de entrada** y **operativa**.
- No se requiere una tasa de aciertos del 100%; la evaluación debe mirar **rentabilidad y riesgo a largo plazo**. Backtesting y simulación son necesarios, pero no garantizan beneficios futuros.

### 2.2 Parámetros generales extraídos de las imágenes

| Parámetro de la lección | Contenido visto | Tratamiento en AI Trading Lab |
|---|---|---|
| Temporalidad | **1 minuto** | Será la temporalidad de la señal y eventual entrada; 30m/15m/5m aportan contexto y zonas, como diseño propio |
| Gráficos | Velas japonesas y volumen | Registrar OHLCV y capturas; verificar fuente, zona horaria y significado del volumen |
| Ratio | **1:1 hasta 1:3**, según confianza del movimiento | Fuente, **no obligación del laboratorio**; comparar su desempeño frente al filtro experimental de ≥1,5R neto |
| Hora inicial de entrada | **A partir de la vela de las 9:31**, después de la apertura del mercado | Interpretar como hora de la sesión estadounidense **pendiente de confirmar la zona horaria del curso**; programar con `America/New_York` sólo después de validarlo |
| Stop máximo | **Variable** según dinámica del mercado | El curso no proporciona una cifra única; el laboratorio dimensionará con el último retroceso y presupuesto monetario |
| Capital recomendado | **Mínimo USD 10.000 por contrato** para futuros; describe **USD 15.000 por contrato** como óptimo | Dato histórico del material; no equivale a requisito oficial de margen ni garantiza que el capital sea suficiente hoy |
| Salida | Por take-profit o stop-loss | En simulación, toda propuesta necesita stop y objetivo antes de ejecutarse |
| Contexto de mercado | Tendencia/microtendencia; corridas, retrocesos y distribución | Registrar tipo de estructura previo a la señal |

**Estadísticas históricas citadas por el curso (`CURSO`, no auditadas):** para 2018 se menciona un máximo drawdown de **USD 4.695 por contrato**, una rentabilidad final de **USD 13.267 por contrato** y una referencia cercana al **90% del capital óptimo**. Esas cifras son **declaraciones del material educativo**, sin desglose verificable de operaciones, comisiones, futuros operados, metodología ni auditoría; **no** se incorporan como expectativa de rendimiento del laboratorio.

### 2.3 Cómo identifica las zonas el material (`CURSO`)

La lección menciona una combinación de:

1. **Volumen relevante.** Como ejemplo del Nasdaq-100, menciona alrededor de **2.500 transacciones por minuto**. El término, instrumento y proveedor del dato deben verificarse; **no convertirlo en umbral universal para MES/MNQ**, ni equiparar automáticamente transacciones a contratos negociados.
2. **Rebotes de velas en soporte/resistencia**, observando la acción del precio.
3. **Velas con intención respaldadas por volumen.**
4. **Ruptura de zonas de volumen relevante y posterior retesteo**.
5. **Tendencia o microtendencia**, con seguimiento a favor o contra tendencia (la segunda requiere confirmación adicional, según el enfoque del curso).
6. **Estructura:** corridas, retrocesos y distribución.

### 2.4 Dos modalidades de entrada de la lección (`CURSO`)

- **Pullback o retesteo de zona importante:** la lección lo califica como **agresivo**.
- **Rompimiento de zona:** la lección lo califica como **conservador**.

No se especifica en las imágenes una fórmula exacta para definir ruptura, retesteo, swing, stop, tamaño de contrato o confianza. Las reglas cuantitativas siguientes pertenecen al **laboratorio**, no a la academia.

## 3. Diseño de nuestra operativa (`LAB_PROPUESTO`)

### 3.1 Contexto y rectángulos de TradingView

En lugar de una línea única, **cada nivel se define como un intervalo** `[precio_inferior, precio_superior]`, con fuente y hora. Computer puede dibujarlo usando la herramienta Rectángulo de TradingView (atajo Windows `Alt+Shift+R` cuando esté disponible), comprobando visualmente el resultado.

| Color | Temporalidad | Función |
|---|---|---|
| Rojo | 30m | Oferta/resistencia estructural; revisar también demanda 30m con verde |
| Naranja | 15m | Zonas de oferta/resistencia intermedia |
| Amarillo | 5m | Zona operativa y límites de consolidación |
| Verde | Cualquier temporalidad, con etiqueta | Demanda/soporte |

**Registrar por rectángulo:** `zone_id`, instrumento/contrato, temporalidad, inicio/fin temporal, límite inferior/superior, color, motivo (rebote, volumen, ruptura, retesteo), número de contactos, estado (vigente/atravesada/inválida) y captura. Si una zona coincide entre temporalidades, registrar **confluencia**; no sumarla como si fueran zonas independientes.

Los colores son una convención visual, **no una medición automática de fuerza**. Evitar zonas arbitrariamente anchas: comparar su ancho con la volatilidad y con la distancia al stop.

### 3.2 Secuencia desde contexto hasta entrada

1. **30m:** definir tendencia/rango y las zonas mayores, sin anticipar movimientos.
2. **15m:** marcar zonas intermedias y localizar la zona contraria que limita el recorrido potencial.
3. **5m:** marcar la consolidación o zona de origen del movimiento.
4. **1m:** observar la interacción con el rectángulo operativo, el volumen relativo y el último retroceso confirmado.
5. Calcular riesgo monetario, costes estimados, recorrido libre y restricciones. **Si cualquiera falla → NO OPERAR**.

### 3.3 Variante A — Ruptura confirmada (`LAB_PROPUESTO`)

- Construir el rectángulo candidato con las **12 velas previas de 1 minuto totalmente cerradas**; sus límites son el máximo de `high` y el mínimo de `low` de esa ventana. No incluir la vela de señal ni datos futuros.
- En compra: una vela de 1m **cierra al menos 1 tick por encima** del límite superior. En venta: cierra al menos 1 tick por debajo del límite inferior.
- La dirección y el espacio hasta la zona contraria deben ser compatibles con el contexto 15m/30m. No abrir una compra directamente contra una resistencia mayor próxima ni venta contra demanda mayor próxima.
- Confirmar la existencia de un **último swing** ya conocido a la hora de la señal: pivote con 2 velas anteriores y 2 posteriores, **ambas posteriores ya cerradas antes de entrar**. Si no hay swing confirmado, descartar.
- Stop largo: un tick por debajo del swing low; stop corto: un tick por encima del swing high. **Nunca moverlo para reducir artificialmente la distancia**.
- Proponer operación tras el cierre; el simulador utilizará precio **ejecutable posteriormente**, con spread, comisiones y deslizamiento. No simular entrada perfecta retroactiva al precio de cierre.

### 3.4 Variante B — Ruptura + retesteo (`LAB_PROPUESTO`)

- Esperar primero la ruptura definida arriba, sin ejecutar.
- Esperar que el precio vuelva a tocar la **zona ya identificada** (rectángulo), sin invalidar la estructura según regla objetiva todavía por calibrar.
- Confirmar en 1m que recupera el sentido de la ruptura, con una vela cerrada y un swing válido.
- Recalcular entrada/stop/objetivo con información disponible en ese momento. Descartar si desaparece el espacio o aumenta demasiado el stop.
- Guardar las estadísticas de **A y B por separado**; una buena racha no autoriza mezclar criterios a mitad de una prueba.

> Nota: los nombres A y B describen nuestro algoritmo. No deben confundirse con las etiquetas «agresivo» y «conservador» usadas por la academia.

### 3.5 Volumen y confianza: hipótesis bajo prueba

- **Del curso:** volumen relevante y velas con intención son componentes importantes; el ratio puede variar de 1:1 a 1:3 según confianza.
- **Nuestra propuesta inicial:** registrar el volumen de la vela de ruptura respecto a la **mediana de las 20 velas de 1m anteriores**, sin introducir inicialmente un umbral obligatorio; después comparar subconjuntos con volumen relativo bajo/medio/alto.
- No inventar una puntuación de «confianza» como si fuera probabilidad estadística. Clasificarla cualitativamente solo con reglas visibles y **evaluar primero** si discrimina resultados.
- No reutilizar el umbral de «2.500 transacciones/minuto» para MES, MNQ o distintos proveedores sin pruebas del instrumento y del tipo de dato.

## 4. Estrategia de gestión de capital y riesgo (`LAB_PROPUESTO`)

| Variable | Valor inicial del experimento | Procedencia |
|---|---:|---|
| Capital virtual | USD 10.000 | Configuración previa del laboratorio; **coincide** con el mínimo citado por la lección, pero no lo valida |
| Riesgo máximo presupuestado por trade | **0,25%** del equity = USD 25 al inicio | Regla nuestra, no valor indicado por la lección |
| Pérdida máxima diaria | **1%** del equity al iniciar el día = USD 100 iniciales | Recuerdo del usuario; interpretación como **límite diario** pendiente de verificar con Trader Sociologist |
| Contratos | Máximo 1 y solo si cabe en el presupuesto | Control nuestro |
| Operaciones | Máximo 3 por sesión; una posición simultánea | Control nuestro |
| Ratio mínimo de aceptación | **1,5:1 neto** tras costes | Filtro nuestro; comparar con los ratios 1:1–1:3 citados por el curso |
| Inicio operativo | No antes de apertura + primera vela 1m completada | Compatible con el texto «desde vela 9:31»; hora precisa pendiente |
| Fin operativo | **11:30 `America/New_York` como hipótesis**, no como regla del curso | Ensayo nuestro, sujeto a evaluación |
| Noticias alto impacto | Pausa para entradas 10 min antes y 10 min después | Ensayo nuestro |
| Cuenta | Exclusivamente simulación; NinjaTrader y Codex desconectados | Decisión del proyecto |

**Riesgo por contrato MES:** `abs(entrada − stop) × USD 5/punto + comisiones ida/vuelta + deslizamiento estimado`. Tick MES = 0,25 puntos = USD 1,25. Verificar especificación CME vigente y contrato negociado antes de calcular.

**Número admisible de contratos:** `min(1, floor(presupuesto_por_operación / riesgo_por_contrato))`, después de comprobar pérdida diaria restante, máximo de posiciones y requisitos de simulación. Si es cero: **NO OPERAR**, incluso si el gráfico se ve atractivo. Mantener bloqueo ante datos inciertos, contrato incorrecto, stop ausente o noticias críticas.

**Límite diario:** considerar PnL realizado y flotante, comisiones y la peor pérdida estimada de una posición nueva. Interrumpir propuestas cuando se agotó el presupuesto. El stop y el límite **no garantizan** una pérdida máxima estricta por gaps o deslizamiento.

### Ejemplo ficticio (no cotización vigente)

- MES: entrada 6.000, stop 5.996 → 4 puntos × USD 5 = **USD 20** de exposición por precio.
- Supuestos totales de comisiones/deslizamiento: USD 4 → riesgo estimado **USD 24**, dentro del presupuesto de USD 25.
- Objetivo 6.008 → beneficio bruto USD 40; neto supuesto USD 36 → ratio **36/24 = 1,5R**. Solo candidato si zonas, horario y contexto son válidos.
- Si el último retroceso requiere stop 5.992 → 8 puntos × USD 5 + USD 4 = **USD 44**, por encima del límite → **DESCARTAR**, nunca acercar artificialmente el stop.

## 5. Protocolo diario del agente (sin ejecutar operaciones)

1. **Previo a la sesión:** consultar calendario de anuncios con fuentes y hora de publicación; comprobar calendario bursátil y contrato futuro activo.
2. **Inspección 30m → 15m → 5m:** dibujar y etiquetar rectángulos. Registrar valores exactos, no deducir precios ilegibles de una captura.
3. **Seguimiento de 1m:** procesar **velas cerradas** y proponer señales; identificar el último retroceso antes de calcular el stop.
4. **Filtro:** volumen/contexto, espacio hasta zona opuesta, ratio neto, noticias, capital, pérdida diaria.
5. **Decisión estructurada:** `NO_SETUP`, `DESCARTADA`, `CANDIDATA_PAPER`. La fase actual NO envía órdenes a NinjaTrader.
6. **Diario inmutable:** guardar captura/valores, hora, motivo, versión de reglas, costes asumidos y eventual desenlace de paper trading.
7. **Cierre diario:** resumir aciertos, errores, rechazos, drawdown y métricas. No modificar las reglas después de conocer el resultado de una operación.

## 6. Máquina de estados sugerida para implementación

`SIN_DATOS → CONTEXTO_VALIDADO → ZONA_MARCADA → RUPTURA_DETECTADA → RETROCESO_VERIFICADO (si variante B) → RIESGO_VALIDADO → CANDIDATA_PAPER / DESCARTADA → REGISTRO`

Para cada transición registrar timestamp, datos usados y razón. Ningún estado permite una orden real. La ejecución paper, si se implementa más adelante, será gestionada por un **motor de riesgo independiente** del modelo.

### Motivos codificados de rechazo

`SIN_DATOS`, `SIN_ZONA`, `SIN_RUPTURA`, `SIN_SWING_CONFIRMADO`, `ZONA_CONTRARIA_CERCA`, `STOP_EXCESIVO`, `RR_NETO_INSUFICIENTE`, `FUERA_DE_HORARIO`, `NOTICIA_ALTO_IMPACTO`, `LIMITE_DIARIO`, `MAX_TRADES`, `POSICION_ABIERTA`, `CONTRATO_NO_VALIDADO`, `VOLUMEN_NO_VERIFICADO`.

## 7. Campos obligatorios del diario

- `strategy_version`, `variant`, `source_tag` (CURSO/RECUERDO_USUARIO/LAB_PROPUESTO), fecha/hora con timezone.
- Instrumento, mes de vencimiento, feed, timestamp y OHLCV de barras utilizadas; ¿datos retrasados?
- IDs y límites de rectángulos 30m/15m/5m/1m, motivo, tiempo de origen y confluencia.
- Estructura (rango/tendencia/microtendencia), último swing **confirmado**, ruptura y/o retesteo.
- Volumen absoluto y relativo (y definición del proveedor); noticias con fuente y momento.
- Precio propuesto, stop, take-profit, qty, coste, deslizamiento, riesgo monetario y R:R neto.
- Veredicto, motivo de descarte, revisión del riesgo diario y autorización.
- Resultados de simulación (si hubo): orden propuesta vs precio realmente simulado, MFE/MAE, PnL bruto y neto, cumplimiento de reglas, captura posterior.

## 8. Validación: no confundir buena presentación con buena estrategia

1. Backtest reproducible y **sin look-ahead** sobre al menos 60 sesiones históricas inicialmente; no ejecutar señales a precios que ya pasaron.
2. Separar el conjunto de diseño de las sesiones de evaluación (`in-sample`/`out-of-sample`).
3. Comparar variantes **ruptura** vs **ruptura + retesteo** y filtros de volumen; no optimizar todas las combinaciones hasta fabricar una curva perfecta.
4. Medir número de señales, aceptadas/descartadas, win rate, expectativa neta, profit factor, máximo drawdown, coste por trade, peor racha y cumplimiento del plan.
5. Repetir en **30 sesiones nuevas** de paper trading con parámetros congelados; ningún resultado pasado garantiza beneficio futuro.
6. Contrastar los resultados por contrato/instrumento y condiciones del mercado; jamás trasladar estadística de NQ a MES sin repetir las pruebas.

## 9. Preguntas abiertas (mantener hasta confirmación explícita)

1. ¿Las páginas de Efinancial Academy pertenecen al material utilizado por Trader Sociologist o son una fuente distinta?
2. Para Trader Sociologist, ¿el **1%** es límite diario o riesgo por operación? ¿Se calcula sobre saldo inicial, equity actual o saldo al inicio del día?
3. ¿La entrada es al **cierre** de una vela de 1 minuto, intravela, o tras retesteo?
4. ¿Cómo determina el **último retroceso**: mínimo del impulso, pivote, mecha, cuerpo o zona?
5. En la lección, ¿qué simboliza exactamente «2.500 transacciones/minuto»: NQ, índice Nasdaq-100, contratos negociados o número de trades de un proveedor específico?
6. ¿La hora «9:31» corresponde a `America/New_York`? ¿Cuál es el horario de cierre de operativa?
7. ¿Hay filtros concretos para días con noticias, apertura volátil o baja liquidez?
8. ¿Qué reglas distinguen de manera verificable **pullback agresivo** y **ruptura conservadora**?
9. ¿Cómo define la «confianza del movimiento» para escoger 1:1, 1:2 o 1:3 sin sesgo retrospectivo?
10. ¿Qué dataset, contrato, costes y sistema generaron las cifras de 2018 del material?
11. ¿Qué condiciones objetivas invalidan una zona rectángulo, antes y después del retesteo?
12. ¿Qué plataforma de paper trading será la primera cuando decidamos habilitar ejecución? (Sin conectar NinjaTrader por ahora.)

## 10. Registro de cambios

### v0.2 — 2026-11-20
- Se incorporan y etiquetan los conceptos **operativa vs estrategia** y los cuatro pilares del curso.
- Se registran los parámetros **1 minuto, velas+volumen, 9:31, R:R 1:1 a 1:3, stop variable, USD 10k/15k por contrato**.
- Se incluyen los criterios de **volumen, rebotes, intención, ruptura/retesteo, tendencia/microtendencia y estructura**.
- Se incorporan los dos tipos de entrada **pullback/retesteo agresivo** y **rompimiento conservador**, sin confundirlos con nuestras variantes cuantitativas.
- Se conservan controles propios de rectángulos, riesgo 0,25% por operación, límite diario 1%, espera si el stop es excesivo y análisis de decisiones.
- Se separan claramente cifras históricas citadas por el curso, recuerdos del usuario e hipótesis propias.

### v0.1 — 2026-11-20
- Primera hipótesis de ruptura y medición del último retroceso, con simulación de MES y sin conexión NinjaTrader–Codex.