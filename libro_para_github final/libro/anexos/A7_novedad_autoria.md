# **Novedad y procedencia de RRAP v4 c1 · búsqueda del 26 de noviembre de 2026**

**Requisito.** La guía del profesor, §§5.1, 5.2 y 13, pide al menos tres bases, cinco cadenas en español e inglés, fechas, matriz de trabajos cercanos, rastreo retrospectivo y prospectivo, revisión de código y repetir la búsqueda antes de entregar. Este anexo registra la primera búsqueda formal reproducible. `insumos/rrap/LITERATURA_V4.md` sirvió para elegir mecanismos y trabajos semilla.

## **Método y bitácora**

Se consultaron registros de **arXiv, OpenReview e IEEE Xplore**, mediante búsquedas web restringidas al dominio de cada base. Las pantallas de búsqueda nativas de las tres bases y el endpoint OpenAlex no pudieron recuperarse desde la herramienta de consulta. Por ello los conteos son de resultados devueltos y revisados en la consulta web, **sin estimar el universo indexado por cada base**. Los nombres genéricos de algunos PDF en la bitácora son las etiquetas que devolvió el buscador y los URL permiten auditarlos. `busquedas_novedad.csv` registra fecha, índice, cadena literal, rango y URL. Son resultados por consulta antes de deduplicar y no deben sumarse como artículos únicos.

| Base | Cadena registrada en el CSV | Resultados recuperados |
|---|---|---:|
| arXiv | exponential smoothing · dilated recurrent · seasonal anchor | 7 |
| arXiv | N-HiTS · multiscale · hierarchical interpolation | 6 |
| OpenReview | N-BEATS · residual forecast | 6 |
| OpenReview | TimeMixer · multiscale forecasting · N-HiTS | 4 |
| IEEE Xplore | bus passenger flow · multi-period · pronóstico demanda autobús | 15 |
| IEEE Xplore | bus station · hourly seq2seq · demanda pasajeros | 15 |
| OpenReview | temporal hierarchical forecasting · coherent neural models | 3 |
| arXiv | temporal hierarchical forecasting · aggregation · passenger prediction · transporte | 1 |
| IEEE Xplore | passenger flow · temporal reconciliation · aggregation · transporte público | 0 recuperados |
| arXiv | learned seasonal reference · residual multiscale · perfil histórico | 2 |
| OpenReview | masked historical anchor · multiscale · pasajeros | 17 |
| IEEE Xplore | gated seasonal historical profiles · máscara perfil histórico | 17 |
| IEEE Xplore | coherent multi horizon aggregation · demanda pasajeros | 14 |
| arXiv | urban transit ridership · temporal convolution · pronóstico pasajeros | 5 |

Cribado por título y resumen disponible. Se retuvieron trabajos que coinciden con la tarea de conteos de pasajeros o cubren al menos un mecanismo central: referencia estacional, corrección multiescala o agregación temporal. Se excluyeron duplicados, resultados sobre hora de llegada o duración sin pronóstico de demanda y textos que solo citan el nombre de un método sin evidencia del mecanismo. De cada artículo retenido se cotejaron la fuente primaria, el resumen y, cuando estuvo disponible, la formulación o el repositorio. Se incluyeron trabajos procedentes del rastreo aunque no aparecieran en el recorte de la consulta. MPFormer fue incluido por cercanía de tarea; su DOI y su resumen son accesibles, por lo que la comparación se limita a lo que allí se describe.

## **Matriz de trabajos afines**

