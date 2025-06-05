# Estructura del Proyecto

El proyecto sigue la estructura estándar de aplicaciones Android desarrolladas en Kotlin. A continuación, se detallan los archivos y carpetas principales:

```
Barberia/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/barberia/barberia/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   ├── BookAppointmentActivity.kt
│   │   │   │   ├── ServicesActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_main.xml
│   │   │   │   │   ├── activity_book_appintment.xml
│   │   │   │   │   ├── activity_services.xml
│   │   │   │   ├── values/
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   ├── dimens.xml
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── styles.xml
│   │   │   ├── AndroidManifest.xml
│   ├── build.gradle.kts
```

## Principales componentes

- **MainActivity.kt**: Pantalla principal del menú.
- **BookAppointmentActivity.kt**: Permite agendar una cita.
- **ServicesActivity.kt**: Muestra los servicios ofrecidos.
- **Layouts XML**: Definen la interfaz gráfica.
- **Values XML**: Definen colores, dimensiones, textos y estilos.
- **AndroidManifest.xml**: Configura los componentes principales de la app.