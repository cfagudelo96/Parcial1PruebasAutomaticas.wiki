# Estrategia general
Se expone en esta wiki la estrategia de pruebas a aplicar para la aplicación web [Los Estudiantes](https://losestudiantes.co/) y la aplicación móvil [AntennaPod](https://play.google.com/store/apps/details?id=de.danoeh.antennapod&hl=es_CO) en el contexto de la porción práctica del primer parcial de Pruebas Automáticas (MISO-4208).

Para empezar, se aclara que para ambas aplicaciones se tiene un presupuesto de 10 horas hombre y 10 horas máquina para la realización de pruebas. Se tratará de dar a ambas aplicaciones una cantidad igual de horas hombre y horas máquina, aunque esto no es garantizado. También, debido a las restricciones que tengo como persona que recientemente ingresó al mundo laboral y debe pasar horas en sistemas de transporte público, este tiempo será destinado a realizar pruebas exploratorias sobre ambas aplicaciones para descubrir sus funcionalidades y pensar mejor en cómo construir las pruebas automáticas sobre la aplicación. Para ambas aplicaciones se realizarán además pruebas de tipo random, puesto que estas aprovechan bastante el tiempo de máquina disponible. A continuación, se hará un análisis del contexto y las características de cada aplicación para orientar la estrategia de pruebas.

## Estrategia para Los Estudiantes
Los Estudiantes es una aplicación web creada con el objetivo de permitir a los estudiantes universitarios ~~criticar sin piedad~~ calificar a los docentes de sus instituciones educativas, exponiendo las fortalezas y debilidades de cada docente como pedagogos. La aplicación se encuentra actualmente en un estado funcional, contando ya con múltiples usuarios y registros de calificaciones. La aplicación es además responsive.

Dadas las características de esta aplicación será importante realizar pruebas desde múltiples navegadores, usando también múltiples dimensiones para asegurarse que su comportamiento responsive sea adecuado.

Para aplicar random testing en esta aplicación se hará uso de la librería GremlinsJS, modificando los gremlins de forma tal que no generen tantas acciones innecesarias. También se implementará un logger de forma tal que pueda accederse a los registros de las acciones generadas por los gremlins para ver los trazos que llevaron a error, también se guardará registro de las semillas utilizadas en cada ejecución. Se registrará un error en los gremlins si los fps de la aplicación bajan de un threshold.

Las especies de gremlins y mogwais que serán usadas teniendo en cuenta que los estudiantes es una aplicación web serán las siguientes:
* clickerGremlin: Se restringe este gremlin para que haga únicamente click en botones, anchor tags e imágenes.
* formFillerGremlin: Se restringe este gremlin para que solo tenga interacción con elementos visibles y habilitados.
* scrollerGremlin.
* alertMogwai.
* fpsMogwai.
* gizmoMogwai.

También se cambia la estrategia de la horda para darle una prioridad mayor al formFiller gremlin (45%), luego al clicker gremlin (45%) y por último al scroller (10%).

Se implementaron para esta aplicación pruebas BDT implementadas con Cucumber usando Webdriver.io. Se trató de implementar pruebas para los features de Login, Sign up y buscar profesores. Se realizaron también para estos múltiples escenarios en la mayoría de features.

## Estrategia para AntennaPod
AntennaPod es una aplicación móvil Open Source para dispositivos Android que permite suscribirse y descargar podcasts. La aplicación se encuentra actualmente en un estado funcional y goza de una buena calificación en la Google Playstore.

Para esta aplicación será importante realizar pruebas random dada la facilidad para realizarlas en Android. Desafortunadamente no se tuvo mucho tiempo para implementar pruebas aleatorias, y por errores de dependencias no se tuvo mucho tiempo para implementar BDT. Se hizo el diseño de estas pruebas a partir de las pruebas exploratorias, pero no se logró implementar todas estas pruebas.
