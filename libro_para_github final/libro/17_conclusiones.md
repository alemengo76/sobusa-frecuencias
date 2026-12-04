# **17. Conclusiones y plan de evolución**

## **17.1 Respuesta a la pregunta del reto**

**¿Cada cuánto despachar?** El prototipo responde cada día, para el día siguiente, por ruta y franja de 15 minutos: buses por hora, *headway* y vehículos necesarios, comparados con lo que hoy se despacha (capítulo 12). La corrección por factor de carga medido con sensores es lo que convierte la fórmula de la especificación en cifras razonables: sin ella, la ruta 16 pediría más del doble de vehículos (243 frente a 112 en el ejemplo de las 6:00 del capítulo 12).

**¿Cuántos pasajeros y vehículos se esperan?** El GBM sobre FE 3.1 pronostica la demanda de las ventanas de 30, 60 y 120 minutos con un WAPE de 0,139 en abril a junio de 2025, un 28 % menos que el método actual de Extreme (perfil por tipo de día), y un intervalo del 80 % cuya cobertura queda cerca de lo nominal tanto en ese trimestre como en el monitoreo de julio a septiembre (0,789, IC95 % [0,766; 0,808]). Ambas cifras son antecedente y monitoreo retrospectivo, no prueba independiente (capítulos 8 y 13).

**¿Qué requiere atención inmediata?** Diez reglas de alerta explicables (ALT-001 a ALT-010) con umbrales versionados, gestión de estados, deduplicación y notificación (capítulo 13). En el día de demostración, las de mayor severidad fueron la sobreocupación prevista en franjas con pocas salidas y, en la ruta 16, las franjas en que la flota no alcanza: el motor las marca como **no viables** con su motivo en lugar de forzar una cifra.

## **17.2 Lo que dice la evidencia, con su etiqueta**

| Hallazgo | Etiqueta | Capítulo |
|---|---|---|
| Los datos tienen 89,6 % de viajes utilizables tras las reglas comun-1.5; la cuarentena no imputa | Verificado con datos < 2025-04-01 | 2 |
| La demanda tiene estacionalidad semanal fuerte, sobredispersión y una tendencia descendente | Verificado con datos < 2025-04-01 | 3 |
| FE 3.1 cumple el contrato D+1: perturbar el día D no cambia ninguna variable | Verificado con datos reales | 4, 5 |
| El perfil por tipo de día es la mejor línea base, pero con sesgo de +12 % | Demostración con datos de validación | 6 |
| En el benchmark v2.1, N-HiTS tiene el menor MASE; el MCS no permite descartar a N-BEATS ni a TCN (no implica que rindan igual) | Validación, provisional por F2 de PC3 | 7 |
| En validación, RRAP v2 no supera al catálogo (H1 y H2 no se sostienen); en las ablaciones, los rezagos son su componente clave | Validación, provisional por F2 de PC3 | 7 |
| RRAP v4 c1 sube al segundo puesto; su diferencia con N-HiTS no es significativa, lo que no demuestra que rindan igual | Exploratorio | 7 |
| En abril a junio de 2025 (periodo ya consultado), el ensamble SOBUSA v1.0 tuvo un MASE 2,3 % menor que LightGBM L3; la significancia depende del supuesto de dependencia y no es confirmatoria | Retrospectivo | 9 |
| En tres series externas, N-HiTS, líder interno, queda con MASE mayor que 1 en Citi Bike y UCI; TCN y RRAP v2 tienen los mejores rangos medios (1,75 y 2,75), con poca potencia para separar modelos | Validación externa | 10 |
| El GBM operativo gana a todas las líneas base en las nueve combinaciones de ruta y horizonte | Antecedente | 8 |
| TreeSHAP del prototipo coincide con el valor de Shapley exacto (diferencia < 10⁻¹⁶) | Demostración | 14 |
| La API implementa los 10 endpoints mínimos; SonarQube sin vulnerabilidades (análisis preliminar) | Verificado en el código y evidencia registrada | 15 |

