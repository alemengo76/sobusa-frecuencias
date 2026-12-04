# 🚌 **DASHBOARD:** [https://sobusa-tablero-privado.onrender.com/operacion](https://sobusa-tablero-privado.onrender.com/operacion)

> **Abre el tablero operativo de SOBUSA** para ver la demanda prevista, las frecuencias recomendadas, las alertas y las explicaciones del modelo mientras lees el libro. Puede tardar unos segundos en cargar la primera vez.

---

# Libro del proyecto SOBUSA (Jupyter Book)

Analítica de datos para la planificación del servicio de transporte de SOBUSA: demanda, frecuencias y alertas.
Data Challenge 2026 · Extreme Technologies y Universidad del Norte.

- **Libro en línea:** se publica automáticamente con GitHub Pages (flujo `.github/workflows/libro.yml`).

## Contenido

| Parte | Páginas |
|---|---|
| Presentación | `inicio.md` |
| I. Problema y datos | Capítulos 1 a 5 y los EDA por ruta `eda_rutas/3A_eda_ruta2.ipynb`, `3B_eda_ruta16.ipynb`, `3C_eda_ruta21.ipynb` |
| II. Modelos y evaluación | Capítulos 6 a 10 y el notebook oficial del modelo original `modelo_original/9A_notebook_sobusa_v1.ipynb` |
| III. Prototipo operativo | Capítulos 11 a 16 |
| IV. Cierre | Capítulos 17 y 18, referencias y anexos |

Los notebooks se guardan **ya ejecutados**: GitHub los muestra directamente y el libro se compila sin volver a ejecutarlos.

## Compilar en local

```bash
pip install "jupyter-book==1.0.4.post1"
jupyter-book build libro
# abrir libro/_build/html/index.html
```

Las herramientas y los datos agregados que regeneran los capítulos se conservan fuera de este repositorio (ver capítulo 18).
