# Proyecto de Inteligencia de Negocios: Análisis de la Exposición a Contaminantes Atmosféricos y Morbilidad Respiratoria Infantil en Bogotá (2022–2024)

---

## DOCUMENTO FINAL
- **[Proyecto 2 Documento final.docx](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Proyecto%202%20Documento%20final.docx)**  
  Informe técnico completo del proyecto que presenta el contexto, la pregunta de investigación, la metodología, los resultados analíticos y las conclusiones generales.

---

## ARQUITECTURA DE SOLUCIÓN
- **[Propuesta de Arquitectura de solución.pdf](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Arquitectura%20de%20Solucio%CC%81n/Propuesta%20de%20Arquitectura%20de%20soluci%C3%B3n.pdf)**  
  Documento que describe la arquitectura de inteligencia de negocios implementada, incluyendo las fuentes de datos, el proceso ETL, el almacenamiento en la nube (GCP) y la visualización mediante Power BI.

---

## PERFILAMIENTO DE DATOS
- **[PerfilamientoDatos.ipynb](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/PerfilamientoDatos.ipynb)**  
  Notebook con el análisis exploratorio y evaluación de la calidad de los datos provenientes de las fuentes SISAIRE, RIPS y DANE, identificando valores atípicos, nulos y consistencia temporal.

---

## MODELO MULTIDIMENSIONAL
- **[Modelo.png](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Modelo%20multidimensional/Modelo.png)**  
  Diagrama del modelo multidimensional propuesto, que muestra las tablas de hechos y dimensiones utilizadas para el análisis.  
- **[Justificacion.pdf](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Modelo%20multidimensional/Justificacion.pdf)**  
  Documento que explica la granularidad del modelo, las medidas incluidas, su tipo (aditivas, semi-aditivas, no aditivas) y el manejo de historia en las dimensiones de cambio lento (SCD).

---

## PROCESO ETL
- **[Diseño ETL.xlsx](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Proceso%20ETL/Disen%CC%83o%20ETL.xlsx)**  
  Esquema detallado del diseño del proceso ETL, con la trazabilidad de las variables entre fuentes y destino.  
- **[ETLintermedio.ipynb](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Proceso%20ETL/ETLintermedio.ipynb)**  
  Implementación en Python (Pandas) del proceso ETL intermedio para limpieza, normalización y unificación de datos antes de la carga en la nube.  
- **[Transformaciones.ipynb](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Proceso%20ETL/Transformaciones.ipynb)**  
  Notebook explicando las transformaciones que se van a aplicar a las bases de datos de morbilidad, población y contaminación en el Data Fusion.
- **[ETL_SaludAmbiental-cdap-data-pipeline.json](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/Proceso%20ETL/ETL_SaludAmbiental-cdap-data-pipeline.json)**  
  Archivo JSON de configuración del pipeline en Cloud Data Fusion, utilizado para integrar automáticamente los datos en BigQuery dentro de la arquitectura GCP.

---

## TABLEROS DE CONTROL
- **[ProyectoBI.pbix](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/ProyectoBI.pbix)**  
  Archivo de Power BI con los tableros descriptivo, inferencial y clínico.  
  Cada tablero presenta visualizaciones que permiten identificar patrones de exposición, incidencia de enfermedades respiratorias y asociaciones inferenciales entre contaminación y morbilidad infantil.

---

## VIDEO DE PRESENTACIÓN
- **[VideoProyecto2Grupo39.mp4](https://github.com/aneira3/ProyectoSaludAmbiental39/blob/main/VideoProyecto2Grupo39.mp4)**  
  Presentación audiovisual del proyecto que resume la pregunta de investigación, los métodos de análisis, los tableros de control desarrollados y las principales conclusiones obtenidas.

---