| Fuente | Tarea y datos | Mecanismo afín | Diferencia específica |
|---|---|---|---|
| [Smyl, ES-RNN, 2020](https://www.sciencedirect.com/science/article/pii/S0169207019301153) | M4, pronóstico de series de distintas frecuencias | Suavizado exponencial y LSTM dentro de un modelo híbrido | RRAP combina fuentes discretas con máscaras por franja. Usa un decodificador convolucional y una pérdida sobre sumas operativas. |
| [Smyl, Dudek y Pełka, ES-dRNN](https://arxiv.org/abs/2112.02663) | Corto plazo de carga eléctrica de 35 países europeos | Referencia estacional estimada por ES, recurrente dilatada, pronósticos puntuales e intervalos | RRAP construye un perfil por franja, mezcla con un rezago elegible y corrige la curva con convoluciones e interpolación. |
| [Oreshkin et al., N-BEATS, ICLR 2020](https://openreview.net/forum?id=r1ecqn4YwB) | M3, M4 y TOURISM, series univariantes | Expansiones de bases y conexiones residuales de `backcast` y `forecast` | c1 no usa los refinamientos residuales opcionales ni construye bases MLP de pronóstico. Su fase residual es multiplicativa sobre el ancla. |
| [Challu et al., N-HiTS, AAAI 2023](https://arxiv.org/abs/2201.12886) | Pronóstico de largo horizonte en bancos temporales multivariados, con tráfico y energía | Muestreo a múltiples tasas, interpolación jerárquica, bloques MLP de `backcast`/`forecast` | RRAP aplica dilataciones sobre la curva latente diaria a pronosticar y agrega dos ramas, luego multiplica por un ancla de conteos enmascarada. |
| [Wang et al., TimeMixer, ICLR 2024](https://openreview.net/pdf/0b58c032dfedc0fb38afcc36295bec251de05ab4.pdf) | Benchmarks de pronóstico corto y largo con datos de tráfico, clima y energía | Mezcla MLP de tendencias y estacionalidades entre resoluciones, combinación de predictores | RRAP no mezcla descomposiciones aprendidas en ambas direcciones. Ajusta una única curva positiva multiplicativa y la agrega por construcción. |
| [Athanasopoulos et al., 2017](https://www.sciencedirect.com/science/article/pii/S0377221717301911) | Series de varias frecuencias y decisiones a varios niveles | Agregación temporal sin solape y reconciliación de pronósticos | RRAP agrega ventanas intradía que pueden solaparse entre orígenes, sin pronosticar cada nivel por separado. La coherencia bottom-up es un antecedente, no una prioridad de RRAP. |
| [Zhou et al., GMP-AR, AAAI 2024](https://ojs.aaai.org/index.php/AAAI/article/download/28795/29523) | Pronóstico en jerarquías temporales, incluida aplicación de pagos de Alipay | Mensajes entre granularidades y reconciliación adaptativa, contrasta con agregación desde la escala fina | RRAP impone que todas las ventanas de demanda sumen la misma curva, sin una etapa adaptativa de reconciliación. |
| [Zhang et al., Transportation 2024](https://link.springer.com/article/10.1007/s11116-023-10385-1) | Flujo horario de líneas de autobús en Guangzhou | Comparación de nueve arquitecturas de red, incluidas recurrentes y CNN | Contexto directamente afín de autobuses. No se identificó en la descripción una compuerta de perfil y rezago enmascarada con pérdida Poisson sobre ventanas intradía anidadas y contrato D−3. |
| [MPFormer, IEEE TITS 2026](https://ieeexplore.ieee.org/abstract/document/11640894) | Pasajeros por parada en conjuntos de autobuses | Redes de rutas y distancias entre paradas, agrupación heterogénea de periodicidad y Transformer espaciotemporal | Trata múltiples periodicidades para un objetivo afín. Su resumen describe mecanismos espaciales y Transformer; no acredita la firma conjunta de RRAP. |
| [Talusan et al., 2022](https://arxiv.org/abs/2210.04989) | Pronóstico para viajes y paradas, APC de Nashville 2020–2022 | XGBoost por viaje y LSTM por parada con fuentes de tránsito, tráfico, clima y calendario | Precedente directo del pronóstico para el día siguiente. El mecanismo y la estructura de salida y agregación son distintos. |

## **Rastreo de citas y código**

- **ES-RNN:** se contrastó su antecedente de suavizado estacional con el contexto y las referencias del artículo M4. Hacia delante se siguieron el informe primario de [M4](https://doi.org/10.1016/j.ijforecast.2019.04.014), que documenta la contribución, y la familia [ES-dRNN con atención dinámica](https://www.sciencedirect.com/science/article/pii/S0893608023006408). La combinación histórica–neuronal antecede a RRAP.
- **N-HiTS:** se revisó la conexión hacia atrás con [N-BEATS](https://openreview.net/forum?id=r1ecqn4YwB) desde la descripción del apilamiento residual. Hacia delante se contrastó con el tratamiento multiescala de [TimeMixer](https://arxiv.org/abs/2405.14616), localizado mediante búsqueda dirigida. La interpolación multiescala antecede a RRAP.
- **Jerarquías temporales:** se revisó el antecedente de reconciliación agrupada de Hyndman et al. referenciado en el artículo de Athanasopoulos, y se siguió hacia delante [Temporal hierarchies with autocorrelation for load forecasting](https://www.sciencedirect.com/science/article/pii/S037722171930640X), que cita explícitamente Athanasopoulos et al. (2017), y GMP-AR para reconciliación end-to-end. La agregación coherente tiene antecedentes explícitos.
- **Repositorios:** se revisaron los documentos y arquitectura declarada en [cchallu/n-hits](https://github.com/cchallu/n-hits), [ServiceNow/N-BEATS](https://github.com/ServiceNow/N-BEATS), [Nixtla/neuralforecast](https://github.com/nixtla/neuralforecast) y [Nixtla/hierarchicalforecast](https://github.com/nixtla/hierarchicalforecast). El alcance es inspección de repositorios y documentación de métodos próximos, sin ejecutar código de terceros ni asegurar un barrido exhaustivo.
- **Prioridad cognoscible.** El ancla multiplicativa y los correctores estacionales tienen antecedentes. En las fuentes retenidas se identificaron compuertas o atención, mecanismos multiescala y coherencia, por separado o en otras tareas. La revisión no prueba ausencia mundial del mecanismo ni permite trasladar los resultados de otros dominios.

## **Afirmación defendible para el informe**

> Según las fuentes revisadas el 26 de noviembre de 2026, no identificamos un trabajo que documente para la demanda de pasajeros por salida programada de autobús la misma combinación de compuerta por franja sobre perfil y rezagos enmascarados, corrección log-multiplicativa multiescala, y entrenamiento de una curva de 15 minutos con objetivos de conteo Poisson para ventanas coherentes de 30, 60 y 120 minutos bajo un retardo D−3. La aportación de SOBUSA se formula como esa integración verificable y su aplicación, sin reivindicar la primera ancla estacional, la interpolación multiescala ni la coherencia bottom-up.

## **Autoría acreditable**

La cabecera de `insumos/rrap/src/rrap_v4.py` declara partir de RRAP v3 (huella abreviada `17d498fc`). La copia congelada de v4 tiene huella `993d49ab…`, registrada en `cierre_v1/sobusa-v1.0-p25-d3-r01/manifiesto.json`. El ZIP recibido de Claude aporta código y registros, con los antecedentes en `LITERATURA_V4.md`. La intervención D−3 y la congelación p25 se pueden atribuir al trabajo del proyecto documentado en preflight y cierre. La guía operativa del equipo identifica a Alejandra como responsable de la decisión de elegibilidad y de la fase PC1. Estos documentos no acreditan autoría personal línea por línea del núcleo original. Esta sesión usó asistencia de Codex en búsquedas, transcripción, implementación de adaptadores y pruebas y diagnóstico reproducible. Antes de presentar la declaración definitiva, confirmar contribuciones personales y uso histórico de IA con el equipo. No se declara atendido R3 ni se sustituye la actualización de búsqueda requerida antes de entregar.

