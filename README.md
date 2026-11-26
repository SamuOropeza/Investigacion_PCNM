# Portafolio Cuantitativo Neutral al Mercado

### Pairs Trading en Forex: construcción, auditoría y contraste de una estrategia de arbitraje estadístico

**Autor:** Edgar Samuel Oropeza García
**Institución:** Tecnológico de Monterrey
**Área:** Finanzas Cuantitativas, Economía Estadística y Machine Learning

---

## Resumen

Este proyecto investiga si es posible construir un portafolio cuantitativo neutral al mercado mediante *pairs trading* en el mercado de divisas, usando cointegración, selección de canastas, procesos de Ornstein-Uhlenbeck y filtros de Kalman, con datos públicos de frecuencia horaria y diaria.

El trabajo siguió tres etapas. Primero se construyó un pipeline completo que parecía producir ganancias consistentes. Después se **auditó el motor de simulación**, lo que reveló que esas ganancias provenían en su mayor parte de errores de contabilidad. Finalmente se evaluó, con la misma disciplina, si existía una ganancia genuina que ampliar el universo, filtrar operaciones, cambiar de frecuencia o cambiar de estrategia pudiera rescatar.

**Conclusión principal.** Con datos públicos y los métodos aquí evaluados no se encontró una ganancia neta operable. Los resultados aparentemente positivos se explican por artefactos identificados (ganancia fantasma por recalibración de pesos y desfase en la sincronización de cotizaciones), y los resultados restantes son compatibles con cero. El proyecto también cuantifica cuánta historia haría falta para detectar una ganancia modesta, de modo que los resultados negativos se interpreten con su alcance real.

---

## Pregunta de investigación

¿Puede un portafolio de *pairs trading* en divisas, construido con datos públicos, generar un rendimiento neto de costos distinguible del azar, y bajo qué condiciones de ejecución sobrevive ese rendimiento?

---

## Principales hallazgos

1. **Pipeline inicial.** El esquema original (cointegración, Kalman, HMM) dio pérdidas fuera de muestra (Sharpe −2.10, CAGR −24.6%). Una canasta seleccionada con RMT + TDA (USDCAD, USDNOK, USDSEK, USDSGD, tras corregir las etiquetas) mostró después resultados positivos con un Kalman dinámico y validación *walk-forward*.
2. **Auditoría del backtest.** Se encontraron seis errores de implementación. El más relevante: ≈ 83% del P&L bruto era **ganancia fantasma** generada por recalibrar β en cada paso, y los costos omitían la pata dependiente (subestimados ≈ 1.9×). Una prueba placebo sobre caminatas aleatorias lo confirmó: el motor original «encontraba» ganancias en ruido puro (+0.2096, *t* = 51.65) y el corregido no (−0.0048, *p* = 0.13).
3. **Backtest corregido.** Con pesos congelados y costos completos queda un borde bruto pequeño (~2% anual sobre exposición bruta en la canasta única). El Kalman dinámico opera ~3 veces más y los costos lo vuelven negativo (20 de 20 ventanas); el β estático queda en ≈ 0. Anclar β, usar umbrales OU con costo y remuestrear a 4h u 8h no cambian la conclusión, y la mejor de 12 configuraciones es lo que el azar produce.
4. **Amplitud.** Al ampliar el universo a 18 divisas y seleccionar canastas dentro de cada ventana, la persistencia de la cointegración es real (validada con placebo). Sin embargo, el neto positivo aparente (*p* ≈ 0.006) solo existe ejecutando en la misma barra que genera la señal: con una barra de retraso el bruto cae 35–42% y el neto deja de distinguirse de cero.
5. **Eventos.** Las pérdidas se concentran en operaciones cuyo spread no revierte (los stops, 25% de las operaciones, restan lo que ganan las demás). Ni el puntaje de selección, ni un filtro por ancho del spread, ni un detector de rupturas CUSUM (que se activa en 88% de las canastas) mejoran el neto de forma estable.
6. **Datos diarios (2010–2026).** Con un bloque de diseño (2010–2019) y uno de prueba (2020 en adelante) que nunca se utilizó, la ganancia con ejecución en la misma barra es muy alta (hasta 15× el costo) pero desaparece con un día de retraso. El efecto crece con el número de monedas emergentes en la canasta y es nulo en el G10: es un **artefacto de cierres desfasados**, no una reversión económica.
7. **Cambio de estrategia.** El momentum transversal en divisas (12-1, 3 largos y 3 cortos, mensual) no muestra señal (Sharpe bruto −0.03, *t* = −0.08).
8. **Contraste.** El poder estadístico depende de los años de historia: con 1.9 años solo se detectan Sharpe ≥ 2.0; con 8.9 años, ≥ 0.94; con 26.8 años, ≥ 0.54. Un control con prima documentada (momentum de sectores en ETFs, 2000–2026) tampoco se distingue del azar (Sharpe 0.115, *p* = 0.283). Los negativos del proyecto descartan ganancias grandes y artefactos, pero no pueden descartar ganancias pequeñas.

