# Presentación escrita de TaskFlow

## 1. Proyecto
- Repositorio: https://github.com/NathalyLucas11/taskflow
- APK: Generado en `build/app/outputs/flutter-apk/app-release.apk` 
- Problema que resuelve: Permite organizar y consultar tareas desde el móvil con sincronización de datos y manejo de estados de carga y error. Centraliza las operaciones principales en una interfaz clara para evitar perder el seguimiento de pendientes.
- Usuario objetivo: Estudiantes o usuarios que necesitan gestionar tareas diarias de forma rápida desde un dispositivo Android.
- Historial: el repositorio muestra al menos 16 commits del curso.

## 2. Resultado de la aplicación
![Listado remoto de tareas](capturas/01-lista.jpeg)
Se muestra el listado de tareas obtenido desde la fuente de datos con sus estados principales visibles en pantalla.

![Detalle de una tarea](capturas/02-detalle.jpeg)
Al seleccionar una tarea del listado, se abre su vista de detalle con la información completa del ítem.

![Formulario y validación](capturas/03-formulario.jpeg)
Se abre el formulario de tareas y se comprueba la validación de datos antes de enviar o guardar los cambios.

![Error recuperable y Reintentar](capturas/04-error.jpeg)
Ante un fallo de conexión o servicio, se muestra un mensaje de error claro y la opción de reintentar para recuperar el contenido.

## 3. Cómo funciona
- Arquitectura: View → ViewModel → Repository → TaskApiService → API.
- API y endpoint utilizado: [Escribe aquí la URL base y los métodos usados, por ejemplo: GET /tasks, POST /tasks, etc., según tu servicio].
- Flujo comprobado: Carga del listado de tareas, apertura del detalle de una tarea, uso del formulario y prueba de recuperación tras un error.
- Pruebas: `flutter analyze` y `flutter test` ejecutados en el proyecto [indica aquí el resultado exacto que te arrojó la terminal].
- Limitación conocida: [Indica aquí si el API es simulado/de prueba, no persiste cambios en servidor o requiere conexión activa].