## **17.3 Decisiones y por qué**

1. **El modelo operativo es un GBM, no una red.** Usa más información (calendario, oferta), es barato, exactamente explicable y reproducible. Ninguna red del benchmark tiene una ventaja confirmada en un periodo independiente que justifique su costo operativo; eso no demuestra que no la tengan, solo que la evidencia disponible no la acredita.
2. **FE 3.1 es la versión oficial; FE 3.2 es experimental.** Solo el factor de carga del sensor (sensor-1.1) pasó a producción.
3. **Las frecuencias se evalúan a 60 minutos.** Equilibra anticipación y error, y evita triplicar alertas.
4. **Nada se imputa.** Un dato faltante va a cuarentena con su causa; una ventana sin medición queda fuera de las métricas.
5. **Ningún modelo se activa sin una comparación aprobada.** El candidato reproducible existe, pero los umbrales de RF-019 y el periodo de comparación están pendientes de aprobación.

## **17.4 Limitaciones principales**

- **No hay prueba confirmatoria.** Abril a junio de 2025, la prueba sellada del benchmark, ya se consultó en el desarrollo de RRAP v4 (D-prueba-vista). Para confirmar cualquier ranking hace falta un periodo nuevo, aprobado antes de mirarlo, y registros de a qué hora llegan los datos.
- **Sin sentido ni segmento.** Los viajes son circuitos completos; el prototipo usa sentido «CICLO» y segmento «TOTAL». No se identifica el tramo de máxima carga.
- **Parámetros provisionales.** El ciclo de las rutas 2 y 21 se copió de la ruta 16, el factor de carga es por tipo de día (no por hora) y la capacidad es una mediana de una flota bimodal. Las salidas observadas en la madrugada de la ruta 16 implican más vehículos que el tope medido (capítulo 12): el ciclo por franja es el dato que más cambia la viabilidad.
- **Pruebas no funcionales incompletas.** Falta evidencia del p95 < 2 s con `EXPLAIN`, del contrato OpenAPI automatizado y de la carga (capítulo 15).
- **SonarQube preliminar.** El análisis es del commit `b207557` y debe repetirse sobre el `main` final.

## **17.5 Plan de evolución (E12)**

| Horizonte | Acción | Qué la desbloquea |
|---|---|---|
| Inmediato | Aprobar el periodo de comparación (julio a septiembre de 2025 propuesto) y los umbrales de RF-019; correr el ciclo candidato → comparación → decisión | Decisión del equipo y de Extreme |
| Inmediato | Repetir SonarQube, la regresión completa y medir p95 con `EXPLAIN` sobre el `main` final; índice `(model_id, franja_inicio)` si hace falta (migración 0009) | Aprobación de la migración |
| Corto plazo | Medir el ciclo por ruta y franja; usar el factor de carga por hora; capacidad ponderada por viajes del segundo semestre de 2025 | Consultas sobre `progvehiculos` y sensores |
| Corto plazo | Unir franjas consecutivas en episodios de alerta; implementar la causa «información retrasada» de ALT-009 con un registro de ejecuciones | Registro confiable en `execution_log` |
| Mediano plazo | Segmentar por las bases de control y ubicar cada evento de torniquete sobre la ruta (`ST_LineLocatePoint`) para tener sentido y tramo | Datos de eventos con orden temporal |
| Mediano plazo | Evaluar RRAP v4 c1 y N-HiTS contra el GBM en el periodo aprobado; considerar un ensamble si su ventaja retrospectiva se confirma en ese periodo | Periodo independiente y presupuesto de GPU |
| Mediano plazo | Pedir a Extreme una columna de modificación en `progvehiculos` para detectar correcciones tardías más allá de 3 días | Cambio en la fuente |

La lista completa de dudas abiertas, con su efecto sobre las conclusiones, está en el anexo de dudas.
