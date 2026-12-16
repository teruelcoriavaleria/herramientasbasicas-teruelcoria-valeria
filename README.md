# Herramientas básicas para el Análisis de Datos — UTN.BA Centro de e-Learning

## Análisis de Acciones del S&P 500 (2014–2017)

Trabajo Práctico Final — **Teruel Coria Valeria**  
Análisis de datos en **Python (Google Colab)** y visualización en **Power BI**.

## Objetivo

Analizar la evolución de los precios de cierre y el volumen de operaciones de las acciones del S&P 500 entre **2014 y 2017** para detectar tendencias, KPIs y comportamientos destacados.

## Archivos del repositorio

* [PreciosAccionesS&P500.csv](PreciosAccionesS&P500.csv): dataset original con el historial de precios y volumen del S&P 500 (2014–2017).

* [TRABAJO_PRACTICO_FINAL_TERUEL_CORIA_VALERIA.ipynb](TRABAJO%20PR%C3%81CTICO%20FINAL%20TERUEL%20CORIA%20VALERIA.ipynb): cuaderno de Colab con definición de KPIs, auditoría y limpieza de datos, visualizaciones y conclusiones.

## Hallazgos principales

* **Evolución del precio de cierre (2014–2017):** El promedio diario del precio de cierre del conjunto analizado registró una variación acumulada de **+49,27%** entre el inicio y el cierre del período (**2014-01-02** a **2017-12-29**), con un precio de cierre promedio general de **86,3695 USD**.
* **Volumen total y concentración de liquidez:** Se operaron **2.116.015.397.105** acciones en todo el período, con fuerte concentración en el Top 10 por volumen promedio diario, encabezado por **BAC** (**89,36M**), **AAPL** (**45,17M**) y **GE** (**41,44M**).
* **Relación entre nivel de precio y volumen diario:** Un mayor precio promedio no implica mayor volumen negociado; conviven acciones de alto precio y alta liquidez (como **AAPL** con **116,84 USD** y **FB** con **107,74 USD**) con símbolos de menor precio unitario y alto volumen (como **AMD** con **5,91 USD** y **CHK** con **11,74 USD**).
* **Calidad, depuración y trazabilidad del dataset:** A partir de **497.472** filas y **505** símbolos iniciales, se eliminaron **11** registros con valores nulos y **12** con inconsistencias de rango/signo, conservando **497.449** filas válidas; en el Top 10, **CHK** presenta **1.006** registros frente a los **1.007** del resto de las acciones.
