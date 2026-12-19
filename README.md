# VIJIAN FITNESS — Android (GitHub build)

Aplicación Android en Kotlin + Jetpack Compose. Se ha reconstruido una base autocontenida porque el paquete anterior incluía imports de pantallas/ViewModels que no estaban presentes. Se conservan los recursos de audio, iconos y animaciones del paquete de trabajo.

## Funciones incluidas

- Configuración inicial: horario ocupado y objetivo principal.
- Rutinas de movilidad facial, ejercicio físico general, calentamiento vocal y bienestar.
- Temporizador por ejercicio, avance entre ejercicios, reproducción de sonidos OGG y animaciones Lottie.
- Agenda: guardar horas ocupadas y configurar un recordatorio diario mediante AlarmManager.
- Notificación de recordatorio y reprogramación tras reiniciar el dispositivo (si Android conserva el permiso de alarmas exactas).
- Registro local del número de rutinas completadas.
- Preferencias y datos guardados localmente.

## Crear el APK desde GitHub (sin Android Studio)

1. Crea un repositorio nuevo en GitHub.
2. Descomprime este paquete y sube **el contenido** de esta carpeta a la raíz del repositorio (no subas la carpeta exterior como un nivel adicional).
3. En GitHub, abre **Actions** y ejecuta **Build VIJIAN FITNESS APK** con `Run workflow`, o haz push a `main`/`master`.
4. Cuando termine, abre la ejecución y descarga el artefacto `VIJIAN-FITNESS-debug-apk`.
5. Descomprime el artefacto y transfiere el APK a tu Android para instalarlo. Puede que debas permitir la instalación desde esa fuente.

El workflow usa JDK 17 y Gradle 8.9. No requiere Android Studio en tu PC.

## Limitaciones honestas de esta versión

- Esta es una base funcional inicial, no una aplicación comercial certificada.
- El GPS/seguimiento deportivo en segundo plano no está implementado en esta versión; no se debe presentar como rastreador de actividad en segundo plano.
- Las alarmas exactas dependen del permiso especial de Android y de las restricciones del fabricante. La notificación también depende del permiso de notificaciones.
- Los ejercicios son temporizadores e instrucciones generales; no sustituyen asesoramiento médico ni un programa profesional individualizado.
- Los sonidos y animaciones se reutilizan como recursos ilustrativos; no todos son una representación específica del movimiento descrito.
- La compilación debe confirmarse en GitHub Actions. Este entorno no dispone de Android SDK/Gradle para ejecutar una compilación local ni probar el APK en un dispositivo.

## Datos y privacidad

La configuración y el contador se guardan localmente mediante SharedPreferences. Esta versión no requiere cuenta ni transmite esos datos a un servidor.

## Publicación

El workflow genera un APK **debug**. Para distribuir una versión release firmada se debe crear un keystore propio y mantenerlo como secreto seguro; nunca se debe subir al repositorio.
