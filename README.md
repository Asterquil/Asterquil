![Asterquil · Desarrollo Android](portada.svg)

# Asterquil

Desarrollo aplicaciones para Android en Kotlin y Flutter. Me interesa lo que ocurre cuando la pantalla deja de estar en primer plano. ¿Cómo sigue una transferencia si el usuario cambia de aplicación? ¿Cómo recupera su última canción al volver?

## Dos proyectos para explorar

| Proyecto | Qué resuelve | Dónde empezar |
| --- | --- | --- |
| [**Nexus Media**](https://github.com/Asterquil/Nexus-Media) | Recibe enlaces compartidos, permite elegir formato y gestiona transferencias en segundo plano. | [Trabajo en segundo plano](https://github.com/Asterquil/Nexus-Media/blob/main/app/src/main/java/media/nexus/android/Transfers.kt) · [Pruebas](https://github.com/Asterquil/Nexus-Media/tree/main/app/src/test/java/media/nexus/android) |
| [**Mi Música**](https://github.com/Asterquil/MiMusicaAndroid) | Reúne las canciones del dispositivo y guarda la posición de escucha entre sesiones. | [Interfaz en Dart](https://github.com/Asterquil/MiMusicaAndroid/blob/main/lib/main.dart) · [Integración con Android](https://github.com/Asterquil/MiMusicaAndroid/blob/main/android_custom/MainActivity.kt) |

## Cómo trabajo

En **Nexus Media** separé el análisis de enlaces de la ejecución de transferencias. Así puedo probar la selección de formatos sin depender de un servicio externo. El [informe de pruebas](https://github.com/Asterquil/Nexus-Media/blob/main/PRUEBAS.md) incluye qué se observó en emuladores y qué queda por comprobar en dispositivos físicos.

En **Mi Música** uso un canal entre Flutter y Android para consultar la biblioteca del sistema. La biblioteca local funciona sin configurar el catálogo en línea.
