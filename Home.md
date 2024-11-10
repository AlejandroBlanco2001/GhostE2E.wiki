# Funcionalidades
| Funcionalidad       | Descripción                                                        |
|---------------------|--------------------------------------------------------------------|
| Analíticas  | Pantalla principal del panel de "Dashboard", que cuenta con la visualización de la cantidad de miembros, post recientes y acciones realizadas dentro del sitio. |
| Listado de paginas     | Pantalla principal del panel de "Pages", que cuenta con una tabla que muestra la cantidad de Pages creadas, ademas de tener filtros para ordenar y filtrar dicha tabla. |
| Crear Pagina     | Descripción detallada de la funcionalidad 3                        |
| Editar Pagina     | Descripción detallada de la funcionalidad 4                        |
| Funcionalidad 5     | Descripción detallada de la funcionalidad 1                        |
| Funcionalidad 6     | Descripción detallada de la funcionalidad 1                        |


# Escenarios de prueba 

| Identificador | Funcionalidad | Escenario de Prueba                                                                 | Descripción                                                                                                    |
|---------------|---------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| EP-001        | Listado de páginas    | Actualización del listado de páginas al momento de creación | Al iniciar sesión, debo poder crear una página, y al momento de crearla, debería ver el listado de páginas actualizado con mi nueva página |
| EP-002        | Listado de páginas    | Ordenamiento por fecha de creación de las páginas | Al iniciar sesión, debo poder crear dos páginas, y al momento de visualizarlas, deberían estar ordenadas por fecha de creación |
| EP-003        | Analíticas    | Incremento del contador de miembros al crear un nuevo miembro                       | Cuando el usuario administrador crea un miembro válido para su sitio, el contador en la gráfica de miembros debe incrementarse inmediatamente. |
| EP-004        | Analíticas    | Incremento de filas en la tabla de posts al crear un nuevo post                     | Cuando el usuario administrador crea un nuevo post, la tabla de "Posts recientes" debe reflejar el nuevo registro con una fila adicional. |
| EP-005        | Analíticas    | Aparición de la tabla de actividades al realizar una acción | Al crear un miembro en su sitio, el usuario administrador debe ver que se genera una acción en la tabla de "Actividades". |
| EP-013        | Crear Página | Navegación hasta la página nueva | Tras crear una página nueva, se debe poder navegar a su url.  |
| EP-014        | Crear Página | Aparición de la página en el menú de páginas del editor  | Tras crear una nueva página, esta debe aparecer en el menú del editor  |
| EP-015        | Editar Página | Abrir la vista del editor | Al acceder a una página creada y seleccionar la opción editar, esta debe dirigir a la vista del editor |
| EP-016        | Editar Página | Agregar contenido a la página | Tras incluir contenido en la página (título y párrafo de prueba) este este debe aparecer en la nueva página  |
| EP-017        | Editar Página | Despublicar página  | Tras despublicar una página esta debe quedar marcada como un “borrador” en el menú de paginas  |

# Retro-alimentación de las herramientas
## Playwright

Como grupo estamos de acuerdo que Playwright es una de las herramientas mas completas con las que contamos actualmente en el mercado, su versatilidad, facilidad de configuración y disponibilidad en una múltiple cantidad de lenguajes, permite que esta herramienta es mas a la vanguardia que otras como lo pueden ser Selenium o Cypress.

EL desarrollo de las pruebas y su escritura, cuenta con muchas similaridades con respecto a las herramientas previamente nombradas, lo que permite que migrar de una a la otra, sea un proceso bastante moderado y lo que cambie al final del día es un poquito la sintaxis.

Su ejecución es bastante rápida hasta para maquinas sin tanta fuerza de computo (hasta con la opción de ver el navegador activada), el sistema de reportes al final de ejecución, añadido con el traceback en caso de erres brindan un reporte general bastante completo para verificar la ejecución de las pruebas fallidas, ademas de la inclusión de las fotos de la pantalla y hasta la opción de grabar un vídeo por ejecución si se desea.

En conclusión, pensamos que PLaywright es una herramienta bastante poderosa que podría ser fácilmente incluida en cualquier flujo de desarrollo para el uso de pruebas punta a punta automatizadas.

## Kraken

Como grupo estamos de acuerdo en que Kraken cuenta con una velocidad de ejecución en las pruebas bastante elevada, llegando a ejecutarlas con una velocidad parecida a la de Playwright, esto puede ser debido a que usa Javascript como lenguaje de base, y no tiene que realizar el proceso de compilación como la otra herramienta que esta sobre Typescript.

Sentimos que su configuración puede llegar a ser un poquito compleja dentro del flujo de este proyecto, puesto que este se inicia dentro de un contenedor de Docker, sin embargo, luego de que este arranca el contenedor su estabilidad es bastante aceptable. De igual manera sentimos que hacer uso de la sintaxis de Gherkin, ayudo mucho a la comprensión de como se lee la prueba, y abre la puerta que no desarrolladores ante un ecosistema poblado previamente

Uno de los inconvenientes que encontramos como grupo es el hecho de que este escrito sobre Javascript, aunque esto ofrezca una velocidad bastante rápida, el sacrificio que se hace a nivel de tipos y auto completado afecta de una manera drástica la velocidad de desarrollo y la experiencia de desarrollo, donde es necesario contar con la documentación de las dos herramientas en las que se basa la herramienta para tener mayor claridad en como se realizan los pasos, esto básicamente, hace que la herramienta sea muy compleja de utilizar, ademas de que no debido a que el repositorio mismo tampoco cuenta con una documentación extensa de como realizar muchas de las cosas con la herramienta.

Ademas, al analizar el proceso de instalación de la herramienta, notamos que esta agregaba una cantidad de paquetes de terceros que no eran necesarias dentro del contexto web, como lo pueden ser el paquete `adb` que es utilizado para el desarrollo de herramientas en dispositivos con sistema operativo Android. Esta es un inconveniente, puesto que hace al paquete una dependencia mas pesada, que puede afectar a tiempos de ejecución de CI's.

En conclusión, sentimos que es una herramienta que debería ser usada en contexto específicos, especialmente para parte de pruebas móviles, que parece que era la intención inicial de la herramienta, de igual manera pensamos que es una buena herramienta para entender la construcción de herramientas bajo la sintaxis Gherkin y las posibilidades que abre para que las personas no des arrolladoras pueden hacer pruebas fuera de las de sistema, como las de aceptación.
