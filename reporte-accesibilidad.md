# Reporte de accesibilidad al ejecutar la aplicación Test de Accesibilidad
## Reporte de accesibilidad HU07

Al ejecutar la aplicación **Test de Accesibilidad** sobre la HU07 Crear álbum, nos da diez sugerencias de accesibilidad las cuales se pueden evidenciar en la siguiente imagen: <br>

<img width="364" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/8868edc5-1f04-43be-a472-f7f282c4e577">
<br>

La primera, segunda y novena sugerencia son parecidas ya que el color blanco de primer plano (#FFFFFF) y el color azul de segundo plano (#11A1FF) dan un contraste de 2.78:1, la aplicación da como sugerencia tener un mínimo contraste de 3.00:1, por lo que se procede a poner el color de segundo plano en #006BD6, con lo cual obtenemos un contraste mayor a 3, como se puede apreciar a continuación: <br>

<img width="516" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/06bd4c06-2ad2-44d5-99db-8424b9624bfd">

<br>

Por otra parte, dado que los bordes de los text input no tienen buen contrate con el fondo, se opta por suprimirlos de la siguiente manera:
`app:boxStrokeWidth="0dp"
            app:boxStrokeWidthFocused="0dp"`


Al volver a ejecutar la aplicación que evalúa la accesibilidad, nos da los siguientes resultados:
<br>
<img width="361" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/47f88cb7-fb3c-4f33-a767-7c487f39b819">

### TalkBack
Al ejecutar la aplicación con el TalkBack habilitado, se detecta que cuando aparece un diálogo de error en la creación del menú, al este no tener botones, puede ser complejo detectar que se debe oprimir por fuera del diálogo para volver a la vista de crear álbum, por este motivo, se agrega un mensaje en el diálogo para efectuar la acción correspondiente:
<br>
<img width="297" alt="image" src="https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142551793/6473335c-9a30-484d-b013-5c33b4b69fe1">
<br><br>

## Mejora de accesibilidad HU16 - HU17
Mejora del contraste del fondo con respecto al color del texto
<br><br>
![mejoraContraste](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142934101/5541f86a-3f77-4f63-922b-3b12c20bac57)
<br><br>
![image](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142934101/c6741cd9-2dc9-4bba-b97c-a5e1e6547691)
<br><br>
Adición de descripciones a las imagenes manejadas
<br><br>
![descripcionImagen](https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/assets/142934101/e99ebc6d-6608-486d-a925-5543913f0820)


