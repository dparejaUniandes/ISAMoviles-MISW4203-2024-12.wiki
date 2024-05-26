En esta entrada de la wiki, se detalla el proceso de realizar pruebas de reconocimiento en la aplicación `com.example.vinyls_jetpack_application` utilizando la herramienta Monkey de ADB (Android Debug Bridge). El objetivo es generar eventos aleatorios en la aplicación para identificar posibles errores y problemas de estabilidad.

# Configuración
1. Se verificó que el dispositivo Android estuviera conectado correctamente al ejecutar el comando `adb devices`.
1. Se habilitó el permiso de instalación desde fuentes desconocidas en el dispositivo Redmi 12 con Xiaomi HyperOS 1.0.4.0.
1. Se generó el APK de la aplicación utilizando Android Studio y se instaló en el dispositivo Android mediante el comando `adb install app-debug.apk`.

![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/6401129/379cb460-6588-4708-ade1-193580bd8916)

Imagen 1. Captura app instalada.

# Ejecución de Monkey
Se ejecutó el siguiente comando de Monkey para realizar las pruebas de reconocimiento:
`adb shell monkey -p com.example.vinyls_jetpack_application --pct-syskeys 0 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-appswitch 0 --pct-flip 0 --pct-anyevent 0 -v 1000 > monkey_log.txt`.

## Desglose de las banderas utilizadas
* `--pct-syskeys 0`: Establece el porcentaje de eventos de teclas del sistema en 0%, evitando que Monkey presione teclas como Home, Back, Volume Up/Down, etc.
* `--pct-motion 0`: Establece el porcentaje de eventos de movimiento (como desplazamientos) en 0%.
* `--pct-trackball 0`: Establece el porcentaje de eventos de trackball en 0%.
* `--pct-nav 0`: Establece el porcentaje de eventos de navegación (como el uso del D-pad) en 0%.
* `--pct-majornav 0`: Establece el porcentaje de eventos de navegación principales (como el botón de menú) en 0%.
* `--pct-appswitch 0`: Establece el porcentaje de eventos de cambio de aplicación en 0%, evitando que Monkey cambie a otras aplicaciones.
* `--pct-flip 0`: Establece el porcentaje de eventos de volteo de pantalla en 0%.
* `--pct-anyevent 0`: Establece el porcentaje de otros tipos de eventos en 0%.
* `-v 1000`: Especifica la cantidad de eventos aleatorios a generar.
* `> monkey_log.txt`: Redirige la salida del comando Monkey al archivo monkey_log.txt para su posterior análisis.

Al establecer estos porcentajes en 0%, estamos limitando a Monkey a generar solo eventos de clic y toques dentro de tu aplicación, evitando que interactúe con elementos del sistema o cambie a otras aplicaciones.

# Análisis de resultados
## Primer round: 1K Eventos
![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/6401129/adabc179-51df-4bc0-86fa-7d2df0e3a7e1)

Imagen 2. Monkey con 327 eventos -  Fallo.

Durante la ejecución de Monkey, se generaron 327 eventos antes de que la aplicación se bloqueara. El mensaje de error indica que se produjo una excepción IllegalArgumentException al intentar realizar una acción de navegación desde el fragmento CollectorFragment al fragmento TrackDetailFragment utilizando el ID de acción action_trackFragment_to_trackDetailFragment.

## Segundo round: 1K Eventos
![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/6401129/03a3be5f-5e1b-47bd-8e58-833f5fab018b)

Imagen 3. Monkey satisfactorio.

## Tercer round: 2K Eventos
Para esta ronda se incremento la cantidad de enventos y el tiempo entre ellos, utilizando la bandera: `--throttle 500`. El introducir este retraso hizo que el test se demorar pero puede ser útil para simular un uso más realista de la aplicación y dar tiempo suficiente para que la interfaz de usuario responda.
`Commando: adb shell monkey -p com.example.vinyls_jetpack_application --pct-syskeys 0 --pct-motion 0 --pct-trackball 0 --pct-nav 0 --pct-majornav 0 --pct-appswitch 0 --pct-flip 0 --pct-anyevent 0 --throttle 500 -v 1000 > monkey_log.txt`

![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/6401129/e422003a-99b5-48f9-8846-0d9e4d72d596)

Imagen 4. Monkey con throttle.

Durante la ejecución de Monkey, se generaron 1437 eventos antes de que la aplicación se bloqueara. El mensaje de error indica que se produjo una excepción IllegalArgumentException al intentar realizar una acción de navegación desde el fragmento AlbumDetailFragment al mismo fragmento AlbumDetailFragment utilizando el ID de acción action_albumFragment_to_albumDetailFragment.

# Conclusión
Las pruebas de reconocimiento con Monkey son una herramienta útil para identificar errores y problemas de estabilidad en aplicaciones Android. En este caso, se detectó dos problemas de navegación que provocó el bloqueo de la aplicación, los dos al ir al detalle de recursos diferentes.