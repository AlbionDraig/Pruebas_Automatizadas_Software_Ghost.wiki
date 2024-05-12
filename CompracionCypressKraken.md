# Comparación entre Cypress y Kraken

## Cypress

| **Pros**                            | **Contras**                           |
|------------------------------------|---------------------------------------|
| Facilidad de realizar flujos personalizados | Error pay() requests que aparece espontáneamente |
| Facilidad de realizar tareas reutilizables | Limitado a una sola instancia de ejecución |
| Se puede ejecutar con o sin interfaz gráfica | No tiene soporte para muchos navegadores |
| Se pueden visualizar los pasos de la ejecución cuando se ejecuta con interfaz gráfica | No permite la automatización de aplicativos en movlies |
| Maneja una arquitectura moderna y entendible para realizar pruebas e2e | No se puede fiar de los elementos escogidos para crear los pasos de los casos de pruebas dado que pueden ser variantes y hace que genere error. |
| Proporciona una realimentación en tiempo real durante la ejecución de los escenarios de pruebas indicando si fue exitoso o fallido | Deben tener un gra conocimiento de Javascript y manejo de elementos web si se quiere implementar los escenarios de pruebas robustos |
| Proporciona capacidades en control y depuración de los escenarios de prueba, por ejemplo, la capacidad de pausar o reanudar las pruebas, también tiene la capacidad de capturar pantalla y hacer videos.  | |

## Kraken

| **Pros**                              | **Contras**                          |
|--------------------------------------|--------------------------------------|
| Ofrece una sintaxis sencilla para escribir y ejecutar pruebas E2E basadas en BDT, lo que facilita su adopción para equipos de desarrollo y pruebas. | No se pueden utilizar un archivo diferente al properties.json para ajustar las variables paramétricas del proceso, lo cual es problemático al manejar mucha información |
| Ofrece una opcion fácil de entender y ejecutar de los escenarios de pruebas E2E, lo que facilita a la agilidad de probar las pruebas implementadas | Solo permite un escenario por usuario y si se necesita ejecutar varios hay que crear una nueva feathure |
|  | No permite manejar dos escenarios para el mismo usuario |
|  | Difícil instalación |
|  | Poca documentación, por ejemplo, no se encontró la forma de ejecutar headless |
|  | Es difícil el trabajo en simultaneo en la herramienta por manejar los mismos archivos para los pasos y los datos paramétricos |
|  | Depende mucho de la velocidad de carga de la página, por lo que hubo casos donde se agregaron tiempos de espera por elementos |
