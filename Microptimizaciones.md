Se realizaron aproximadamente 80 microptimizaciones y correciones de lintr de diferentes tipos a lo largo del proyecto:

* Android Lint: Compliance
* Android Lint: Correctness
* Android Lint: Performance
* Android Lind: Usability
* Gradle
* Groovy
* Java
* Kotlin
* Proofreading


Algunos ejemplos de estas mejoras incluyen los siguientes elementos:

* Adición del plugin `kotlin-kapt` para la invocación de los data binder.
* Se removieron todos los componentes de los comentarios ya que no se estaban utilizando en el código
* Se eliminaron constructores innecesarios 
* Se eliminaron todas las dependencias que no se estaban utilizando
* Se definieron nuevos tipos de parámetros
* Se añadieron en los `values` todas las cadenas de caracteres que se encontraban explicitas en el código
* Se realizaron refactorizaciones en el código de los `Adapter` y en algunos `Fragments`
* Evitar el repintado de pixeles en los layouts de `Album Fragment` y `Artist Fragment`

Si desea visualizar todos los cambios efectuados puede dirigirse al siguiente Pull Request:
* https://github.com/dparejaUniandes/ISAMoviles-MISW4203-2024-12/pull/43



