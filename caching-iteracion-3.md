# Caching
Se ha implementado una estrategia de caching para la siguiente historia de usuario
* HU16 - Listar canciones
* HU17 - Consultar la información detallada de una canción

Se ha optado por implementar la estructura **LruCache**, esto se fundamenta en que los usuarios por lo general ven la información de sus artistas preferidos, lo cual le permite a esta estructura identificar con rapidez los elementos que más recientemente se han usado, y los que tiempo han pasado sin ser utilizados.

Para esto se crea la clase CacheManager y en el repositorio que permite invocar el servicio que trae el detalle de artistas, se implementa la lógica para detectar si existe información en caché y retornarla, como se puede apreciar a continuación.

*Implementación clase CacheManager*
![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142934101/b6518a87-1a83-4635-aa3b-c71a9c774f1d)

*Modificación del repositorio*

<img width="1446" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/834bc213-4591-4837-8e4d-21505c05846f">
