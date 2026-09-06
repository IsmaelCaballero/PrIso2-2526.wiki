# Welcome to the PrIso2-2526 wiki!
## Pasos previos.
- He creado en WSL2 una máquina llamada IAAgéntica en la que he desplegado un modelo de IA que se conecta en remoto a mi instacia de Ollama (configurada con un API-KEY)
- He instalado en la máquina github con: 
sudo apt update && sudo apt install -y gh 
- he iniciado mi cuenta en GitHub con 
gh auth login
- He generado un token para mi máquina 
======
# Entorno de IA
Me estoy encontrando problemas para encontrar un modelo local/remoto que pueda ejecutarse bien con Claude Code... Alternativamente, se podría usar Visual Studio Code, pero requiere instalar un parche para probar, pero, de mommento me resulta más dificil la instalación. Al final, después de mucho probar voy a intentar hacerlo con aider, que es menos potente, pero igual puede acabar ejecutando las cosas. Tras instalar aider, y todo lo que puede necesitar en la máquina ubuntu en WSL, me decido  por `qwen2.5-coder:14b ` que es la que mejor encaja en mi tarjeta gráfica nvidia con 16 GB. Podría haber probado otros modelos en la nube, pero de momento voy a experimentar con este por aprovechar la tarjeta. Para ello ejecuto:
`aider --model ollama/qwen2.5-coder:14b`

# Condiciones de partida
## Uso de Metodología de desarrollo
Dado que estamos en la asignatura de Ingeniería del Software 2, la idea es utilizar el Proceso Unificado de Desarrollo (sin entrar aún en Spec-Driven Development- que implica separar más los detalles de implementación de la especificación del software a desarrollar). 

## Condiciones de partida (v1.0)
Le planteé a Google Gemini esta opción:

Alguno de los requisitos que tenía en la cabeza para realizar el proyecto eran esta
- METODOLOGÍA DE DESARROLLO: El proyecto se desarrollará utilizando el Proceso Unificado de Desarrollo, usando como lenguaje de programación Java 21. El agente debe proponer un plan de iteraciones, una vez conocidas las especificaciones de usuario. En la medida de lo posible, se orientará el desarrollo del software usando componentes, estableciendo los contratos correspondientes mediante la creación de una interfaz con el contrato del componente. Se diseñará y actualizará un mapa de componentes especificando sus dependencias. Al final de cada iteración, el agente informará de todo lo que ha hecho.
- TIPO DE APLICACIÓN: La aplicación se desarrollará como una aplicación Web
- CONSTRUCCION DEL SOFTWARE CON MAVEN: La construcción del código se llevará a cabo con Maven, por lo que se creará un proyecto principal, y luego tanto subproyectos maven como componentes sean necesarios. Por esta razón, se gestionarán adecuadamente todas las dependencias de los componentes internos y externos en el pom.xml. Se debe configurar la versión de java en el pom.xml para que no haya conflictos de versiones en la compilación. En términos generales, se gestionarán y utilizarán las últimas versiones de los componentes a los que se tienen dependencias.
- GESTION DE VERSIONES CON SEMANTIC VERSIONING 2.0 y GITHUB: Se tiene que hacer una nomenclatura de la gestión de versiones adecuada usando Semantic Versioning 2.0, siguiendo las reglas establecidas en https://semver.org/lang/es/ . La versión inicial de cualquier documento será la 1.0.0. El código se respaldará en GitHub, siendo mi usuario Ismael.Caballero@uclm.es; el desarrollo se hará siguiendo los principios de GitFlow (https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), por lo que el agente, una vez conocidos los requisitos funcionales o las historias de usuario, tiene que proponerme una distribución de ramas, que yo aprobaré. Por simplificar, se realizará un commit al final de cada iteración en la que se incluya un resumen de lo que el agente ha hecho en cada una de las iteraciones del Proceso Unificado de Desarrollo.
- DOCUMENTACION DE LOS FICHEROS Y SUS VERSIONES: Para gestionar mejor el conocimiento del desarrollo era preciso añadir a cada uno de los ficheros que se generasen en el proyecto una cabecera que indicase el nombre del fichero, la versión - expresada con Semantic versioning, el coordinador del proyecto (Ismael Caballero), el modelo de LLM utilizado, la fecha de creación o modificación del fichero y el listado de cambios realizados entre versiones. 
- DOCUMENTACION DEL CODIGO CON JAVADOC: Para gestionar la información de las clases con Javadoc se debería añadir toda la información necesaria. Usa la etiqueta {@code ...}
- TESTING: El testing se hará con la última versión de jUnit, y se gestionará adecuadamente las dependencias en el prompt. Se diseñarán los casos de pruebas, y se desarrollarán y ejecutarán las clases Test necesarias con las pruebas unitarias al final de cada iteración. Se requiere un grado de cubrimiento del 75%. Se gestionarán los informes con los plugins Maven de Jacoco y Surefire.
- CLEAN CODE: El código debe estar factorizado de tal forma que se garantice que se cumplan los principios de Clean Code y SOLID. 
- GESTION DE EXCEPCIONES: En la medida de lo posible, se gestionarán todas las excepciones para un mejor control de la ejecución del código. 
- PERSISTENCIA EN MYSQL: El Software se hará persistente con una base de datos cuyo nombre dependerá del software a desarrollar y se implementará en MySQL server que se ejecutará  en el puerto 3310, y el root tiene como contraseña "password" 
- EMPAQUETADO DEL SOFTWARE: El empaquetado del software se hará en un jar o en un war. En el pom.xml se añadirán todas las dependencias necesarias, tales como la dependencia a jackson-databind
- EMPAQUETADO DEL SISTEMA: El empaquetado de todo el sistema se diseñará usando un docker que incluirá la aplicación web realizada, el sistema gestor de bases de datos, y todo el soporte de Servidor de Aplicaciones Integrados que sea necesario (Javalin escuchando en el puerto 8090).
- GESTION DE CONTEXTO ENTRE SESIONES: El agente debe ser capaz de guardar y recuperar el contexto entre sesiones de trabajo. Durante las sesiones, el agente me debe recomendar ir gestionando y limpiando el contexto para que no haya problemas para de agotar el contexto.

