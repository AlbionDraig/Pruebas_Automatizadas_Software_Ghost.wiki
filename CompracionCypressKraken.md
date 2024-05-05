# Comparación entre Cypress y Kraken

## Cypress

| **Pros**                            | **Contras**                           |
|------------------------------------|---------------------------------------|
| Facilidad de realizar flujos personalizados | Error pay() requests que aparece espontáneamente |
| Facilidad de realizar tareas reutilizables | Limitado a una sola instancia de ejecución |
| Se puede ejecutar con o sin interfaz gráfica | No tiene soporte para muchos navegadores |
| Se pueden visualizar los pasos de la ejecución cuando se ejecuta con interfaz gráfica | No permite la automatización de aplicativos en movlies |
|  |  |
|  |  |
|  |  |

## Kraken

| **Pros**                              | **Contras**                          |
|--------------------------------------|--------------------------------------|
| Kraken ofrece una sintaxis sencilla para escribir y ejecutar pruebas E2E, lo que facilita su adopción para equipos de desarrollo y pruebas. | No se pueden utilizar un archivo diferente al properties.json para ajustar las variables paramétricas del proceso, lo cual es problemático al manejar mucha informacion |
| Kraken es compatible con una amplia gama de navegadores y plataformas, lo que permite a los equipos de pruebas garantizar la compatibilidad de sus aplicaciones en diferentes entornos. | Solo permite un escenario por usuario y si se necesita ejecutar varios hay que crear una nueva feathure |
| Kraken ofrece una facíl ejecución de los escenarios de pruebas 2e2, lo que facilita a la agilidad de probar las pruebas implementadas | No permite manejar dos escenarios para el mismo usuario |
|  | Difícil instalación |
|  | No se encontró la forma de ejecutar headless |
|  | Es difícil el trabajo en simultaneo en la herramienta por manejar los mismos archivos para los pasos y los datos paramétricos |
|  |  |
