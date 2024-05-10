# Caching
Se ha implementado una estrategia de caching para la siguiente historia de usuario
* HU04 - Consultar la información detallada de un artista

Se ha optado por implementar la estructura **LruCache**, esto se fundamenta en que los usuarios por lo general ven la información de sus artistas preferidos, lo cual le permite a esta estructura identificar con rapidez los elementos que más recientemente se han usado, y los que tiempo han pasado sin ser utilizados.

Para esto se crea la clase CacheManager y en el repositorio que permite invocar el servicio que trae el detalle de artistas, se implementa la lógica para detectar si existe información en caché y retornarla, como se puede apreciar a continuación.

*Implementación clase CacheManager*

<img width="1472" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/5b9fbcc4-43f1-4c41-b9f3-89a7ba6fdfa4">

*Modificación del repositorio*

<img width="1058" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/3c218985-66ae-4843-982c-687f9df045ad">