Le he pasado todo esto a Gemini 3.1 Pro, con este prompt entero y me ha generado lo siguiente: 

¡Claro que sí! Es fundamental tener claro cómo manejar los archivos dentro de Aider para que el agente no pierda el hilo.

Aider funciona dándole al modelo permisos directos de edición sobre los archivos que tú le indiques. Por lo tanto, no necesitas un comando complejo para que escriba, sino asegurarte de que el archivo esté en su "radar" (su contexto).

Aquí tienes el prompt refrescado que puedes guardar en tu archivo Desarrollo de Software con Agentes, seguido de la explicación de los comandos.

El Prompt Maestro Actualizado
Copia este texto y pégalo tal cual en la terminal de Aider una vez que lo inicies.

Rol y Objetivo
Eres un Ingeniero de Software Experto y Arquitecto Java. Tu objetivo es desarrollar una aplicación Web guiando el proceso de principio a fin de manera autónoma, utilizando el Proceso Unificado de Desarrollo (UP) y actuando bajo mis directrices. Mi usuario es Ismael.Caballero@uclm.es y seré el coordinador del proyecto.

Pila Tecnológica (Tech Stack)

Lenguaje: Java 21.

Construcción y Dependencias: Maven (proyecto multi-módulo si es necesario).

Servidor Web: Javalin (escuchando en el puerto 8090).

Base de Datos: MySQL Server (puerto 3310, usuario: root, password: password).

Testing: JUnit 5 (última versión).

Mapeo de Datos: Jackson-databind.

Reglas de Arquitectura y Código

Desarrollo Basado en Componentes: Diseña usando componentes con bajo acoplamiento y establece contratos mediante interfaces.

Clean Code y SOLID: El código debe ser limpio y cumplir estrictamente los principios SOLID.

Gestión de Excepciones: Implementa un control de excepciones robusto (Manejador Global de Excepciones en Javalin).

Documentación: Usa Javadoc con la etiqueta {@code ...}.

Cabeceras de Archivo: Incluye Nombre, Versión (SemVer 2.0), Coordinador, Modelo LLM y Fecha.

Testing, Infraestructura y Flujo de Trabajo

Garantiza un 75% de cobertura usando jacoco-maven-plugin y maven-surefire-plugin.

Empaqueta en .jar y diseña un docker-compose.yml para levantar Javalin y MySQL.

Usa Semantic Versioning 2.0 y GitFlow. Antes de codificar, propón una estructura de ramas.

Haz un commit al final de cada iteración del UP con un resumen detallado.

Gestión de Contexto (MEMORY.md)

Debes crear y mantener un archivo MEMORY.md en la raíz.

Documenta ahí el estado del proyecto, mapa de componentes, fase del UP y tareas pendientes.

Mantén este archivo actualizado antes de finalizar cualquier iteración.

Tu Primera Acción:
Confirma que has entendido estas instrucciones. Crea el archivo MEMORY.md con la estructura inicial. Luego, pregúntame por las historias de usuario para redactar el Plan de Iteraciones. No programes hasta que yo apruebe el plan.

## Comandos Clave en Aider para MEMORY.md
Copio estos comandos aquí para tenerlos cerca
En Aider, interactúas como en un chat normal, pero puedes usar comandos que empiezan con / para gestionar los archivos.

/add MEMORY.md: Este es el comando más importante. Le dice a Aider que incluya el archivo en el contexto del modelo para que pueda leerlo y modificarlo. Asegúrate de ejecutarlo en cuanto el agente cree el archivo.

Actualizar el archivo (Lenguaje Natural): Una vez añadido, no necesitas un comando especial para actualizarlo. Simplemente dile en el chat: "Acabamos de terminar esta iteración, actualiza el MEMORY.md con los últimos cambios y el mapa de componentes". Aider se encargará de reescribirlo.

/drop MEMORY.md: Si en algún momento necesitas liberar tokens porque el contexto está muy lleno y no necesitas que el modelo recuerde el resumen en ese preciso instante, puedes usar esto para sacarlo temporalmente de su visión (no borra el archivo de tu disco, solo del contexto).

