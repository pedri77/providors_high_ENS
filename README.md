
# Matriz MSSP — Colab

Este README acompaña al cuaderno `Matriz_MSSP_Colab.ipynb`:

- Monta Drive, crea la carpeta de salida y genera `Matriz_RFP_MSSP.xlsx`.
- Opcionalmente carga un CSV (`puntuaciones.csv`) para rellenar las puntuaciones.
- Incluye validación 0–5 y fórmula LET para la puntuación ponderada.

## Pasos rápidos

1. Sube el `.ipynb` a tu Drive y ábrelo con **Google Colab**.
2. Ejecuta las celdas en orden.
3. Ajusta **OUTPUT_DIR**, **OUTPUT_FILENAME**, **PROVEEDORES** y `CSV_PUNTUACIONES_PATH`.
4. (Opcional) Genera la plantilla CSV con la celda *Plantilla CSV* y rellénala.
5. Vuelve a ejecutar la celda *Crear Excel*.

## Estructura CSV esperada

Columnas mínimas: `Proveedor,ID Criterio,Puntuación (0-5)`.
Opcionales: `Evidencia (URL/Certificado/Documento),Notas`.
