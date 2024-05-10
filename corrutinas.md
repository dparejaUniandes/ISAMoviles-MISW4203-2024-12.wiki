# Implementación de Corrutinas.

Se ha realizado implementación de Corrutinas para las historias:
* HU01 - Consultar catálogo de álbumes
* HU02 - Consular la información detallada de un álbum
* HU03 - Consultar el listado de artistas
* HU04 - Consultar la información detallada de un artista
* HU05 - Consultar listado de coleccionistas

Las corrutinas han sido utilizadas para las invocaciones de los servicios que permiten la comunicación con el backend, para esto, se han hecho las solicitudes a través de Retrofit, en donde se han eliminado los callback para que se puede hacer una ejecución secuencial, esto permite que en los brokers, service y repository se puede definir las funciones con la palabra **suspend** la cual permite esperar hasta que una corrutina finalice y retornar el resultado.

Por otra parte, en los view models, que es desde donde se origina la ejecución de las corrutinas, se ha definido un scope a nivel del ViewModel a través de viewModelScope y se utiliza un Dispatcher de tipo IO con el fin de no bloquear las tareas del hilo principal cuando se hacen peticiones al backend.

### Ejemplo de corrutina en view model del detalle de artista (De este estilo se hicieron para las otras HU)
<img width="735" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/0c8537c9-66a1-49d4-9761-cf0549ec2a2a">