---

## Estructura del repositorio

Cada notebook se ejecuta de forma independiente. Se listan en orden cronológico, con su estado actual (los notebooks históricos y superados conservan un aviso al inicio y se mantienen como registro del proceso).

| Notebook | Propósito | Estado |
|---|---|---|
| `main.ipynb` | Pipeline base: cointegración, Kalman, HMM y backtest | Histórico |
| `RMT+TDA.ipynb` | Selección de canasta con teoría de matrices aleatorias y análisis topológico | Histórico; la canasta sigue vigente |
| `K-D.ipynb` | Kalman dinámico sobre el vector de cointegración | Superado cuantitativamente |
| `Walk-Forward.ipynb` | Validación en múltiples ventanas | Superado cuantitativamente; vigente en lo metodológico |
| `Perfiles_Riesgo.ipynb` | Perfiles de riesgo y auditoría del motor | Superado cuantitativamente |
| `Backtest-Corregido.ipynb` | Contabilidad con pesos congelados y costos completos | Vigente |
| `Beta-Anclado-OU.ipynb` | β anclado y umbrales OU con costo | Vigente |
| `Remuestreo-Costos.ipynb` | Remuestreo a 4h/8h, sensibilidad a costos y placebo de la mejor configuración | Vigente |
| `Amplitud.ipynb` | Ampliación a 18 divisas y selección de canastas por ventana | Parcialmente superado |
| `Eventos.ipynb` | Descomposición de pérdidas, filtros y detector de rupturas | Vigente |
| `Datos-Diarios.ipynb` | Validación con bloques de diseño y de prueba sobre datos diarios 2010–2026 | Vigente |
| `Momentum-FX.ipynb` | Momentum transversal en divisas | Vigente |
| `Contraste.ipynb` | Poder estadístico, control positivo con ETFs y comparación entre estrategias | Vigente |
| `Seccion_Auditoria.pdf` | Sección de reporte con la auditoría y los resultados corregidos | Vigente |
| `data_diaria.pkl` | Precios diarios de 18 divisas, 2010 a noviembre de 2026 (generado en `Datos-Diarios.ipynb`) | Dato |

**Nota de nomenclatura.** En los notebooks más antiguos, la etiqueta «USDJPY» de la canasta corresponde en realidad a USDCAD (error de etiquetas documentado en la auditoría), y `02_rmt_tda.ipynb` es el nombre original de `RMT+TDA.ipynb`.

---

## Metodología y criterios de rigor

