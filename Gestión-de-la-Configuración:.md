* **Introducción:**

  El propósito de esta Gestión de configuración es establecer y proteger la integridad 
  del proyecto y sus componentes a través de la vida útil del producto, desde la 
  determinación de las necesidades de los usuarios y la definición de los requisitos a 
  través de los procesos de desarrollo, prueba y entrega de un producto, así como 
  durante la instalación, operación, mantenimiento y eventual retirada.

  Para la gestión del proyecto serán necesarios los conocimientos de los siguientes 
  términos:
    * **Build:** es la versión operativa del sistema o de un componente que incorpora un 
  subconjunto específico de las capacidades que la versión final deberá tener. Un 
  ejemplo sería una build que incorpore la gestión de las vacunaciones (CdUs 8, 9 y 5).
    * **Baseline:** es la especificación o producto que ha sido formalmente revisado y 
  sobre el que se ha alcanzado un acuerdo, y que, por tanto, sirve de base para futuros 
  desarrollos. Para este trabajo consideraremos como baseline a aquella build que 
  incorpore la implementación de los requisitos con mayor prioridad, en este caso, CdU 
  1, CdU 7, CdU 2.
    * **Change Request:** es una petición por parte de un cliente interno o externo para 
  hacer un cambio a la línea base de la configuración. Las peticiones de cambios deben 
  ser evaluadas y aprobadas por el Consejo de Control de Configuración.

* ****Criterios para la identificación de los elementos de configuración a los cuales el CM será aplicado:****

  En cuanto al versionado, los cambios se verán aplicados por cada versión que vayamos 
  originando. Se aplica una versión de semántica del tipo M.m.p donde para cambios de 
  funcionalidad que son compatibles con la versión anterior se incrementa “m” y para los 
  cambios más importantes donde se encuentra difícil la compatibilidad con la versión 
  anterior se incrementa “M”, mientras que “p” será para “patch” que es para los 
  arreglos de tipo leve de una versión. Se creará una versión alpha, beta y una final a 
  la que se llamará (p.e.) Release 1.0.0.

  Cada una de las versiones se corresponderá con un ciclo del proyecto, por lo tanto, se 
  llevará a cabo un ciclo completo para el desarrollo de cada una de las nuevas 
  versiones. Cada versión implementara una nueva funcionalidad siendo flexible esta     
  cantidad en consideración con su complejidad.

  Sobre herramientas de las que se conozcan los principios básicos de su uso y que estén 
  a nuestra disposición, haríamos uso de Visual Studio Code para desarrollar el proyecto 
  utilizando el lenguaje de programación Java, en concreto utilizaríamos su versión 8, 
  también será necesario el paquete de herramientas Java Development Kit.

  Será igualmente necesario el uso de la herramienta de gestión y creación de proyectos 
  Maven que, además, ayudará al control de las dependencias del código. En cuanto a los 
  modelos a desarrollar en las fases de Análisis-Diseño se construirán por medio de las 
  herramientas que nos suministra Visual Paradigm en su versión 16.0.2.

  Se hará uso de la plataforma GitHub como repositorio para alojar el proyecto, 
  utilizándolo, como un punto común donde puedan acceder todos los integrantes 
  implicados en el proyecto.

  Por último, utilizaremos el branching típico de GitHub. Crearemos una rama “develop” 
  en la que cada uno de los integrantes podrá ir incorporando diferentes características 
  que se vayan desarrollando, de esta rama "develop” surgirán varias ramas “features”, 
  en las cuales se desarrollarán todas las características que irán incorporando a la 
  rama “develop”.

  Finalmente, para el arreglo de problemas menores que vayan surgiendo, se crearán ramas 
  “bugfix” y “hotfix”. Todo el trabajo se incluirá finalmente en la rama inicial 
  “master”.