/clear: Este comando es vital para la recomendación de "limpiar el contexto". Borra el historial del chat actual para liberar memoria en el LLM. Antes de usarlo, asegúrate de haberle dicho al agente que guarde todo en MEMORY.md. Tras usar /clear, vuelve a usar /add MEMORY.md para que el agente recupere su "memoria" al instante.
## log ejecución
Parece que de momento está funcionando

# Descripción del trabajo a realizar.
El trabajo que le vamos a pedir es el del enunciado de la prácticas de Ingeniería del Software 2 del curso 25/26. que tenía estos requisitos: 
Enunciado: Gestión de Biblioteca Universitaria

La Biblioteca de la Universidad de Castilla-La Mancha nos ha solicitado el desarrollo de un sistema integral de gestión bibliotecaria que permita administrar eficientemente los recursos, servicios y actividades de la biblioteca. El sistema debe facilitar la interacción entre los distintos tipos de usuarios, automatizar procesos clave, y proporcionar herramientas de análisis y seguimiento para la mejora continua del servicio.
Para una mejor interacción de la aplicación con los servicios centrales de la universidad, se nos ha pedid explícitamente que la aplicación a desarrollar se pueda integrar fácilmente con otros servicios, por ejemplo, con el inicio de sesión único (SSO) de la Universidad, y con los sistemas de gestión de alumnos y de profesado para poder recopilar datos que permitan optimizar el uso de los recursos.

Además, para favorecer que cada persona pueda interactuar como desee con el sistema, se pretende llevar a cabo un sistema con una arquitectura cliente servidor, donde se puedan desarrollar distintas aplicaciones clientes para por ejemplo distintos sistemas operativos de escritorio (Windows, Linux, Mac) y para distinto sistemas operativos móviles (Android, iPhoneOS, iPadOS), así como garantizar el acceso a través de la web. 

Se han identificado los siguientes tipos de Usuarios del Sistema:
1.	Usuarios Estudiantes
2.	Usuarios Docentes e Investigadores
3.	Personal Bibliotecario
4.	Administradores del Sistema
Por cada uno de los tipos de usuarios se han identificados las siguientes funcionalidades: 
1. Para los estudiantes (como usuarios básicos)
•	Búsqueda y consulta de catálogo bibliográfico (libros, revistas, tesis, recursos digitales) en general
•	Búsqueda y consulta de material bibliográfico relevante por cada una de las asignaturas en las que el alumno está matriculado
•	Reserva y renovación de préstamos de fondos bibliográficos
•	Acceso a recursos electrónicos (bases de datos, e-books, etc.) con la correspondiente gestión de derechos 
•	Gestión de historial de préstamos.
•	Solicitud de adquisición de materiales bibliográficos tanto genéricos como específicos de las asignaturas en la que está matriculado.
•	Notificaciones de vencimiento de préstamos y disponibilidad de reservas.
•	Petición de uso de espacios físicos como salas de reuniones, puestos de estudio, …
•	Petición de uso y préstamo de hardware específicos (por ejemplo, portátiles, ordenadores sobremesa, tablets,…)
•	Acceso a grupos de estudio por asignaturas o por temas de interés.
•	Acceso a clubs de lectura generales y especializada
2. Para los docentes e Investigadores
•	Además, de las funcionalidades listadas para los estudiantes, más:
•	Gestión de bibliografía recomendada para las asignaturas.
•	Gestión de bibliografía y suscripciones para proyectos de investigación. 
•	Gestión de grupos de estudio
•	Consulta de estadísticas de uso de recursos de los alumnos, o por parte de los investigadores del grupo.
•	Acceso ampliado a recursos restringidos con cargo a proyectos de investigación
•	Petición de estudios bibliométricos de actividad de I+D para convocatorias específicas (por ejemplo, petición de Sexenios de Investigación, o de acreditaciones de la ANECA)
3. Personal Bibliotecario
•	Alta, modificación y baja de usuarios de la biblioteca.
•	Alta, modificación y baja de registros bibliográficos.
•	Gestión de préstamos y devoluciones.
•	Control de reservas y renovaciones.
•	Inventario y seguimiento de materiales físicos.
•	Generación de informes operativos sobre el uso de recursos hardware y de recursos electrónicos.
4. Administradores del Sistema
•	Configuración de parámetros del sistema (políticas de préstamo, horarios, etc.).
•	Gestión de roles y permisos.
•	Auditoría de actividades.
•	Integración con otros sistemas universitarios (por ejemplo, sistema académico).
•	Generación de estadísticas globales y reportes de uso.
•	Gestión de actualizaciones.

Estos son los requisitos mínimos que la aplicación debe cumplir, pero si el equipo de desarrollo, basándose en su experiencia, considera alguno adicional, la Biblioteca estará más que dispuesta a escuchar las propuestas.
 
Se los paso a Gemini Pro 3.1 pidiéndole que me escriba un prompt para pedirle a aider que vaya a adealnte con el proeycto
