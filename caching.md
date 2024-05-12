# Caching
Se ha implementado una estrategia de caching para la siguiente historia de usuario
* HU04 - Consultar la información detallada de un artista

Se ha optado por implementar la estructura **LruCache**, esto se fundamenta en que los usuarios por lo general ven la información de sus artistas preferidos, lo cual le permite a esta estructura identificar con rapidez los elementos que más recientemente se han usado, y los que tiempo han pasado sin ser utilizados.

Para esto se crea la clase CacheManager y en el repositorio que permite invocar el servicio que trae el detalle de artistas, se implementa la lógica para detectar si existe información en caché y retornarla, como se puede apreciar a continuación.

*Implementación clase CacheManager*

<img width="1473" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/fbbccc13-4336-47e5-a410-5fb625a708d7">

*Modificación del repositorio*

<img width="1446" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/834bc213-4591-4837-8e4d-21505c05846f">

# Caching Image
Se ha implementado una estrategia de caching de imagenes pra para las siguientes historias de usuario
* HU01 - Listar álbumes
![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142934101/39bcf4fb-98d9-457c-b5f0-2a2902178afc)

* HU03 - Listar artitas
![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142934101/bdc50b35-65cb-43f7-932a-c4142039a14d)

