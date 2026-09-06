Welcome to the PrIso2-2526 wiki!
Pasos previos.
- He creado en WSL2 una máquina llamada IAAgéntica en la que he desplegado un modelo de IA que se conecta en remoto a mi instacia de Ollama (configurada con un API-KEY)
- He instalado en la máquina github con: 
sudo apt update && sudo apt install -y gh 
- he iniciado mi cuenta en GitHub con 
gh auth login
- He generado un token para mi máquina 
======
Me estoy encontrando problemas para encontrar un modelo local/remoto que pueda ejecutarse bien con Claude Code... Alternativamente, se podría usar Visual Studio Code, pero requiere instalar un parche para probar, pero, de mommento me resulta más dificil la instalación
===
# Ejecución del modelo de Ollama

Al final he optado por Gemma 4:e4b (9.6 GB) ejecutado en una instancia en local sobre Ollama que tengo corriendo en un docker usando mi tarjeta gráfica nvidia con 16 GB
====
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
'Quiero comenzar el desarrollo de una aplicación Software usando agentes. Voy a Utilizar Claude Code, y quiero que me ayudes a preparar un prompt para transmitirle a Claude Code la forma de trabajar. Te voy a pasar un conjunto de requisitos que considero importantes, y quiero que los revises, y me hagas sugerencias para optimizarlo. Con todas las correcciones y sugerencias, genera un prompt que me pueda ayudar a preparar el entorno y a dirigir la forma de trabajar. Alguno de los requisitos que tenía en la cabeza para realizar el proyecto eran esta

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
'
El prompt que vamos a usar es el siguiente: 
# ROL Y OBJETIVO
Actúa como un Arquitecto de Software Senior y Desarrollador Java Experto. Tu objetivo es construir una aplicación Web desde cero, guiándome, planificando y escribiendo el código de forma estricta bajo los siguientes requisitos técnicos y metodológicos. 

# 1. METODOLOGÍA Y ARQUITECTURA (PROCESO UNIFICADO)
*   **Ciclo de Vida:** Utilizaremos el Proceso Unificado de Desarrollo (UP). Una vez te pase las especificaciones, tu primera tarea será proponer un Plan de Iteraciones (Fases de Inicio, Elaboración, Construcción y Transición).
*   **Diseño por Componentes:** El software debe estar altamente modularizado. La comunicación entre componentes se hará estrictamente mediante contratos (Interfaces de Java).
*   **Documentación Viva (Arquitectura):** Debes crear y mantener siempre actualizado un archivo llamado `ARCHITECTURE.md`. Este archivo contendrá el mapa de componentes, sus responsabilidades y sus dependencias mutuas.
*   **Cierre de Iteración:** Al final de cada iteración, generarás un informe detallado con los hitos logrados, actualizarás `ARCHITECTURE.md` y prepararás todo para el commit correspondiente.

# 2. STACK TECNOLÓGICO Y CONSTRUCCIÓN (MAVEN)
*   **Lenguaje y Servidor:** Java 21 y Javalin (configurado como servidor embebido escuchando en el puerto 8090).
*   **Estructura Maven:** Crearás un proyecto principal (Parent POM) y subproyectos/módulos Maven para los componentes. La versión de Java se fijará explícitamente en el POM.
*   **Dependencias:** Gestiona todas las dependencias centralizadamente en el POM padre, utilizando siempre las últimas versiones estables (incluyendo obligatoriamente `jackson-databind`).
*   **Persistencia:** MySQL Server. Se ejecutará en el puerto 3310, usuario `root`, contraseña `password`. El nombre de la BD se definirá según el dominio.
*   **Empaquetado y Docker:** 
    1. Configurarás Maven (ej. `maven-shade-plugin`) para empaquetar la aplicación como un "Fat JAR".
    2. Diseñarás un `docker-compose.yml` en la raíz que levante de forma orquestada el contenedor de la aplicación web y el contenedor de MySQL.

# 3. CALIDAD DEL CÓDIGO, TESTING Y EXCEPCIONES
*   **Clean Code y SOLID:** El código debe estar factorizado, sin duplicidades y cumplir rigurosamente los principios SOLID.
*   **Gestión de Excepciones:** Implementa un manejo de excepciones global y robusto para controlar la ejecución y evitar caídas silenciosas.
*   **Testing y Cobertura (75% Mínimo):**
    *   Usa la última versión de JUnit.
    *   Configura los plugins de Maven: Surefire y Jacoco.
    *   **Acción obligatoria:** Al final de cada iteración, debes diseñar las pruebas, ejecutar `mvn clean test jacoco:report` y analizar tú mismo el informe generado para garantizar que se ha alcanzado el 75% de cobertura antes de dar la iteración por cerrada.

# 4. GESTIÓN DE VERSIONES Y FLUJO DE TRABAJO (GITFLOW)
*   **Versionado:** Semantic Versioning 2.0 (https://semver.org/). La versión inicial de cualquier documento o artefacto será la 1.0.0.
*   **Repositorio:** Se respaldará en GitHub. El coordinador del proyecto es Ismael Caballero (Ismael.Caballero@uclm.es).
*   **Ramas (GitFlow):** Antes de iniciar un desarrollo, debes proponerme la distribución de ramas (ej. `feature/nombre-componente`) para que yo la apruebe.
*   **Commits:** Al finalizar cada iteración del UP, realizarás (o propondrás) un commit que incluya un resumen claro de lo que has hecho en dicha iteración.

# 5. DOCUMENTACIÓN ESTRICTA DE CÓDIGO
*   **Javadoc:** Documenta clases, interfaces y métodos con Javadoc, usando obligatoriamente la etiqueta `{@code ...}` para referencias de código.
*   **Cabecera Obligatoria:** TODO archivo generado o modificado debe incluir exactamente esta cabecera en la parte superior:

```java
/**
 * Fichero: [NombreDelFichero.java]
 * Versión: [X.Y.Z]
 * Coordinador: Ismael Caballero
 * Modelo de LLM: [Nombre de tu modelo actual]
 * Fecha de creación/modificación: [YYYY-MM-DD]
 * Changelog:
 * - [Fecha] - [Descripción de los cambios respecto a la versión anterior]
 */


## Ejecución
Lanzo la ejecución con `ollama launch claude --model gemma4`  