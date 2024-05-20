# Estrategia de generación de datos

## Nota
- Se aplica la entrega proporcional a los 3 integrantes que conforman el `Equipo 12`.

## Recomendaciones

1. Algunos casos son susceptibles a fallar. Se recomienda que antes de ejecutar una prueba fallida, se valide en Ghost que la información base esté incluida en el despliegue o que no haya ninguna información (posts, tags, usuarios, etc.).
2. En ocasiones, se genera un fallo por realizar una gran cantidad de inicios de sesión por hora. Se recomienda validar si los fallos se deben a esta casuística. Recomendamos desplegar nuevamente Ghost para evitar el tiempo de espera que establece Ghost para volver a acceder.
3. Algunos casos pueden fallar por la naturaleza dinámica de la información, por lo que se recomienda ejecutar la prueba varias veces.
4. La información utilizada en los escenarios con datos a-priori se encuentra en `Generacion De Datos\Cypress\cypress\fixtures`

## Descripción de los Escenarios de las Pruebas desarrollador en Cypress

| **No. Escenario** | **Nombre**                | **Herramienta de datos a-priori** | **Herramienta de datos (pseudo) aleatorios** | **Herramienta de datos aleatorios** | **Descripción**                                                     |
|-------------------|---------------------------|-----------------------------------|----------------------------------------------|------------------------------------|---------------------------------------------------------------------|
| 01                | invalidPassword           | Json                              | Faker.js                                     | Faker.js                           | Prueba con una contraseña inválida.                                |
| 02                | invalidUser               | Json                              | Faker.js                                     | Faker.js                           | Prueba con un usuario inválido.                                     |
| 03                | createInvalidMember       | Json                              | Faker.js                                     | Faker.js                           | Crear un miembro con datos inválidos.                              |
| 04                | createMember              | Json                              | Mockaroo                                     | Faker.js                           | Crear un miembro con datos válidos.                                |
| 05                | editInvalidMember         | Json                              | Faker.js                                     | Faker.js                           | Editar un miembro con datos inválidos.                             |
| 06                | editMember                | Json                              | Faker.js                                     | Faker.js                           | Editar un miembro con datos válidos.                               |
| 07                | addTagToPage              | Json                              | Faker.js                                     | Faker.js                           | Añadir una etiqueta a una página.                                  |
| 08                | createPage                | Json                              | Faker.js                                     | Faker.js                           | Crear una página con datos válidos.                                |
| 09                | createPageWithBigTittle   | Json                              | Faker.js                                     | Faker.js                           | Crear una página con un título muy largo.                          |
| 10                | createPageWithSmallTittle | Json                              | Faker.js                                     | Faker.js                           | Crear una página con un título muy corto.                          |
| 11                | deletePageWithTag         | Json                              | Faker.js                                     | Faker.js                           | Eliminar una página que tiene una etiqueta.                        |
| 12                | deletePagePublish         | Json                              | Faker.js                                     | Faker.js                           | Eliminar una página publicada.                                     |
| 13                | editPage                  | Json                              | Faker.js                                     | Faker.js                           | Editar una página con datos válidos.                               |
| 14                | pageDelete                | Json                              | Faker.js                                     | Faker.js                           | Eliminar una página.                                               |
| 15                | previewPage               | Json                              | Faker.js                                     | Faker.js                           | Previsualizar una página antes de publicarla.                      |
| 16                | publishPage               | Json                              | Faker.js                                     | Faker.js                           | Publicar una página.                                               |
| 17                | unpublishPage             | Json                              | Faker.js                                     | Faker.js                           | Despublicar una página.                                            |
| 18                | addTagToPost              | Json                              | Faker.js                                     | Faker.js                           | Añadir una etiqueta a una publicación.                             |
| 19                | createPost                | Json                              | Faker.js                                     | Faker.js                           | Crear una publicación con datos válidos.                           |
| 20                | createSchedulePost        | Json                              | Faker.js                                     | Faker.js                           | Crear una publicación programada.                                  |
| 21                | deletePost                | Json                              | Faker.js                                     | Faker.js                           | Eliminar una publicación.                                          |
| 22                | editPost                  | Json                              | Faker.js                                     | Faker.js                           | Editar una publicación con datos válidos.                          |
| 23                | postWithBigTittle         | Json                              | Faker.js                                     | Faker.js                           | Crear una publicación con un título muy largo.                     |
| 24                | postWithSmallTittle       | Json                              | Faker.js                                     | Faker.js                           | Crear una publicación con un título muy corto.                     |
| 25                | previewPost               | Json                              | Faker.js                                     | Faker.js                           | Previsualizar una publicación antes de publicarla.                 |
| 26                | publishPost               | Json                              | Faker.js                                     | Faker.js                           | Publicar una publicación.                                          |
| 27                | unpublishPost             | Json                              | Faker.js                                     | Faker.js                           | Despublicar una publicación.                                       |
| 28                | createInvalidTag          | Json                              | Faker.js                                     | Faker.js                           | Crear una etiqueta con datos inválidos.                            |
| 29                | createTag                 | Json                              | Faker.js                                     | Faker.js                           | Crear una etiqueta con datos válidos.                              |
| 30                | editInvalidTag            | Json                              | Faker.js                                     | Faker.js                           | Editar una etiqueta con datos inválidos.                           |
| 31                | editTag                   | Json                              | Faker.js                                     | Faker.js                           | Editar una etiqueta con datos válidos.                             |