- **Pesos congelados.** La posición abierta en *t* se mantiene con los pesos de ese instante; actualizar la estimación de β no genera ganancia.
- **Costos completos.** Se cobra cada pata, al abrir y al cerrar, más el rebalanceo; el valor de referencia es 1 pb por pata y por lado, con sensibilidad a costos mayores.
- **Selección sin información futura.** Las canastas se eligen dentro de cada ventana de entrenamiento con datos de esa ventana; los modelos auxiliares (HMM) se entrenan solo con entrenamiento.
- **Validación *walk-forward*.** Ventanas de 120 días de entrenamiento y 30 de prueba.
- **Prueba de retraso de ejecución.** Los resultados se reportan con ejecución en la misma barra (cota superior) y con una barra de retraso (cota inferior). Solo se concluye si el resultado sobrevive a la segunda.
- **Placebo del proceso completo.** Cada procedimiento se repite sobre caminatas aleatorias con la misma covarianza que los datos reales, para medir cuánto produce la selección por sí sola.
- **Bloque de prueba reservado.** En el análisis diario, las decisiones de diseño se tomaron solo con 2010–2019. El bloque 2020 en adelante no se evaluó porque ninguna configuración superó la regla de diseño; queda disponible para futuras propuestas.
- **Poder estadístico.** Cada resultado se acompaña del Sharpe mínimo detectable con su muestra, para distinguir «no hay ganancia» de «la muestra no alcanza para verla».

---

## Datos

- **Fuente:** Yahoo Finance, mediante `yfinance`.
- **Frecuencia horaria:** ~729 días (el máximo que ofrece la fuente); 12 divisas en los primeros notebooks y 18 a partir de `Amplitud.ipynb`.
- **Frecuencia diaria:** desde 2010, 18 divisas frente al dólar estadounidense (Baht, Euro, Shekel, Won, dólares neozelandés, australiano, singapurense y canadiense, Corona checa, sueca y noruega, Franco suizo, Forinto, Yen, Libra, Peso mexicano, Zloty y Rand).
- **Control con ETFs:** los nueve ETFs de sectores de EE. UU. de SPDR (XLB, XLE, XLF, XLI, XLK, XLP, XLU, XLV, XLY), desde diciembre de 1998.

---

## Reproducibilidad

- **Librerías principales:** `numpy`, `pandas`, `scipy`, `matplotlib`, `statsmodels`, `yfinance`; `numba` (opcional, acelera las simulaciones); y, para los primeros notebooks, `pykalman`, `hmmlearn`, `quantstats`, `gudhi`, `ripser` y `kmapper`. Los notebooks que requieren paquetes no estándar incluyen su celda de instalación; el resto usa únicamente las dependencias listadas en la sección Reproducibilidad.
- **Datos horarios.** Yahoo Finance solo ofrece los últimos ~729 días, por lo que la ventana de datos se desplaza con la fecha de descarga: **los resultados horarios no son exactamente reproducibles** en una fecha posterior (al refrescar los datos, el bruto de una configuración cambió ~40%). Los resultados diarios usan el archivo `data_diaria.pkl` del repositorio.
- **Orden de lectura sugerido:** `Backtest-Corregido` → `Amplitud` → `Datos-Diarios` → `Contraste`, con `Seccion_Auditoria.pdf` como referencia del punto de inflexión del proyecto.

---

## Limitaciones

- Costo uniforme de 1 pb por pata en pairs trading; en monedas emergentes el costo real probablemente es mayor.
- Los datos diarios de cierre no están sincronizados entre monedas, lo que genera el artefacto descrito.
- Los p-valores de pairs trading usan ventanas de entrenamiento traslapadas (optimistas) y no se corrigieron por todas las configuraciones exploradas.
- Se probó una sola regla por familia de estrategias; no se evaluó *carry* (requiere tasas de interés, no disponibles en la fuente).
- Muestras cortas para ganancias modestas: ni siquiera el control con prima documentada se distingue del azar con 27 años.
- Los datos horarios (yfinance, ventana móvil de ~2 años) no se incluyen en el repositorio; los resultados que dependen de ellos (Walk-Forward, Remuestreo-Costos, Amplitud, Eventos) no son exactamente reproducibles, porque cambian al refrescar la descarga. Las conclusiones principales se verificaron además con datos diarios (data_diaria.pkl), que sí están incluidos.

---

## Trabajo futuro

- Datos de mayor calidad (cotizaciones sincronizadas, preferentemente con spreads reales por moneda).
- *Carry* con tasas de interés como segundo control positivo.
- Momentum de industrias con un universo más amplio.
- Evaluación del bloque de prueba (2020 en adelante) de cualquier regla nueva, fijada de antemano.