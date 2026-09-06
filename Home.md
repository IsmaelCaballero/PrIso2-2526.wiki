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
AL final he optado por Gemma 4 (9.6 GB) ejecutado en una instancia en local sobre Ollama aprovechando que mi tarjeta gráfica tiene 16 GB
====
# Condiciones de partida
## Uso de Metodología de desarrollo
En principio, la idea era utilizar como base algunos aspectos de Proceso Unificado de Desarrollo (sin entrar aún en Spec-Driven Development- que implica separar más los detalles de implementación de la especificación del software a desarrollar). 

## Condiciones de partida (v1.0)
Le planteé a Google Gemini esta opción:

Alguno de los requisitos que tenía en la cabeza para realizar el proyecto eran esta
- El proyecto se desarrollará utilizando el Proceso Unificado de Desarrollo, usando como lenguaje de programación Java
- La aplicación se desarrollará como una aplicación Web
- Descomponer el desarrollo del software en componentes que fueran evolucionando con el desarrollo en las diferentes iteraciones.
- La construcción del código se llevará a cabo con Maven, por lo que se creará un proyecto principal, y luego tanto subproyectos maven como componentes sean necesarios. Por esta razón, se gestionarán adecuadamente todas las dependencias de los componentes internos y externos en el pom.xml. Se debe configurar la versión de java en el pom.xml para que no haya conflictos de versiones en la compilación.
- El código se respaldará en GitHub, siendo mi usuario Ismael.Caballero@uclm.es; el desarrollo se hará siguiendo los principios de GitFlow (https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), por lo que el agente, una vez conocido los requisitos funcionales o las historias de usuario, tiene que proponerme una distribución de ramas, que yo aprobaré. Por simplificar, se realizará un commit al final de cada iteración en la que se incluya un resumen de lo que el agente ha hecho en cada una de las iteraciones del Proceso Unificado de Desarrollo.
- Se tiene que hacer una gestión de versiones adecuada usando Semantic Versioning 2.0, siguiendo las reglas establecidas en https://semver.org/lang/es/ . La versión inicial de cualquier documento será la 1.0.0.
- Para gestionar mejor el conocimiento del desarrollo era preciso añadir a cada uno de los ficheros que se generasen en el proeycto una cabecera que indicase el nombre del fichero, la versión - expresada con Semantic versioning, el coordinador del proyecto (Ismael Caballero), el modelo de LLM utilizado, la fecha de creación o modificación del fichero y el listado de cambios realizados entre versiones. 
- Para gestionar la información de las clases con Javadoc se debería añadir toda la información necesaria. 
- El testing se harán con jUnit, y se gestionará adecuadamente las dependencias en el prompt. Se diseñarán y ejecutarán pruebas unitarias al final de cada iteración. Se requiere un grado de cubrimiento del 75%. Se gestionarán los informes con los plugins Maven de Jacoco y Surefire.
- El código debe estar factorizado de tal forma que se garantice que se cumplan los principios SOLID. 
- En la medida de los posible, se gestionarán todas las excepciones para un mejor control de la ejecución del código. 
- El Software se hará persistente con una base de datos MySQL que se ejecuta en el puerto 3306, y el root tiene como contraseña "password" 
- Al final de cada iteración, el agente informará de todo lo que ha hecho.


