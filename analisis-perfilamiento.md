### Perfilamiento antes de las optimizaciones

La aplicación actualmente cuenta con 6 álbumes creados, 4 artistas y 3 coleccionistas.

Al iniciar la aplicación, se muestra el fragmento de álbumes con los 6 álbumes, al inicio se muestra el siguiente consumo de Memoria y CPU:
<br> **Memoria** <br>
<img width="585" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/a9db6ede-7dd0-49ee-a7d4-f7c33744b0a6">
<br> **CPU** <br>
<img width="875" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/1e48d2d7-089a-45c3-9660-dd18c711ead2">


Cuando la aplicación se abre y no se utiliza, se puede apreciar el siguiente consumo de memoria y CPU
<br> **Memoria** <br>
<img width="851" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/a1378cb0-be86-4353-991c-886668dce132">
<br> **CPU** <br>
<img width="590" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/c979ef62-e217-4e8f-99e9-9cf342823ec9">


Al hacer clic sobre el detalle de un álbum, se muestra el consumo de memoria y CPU, en donde se puede apreciar que aumenta levemente el uso de memoria, pero lo que pesa la aplicación sube a más de 55 MB:
<br> **Memoria** <br>
<img width="998" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/799674eb-8167-4f16-9f8c-9e6fbccd127c">
<br> **CPU** <br>
<img width="646" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/60a0a2d1-84b0-41cd-911c-0efcc0c0f250">

Al seleccionar el fragmento de artistas, vemos el consumo de memoria y CPU, el nuevo peso de la aplicación, acá sube levemente el consumo de memoria, pero ya supera los 59 MB de peso:
<br> **Memoria** <br>
<img width="923" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/1c662897-55b6-44d0-84d1-2dffea786be4">
<br> **CPU** <br>
<img width="661" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/82a05d00-9a50-472e-b03d-be68c9f3f7f7">


En el detalle de un artista, podemos apreciar que el consumo de recursos no aumenta significativamente
<br> **Memoria** <br>
<img width="858" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/b397d283-5bf3-4bf8-be7e-855700cdffec">
<br> **CPU** <br>
<img width="655" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/4af7ed3c-4c89-454b-8385-45b3be64d55b">


Si desde un detalle de artista vamos al detalle de un álbum, podemos apreciar el nuevo consumo de memoria y CPU, se hace más evidente el aumento
<br> **Memoria** <br>
<img width="989" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/f5de2e86-4df9-40a3-a809-bb784e759c91">
<br> **CPU** <br>
<img width="645" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/d4e52698-6abd-4e5b-bcb2-98045568ac3d">


Por último, vemos que al presionar sobre el listado de coleccionistas, hay un mayor aumento, pero esto se debe a que hasta este momento el garbage collector no se ejecutó y ya habían recursos consumidos:
<br> **Memoria** <br>
<img width="965" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/73ac3516-521b-422a-928e-e8aa914ce54b">
<br> **CPU** <br>
<img width="644" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/09a633b3-88a4-42dd-b16e-32a4d92c192a">





