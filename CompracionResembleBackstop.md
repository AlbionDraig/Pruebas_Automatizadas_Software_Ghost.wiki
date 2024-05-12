# Comparación entre Resemble y Backstop

## Resemble

| **Pros**                            | **Contras**                           |
|------------------------------------|---------------------------------------|
| Cuenta con una comparación visual precisa dado a su algoritmo para comparar imágenes web pixel a pixel, lo que permite detectar incluso sutiles cambios en la apariencia de una interfaz web.| Su implementación es muy estáticas, dado que se debe definir los escenarios y la ruta absoluta donde se encuentra las imágenes para ser comparadas  |
| Soportar multiples formatos de imagen comunes como JPEG, PNG y GIF | Se afecta su rendimiento cuando tiene que comparar grandes cantidades de imágenes  |
| Resemble puede ser personalizable dado  que ofrece las opciones para ajustar la sensibilidad de la comparación visual, lo que permite adaptar a las especificaciones requeridas. | Puede tener dificultades para detectar cambios en elementos dinámicos de la interfaz que no se encuentre en las imágenes que se tiene de referencia. |
| Resemble da la opción de implementar por un html un reporte personalizable que indique la comparación de imágenes en los escenarios probados |  Dado que estas pruebas de regresión están basados en comparación visual, es desgastante las actualizaciones de las imágenes de referencia y ajustar los criterios de comparación|

## Backstop

| **Pros**                              | **Contras**                          |
|--------------------------------------|--------------------------------------|
| Facil instalación y ejecución,  |Depende del navegador, por lo que no se puede ajustar nativamente para las carpetas de imágenes de entrada sino toca pasarlas como rutas al navegador Web  |
| Configurable para diferentes tipos de escenarios. |  No se puede ajusta las imágenes a validar antes de ejecutar el test por lo que toca hacer pasos adicionales para generar el reporte.|
|Entrega de informe detallado y de fácil interpretación de las imágenes comparadas  |No limpia la información, después o antes de cada ejecución, lo que genera muchos archivos residual.  |
| Permite interactuar directamente con el navegador para hacer comparaciones sencillas |  Solo permite comparar un par de imágenes a la vez.|
|  |  |
