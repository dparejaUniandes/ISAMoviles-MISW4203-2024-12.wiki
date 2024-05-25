# Implementación de Corrutinas.

Se ha realizado implementación de Corrutinas para las historias:
* HU06 - Consultar la información detallada de coleccionista
* HU07 - Crear un álbum
* HU08 - Asociar tracks con un álbum
* HU16 - Listar canciones
* HU17 - Detalle de canción

Las corrutinas han sido utilizadas para las invocaciones de los servicios que permiten la comunicación con el backend, para esto, se han hecho las solicitudes a través de Retrofit, en donde se han eliminado los callback para que se puede hacer una ejecución secuencial, esto permite que en los brokers, service y repository se puede definir las funciones con la palabra **suspend** la cual permite esperar hasta que una corrutina finalice y retornar el resultado.

Por otra parte, en los view models, que es desde donde se origina la ejecución de las corrutinas, se ha definido un scope a nivel del ViewModel a través de viewModelScope y se utiliza un **Dispatcher de tipo IO** con el fin de no bloquear las tareas del hilo principal cuando se hacen peticiones al backend.

Con lo anterior, si se desea llamar a un servicio del backend y este dura mucho tiempo, por ejemplo, que existan miles de álbumes y tarde su consulta, al ejecutarse en una corrutina con dispatcher IO, el hilo principal no se bloqueará ya que la tarea es responsabilidad de la corrutina. Con esto se evita los **ANRs** relacionados a la invocación de servicios de backend, ya que el hilo principal no va a estar mucho tiempo ocupado por estar realizando invocaciones al backend y el sistema operativo no solicitará cerrar la aplicación.

### Ejemplo de corrutina en view model del detalle de artista (De este estilo se hicieron para las otras HU)
<img width="790" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/c3c91678-1a89-42ab-acae-d40a62ba2401">
