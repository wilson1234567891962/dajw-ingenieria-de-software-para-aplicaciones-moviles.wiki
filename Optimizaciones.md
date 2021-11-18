**Application Not Responding Errors (ANRs)**

* Implementacion de un Thread para que no se bloque la aplicacion 

![](https://user-images.githubusercontent.com/33532595/142302414-f25e308f-ba89-40ea-b017-2f7544d7816f.JPG)


* Ahora se implementalas interfaces y metodos correespondientes 


![Captura](https://user-images.githubusercontent.com/33532595/142323851-8cda0812-49b0-4ad7-8589-19d542d679ab.JPG)

![Captura](https://user-images.githubusercontent.com/33532595/142325337-3fa55716-970b-4c32-85ba-12d2bf929477.JPG)


**Consumo de memoria de la app**

* Eliminacion de codigo que no se estaba utilizando 

![Captura](https://user-images.githubusercontent.com/33532595/142331437-b85a0e53-dac9-4723-8638-ed5ac9b73784.JPG)

* Implementacion de livedata para los objetos para el tema de la cache 

Codigo de **AndroidViewModel**

![Captura](https://user-images.githubusercontent.com/33532595/142332172-5417e9dc-a709-4bdc-bf8c-d82ec96a3c77.JPG)

 Unicamente se llama una vez el servicio 

![Captura](https://user-images.githubusercontent.com/33532595/142332731-0b9f44b0-a575-4d76-8059-3ac3ae1b96cc.JPG)

* Ejecucion del comando **gradlew lint**

![Captura](https://user-images.githubusercontent.com/33532595/142333186-58ceece5-26d6-4188-bfb3-1e1c1bbff212.JPG)

Correciones de lint

Ejemplo 

WARNING:: Please remove usages of `jcenter()` Maven repository from your build scripts and migrate your build to other Maven repositories.
This repository is deprecated and it will be shut down in the future.
See http://developer.android.com/r/tools/jcenter-end-of-service for more information.
Currently detected usages in: root project 'My Application', project ':app', project ':core', ...

![Captura](https://user-images.githubusercontent.com/33532595/142333351-35709482-e3b2-4da7-99aa-c92d2218252d.JPG)

* Eliminar variables que no se estaban usando
 
Antes de la mejora

![Captura](https://user-images.githubusercontent.com/33532595/142334872-444563d8-eb0a-46ac-8ae2-f41d6ea77bf8.JPG)

Despues de la mejora 

![Captura](https://user-images.githubusercontent.com/33532595/142335577-43093b24-9897-4603-b6c1-2baca9f81463.JPG)
### 

* attached del RecyclerView de manera correcta antes del thread

Error del  mensaje 

![Captura](https://user-images.githubusercontent.com/33532595/142335917-9e49dff4-258b-483a-855d-23ed89c625ed.JPG)

Despues

![Captura](https://user-images.githubusercontent.com/33532595/142336251-d82ca326-8413-45d3-a470-83b244da168d.JPG)








