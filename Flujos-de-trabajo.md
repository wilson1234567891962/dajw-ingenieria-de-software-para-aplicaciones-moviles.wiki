
### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
| MISW4201-202114-Grupo03  |https://github.com/wilson1234567891962/dajw-ingenieria-de-software-para-aplicaciones-moviles  |Repositorio para el proyecto del grupo 3 |

  
### Ramas

|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release/sprint-x   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features/huxxx_nombre_hu   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

![GitFlow](https://github.com/ivanbrij/imagenes/blob/master/Gitflow.png)
  
### Acuerdos
|Acción|	Quién|	Cuándo|	Dónde|
|------|-----|-------|-------|
|Crear rama| Persona encargada de la historia de usuario|Al momento de iniciar la historia de usuario | Repositorio local y remoto |
|Pull request| Persona encargada de la historia de usuario|Al finalizar la historia de usuario|Repositorio remoto|
|Revisar pull request| Reviewer de la historia de usuario| Maximo un dia después de creado el pull request| Repositorio remoto|
|Merge pull request to develop| Reviewer de la historia de usuario | Luego de aceptar la revisión |Repositorio remoto|
|Merge develop to release| Uno de los integrantes | Al terminar todas las historias de usuario asignadas a la semana se crea el release commit en develop | Repositorio remoto | 
|Merge release to main| Uno de los integrantes | Al realizar todas las verificaciones en la rama release el pipeline hace merge a master | Repositorio remoto |