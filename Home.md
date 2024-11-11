# Funcionalidades
| Funcionalidad       | Descripción                                                        |
|---------------------|--------------------------------------------------------------------|
| Analíticas  | Se permite observar por medio de una visualización la cantidad de miembros en la pagina, Post creados recientemente y acciones realizadas dentro del sitio por medio de una tabla de acciones. |
| Listado de paginas     | Se permite visualizar por medio de una tabla la cantidad de Pages creadas y su información básica (Titulo, autor, estado de publicación y cuando fue creada), ademas de tener filtros para ordenar y filtrar dicha tabla. |
| Crear Miembro     | Se permite crear miembros de la página, estos son aquellos que están suscritos. Nos permite asignar los siguientes campos: Nombre (Formato de entrada de texto, no obligatorio), Correo (Formato de correo electrónico, obligatorio único), Etiquetas (Formato de texto, no obligatorio) y Nota (Formato de texto, máximo 500 caracteres, no obligatorio)Se permite crear miembros de la página, estos son aquellos que están |
| Editar Miembro     | Se permite editar miembros de la página, estos son aquellos que están suscritos. Nos permite asignar los siguientes campos: Nombre (Formato de entrada de texto, no obligatorio), Correo (Formato de correo electrónico, obligatorio único), Etiquetas (Formato de texto, no obligatorio) y Nota (Formato de texto, máximo 500 caracteres, no obligatorio)Se permite crear miembros de la página, estos son aquellos que están |
| Crear Tag    | Permite crear y gestionar la configuración de los Tags para clasificar diferentes recuros dentro de Ghost como, por ejemplo, una publicación. Da la opción de asignar un nombre para identificarlo, una descripción y una etiqueta.                    |
| Crear Página    | Permite crear una página nueva la cual cuenta con su propia url, la página puede contener posts al igual que la página principal y puede editarse                        |
| Editar Página    | Permite agregar o remover posts de las páginas creadas, también permite despublicar una página para vovlerla nuevamente un borrador.                        |


# Escenarios de prueba 

| Identificador | Funcionalidad | Escenario de Prueba                                                                 | Descripción                                                                                                    |
|---------------|---------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| EP-001        | Listado de páginas    | Actualización del listado de páginas al momento de creación | Al iniciar sesión, debo poder crear una página, y al momento de crearla, debería ver el listado de páginas actualizado con mi nueva página |
| EP-002        | Listado de páginas    | Ordenamiento por fecha de creación de las páginas | Al iniciar sesión, debo poder crear dos páginas, y al momento de visualizarlas, deberían estar ordenadas por fecha de creación |
| EP-003        | Analíticas    | Incremento del contador de miembros al crear un nuevo miembro                       | Cuando el usuario administrador crea un miembro válido para su sitio, el contador en la gráfica de miembros debe incrementarse inmediatamente. |
| EP-004        | Analíticas    | Incremento de filas en la tabla de posts al crear un nuevo post                     | Cuando el usuario administrador crea un nuevo post, la tabla de "Posts recientes" debe reflejar el nuevo registro con una fila adicional. |
| EP-005        | Analíticas    | Aparición de la tabla de actividades al realizar una acción | Al crear un miembro en su sitio, el usuario administrador debe ver que se genera una acción en la tabla de "Actividades". |
| EP-006        | Creación de miembros    | Crear un miembro | Al crear un miembro debe quedar registrado en la tabla de miembros del sitio. este debería ser creado de manera satisfactoria y debería verse en el listado de miembros. |
| EP-007        | Creación de miembros    | Crear un miembro con el nombre de un miembro ya existente | Al crear un miembro que tenga el mismo nombre que uno de los miembros ya existentes en el sitio, este debería ser creado satisfactoriamente y debe quedar registrado en la tabla de miembros. |
| EP-008        | Creación de miembros    | Crear un miembro sin nombre | Al crear un miembro sin nombre, este debe guardarse satisfactoriamente, y en el listado debe salir su correo electrónico como su nombre. |
| EP-009        | Creación de miembros    | Crear un miembro con un correo electrónico invalido | Al crear un miembro con un correo electrónico invalido, este debe no ser creado y no visualizarse en la lista. |
| EP-010        | Editar miembro    | Editar un miembro existente | Al editar un miembro existente, este debe ver sus cambios reflejados en la tabla de miembros |
| EP-011        | Editar miembro    | Editar miembro con correo electrónico repetido | Al editar un miembro existente con un correo electrónico de un miembro ya existente, la operación debe se rechazada y no reflejar los cambios en la tabla |
| EP-010        | Editar un miembro    | Editar miembro con un correo electrónico invalido | Al editar un miembro existente con un correo electrónico invalido, la operación debe ser rechazada y no reflejar estos cambios en la tabla. |
| EP-013        | Crear Página | Navegación hasta la página nueva | Tras crear una página nueva, se debe poder navegar a su url.  |
| EP-014        | Crear Página | Aparición de la página en el menú de páginas del editor  | Tras crear una nueva página, esta debe aparecer en el menú del editor  |
| EP-015        | Editar Página | Abrir la vista del editor | Al acceder a una página creada y seleccionar la opción editar, esta debe dirigir a la vista del editor |
| EP-016        | Editar Página | Agregar contenido a la página | Tras incluir contenido en la página (título y párrafo de prueba) este este debe aparecer en la nueva página  |
| EP-017        | Editar Página | Des-publicar página  | Tras des-publicar una página esta debe quedar marcada como un “borrador” en el menú de paginas  |
| EP-018 | Crear nuevo tag | Crear un nuevo tag con un nombre válido | Se realiza la creación de un nuevo tag asignando solamente un nombre válido y este debe poder ser guardado de forma exitosa. |
| EP-019 | Crear nuevo tag | Crear un nuevo tag con un nombre no válido | Se realiza el proceso de creación de un nuevo tag sin asignarle un nombre al mismo y se intenta guardar, esperando que la aplicación muestre que hay un error en la creación del tag. |
| EP-020 | Crear nuevo tag | Crear un nuevo tag con una descripción no válida | Se realiza el proceso de creación de un tag, asignando un nombre válido y una descripción que supere el límite de caracteres permitidos, se espera que la aplicación indique que no se puede crear el tag. |
| EP-021 | Crear nuevo tag | Crear un nuevo tag con un 'slug' no válido | Se realiza el proceso de creación de un tag, asignando un nombre válido y un 'slug' que supere el límite de caracteres permitidos, se espera que la aplicación indique que no se puede crear el tag. |
| EP-022 | Crear nuevo tag | Crear un nuevo tag interno | Se realiza el proceso de creación de un tag interno para Ghost, con la información válida para su creación, se espera que el tag se liste en la sección que muestra el listado de tags internos. |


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
