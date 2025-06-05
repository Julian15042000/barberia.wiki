# Preguntas Frecuentes (FAQ)

### ¿Dónde se guardan las citas que agendo en la app?

Actualmente, la función de reserva **solo muestra un mensaje de éxito** pero **no almacena la cita de forma persistente**. Para implementar almacenamiento real, debes modificar el código y conectar una base de datos local (Room, SQLite) o un backend.

### ¿Cómo puedo agregar un nuevo servicio?

Debes modificar el arreglo de servicios en `BookAppointmentActivity.kt` y, si lo deseas, actualizar la lógica de `ServicesActivity.kt` para mostrar los servicios nuevos.

### ¿Puedo cambiar los colores o textos de la app?

Sí, edita los archivos `colors.xml` para colores y `strings.xml` para textos en `res/values`.

### ¿Dónde puedo ver la documentación del código?

Consulta la sección [Documentación de Código](Documentacion-de-Codigo) en esta Wiki.

### ¿Puedo contribuir con nuevas funcionalidades?

¡Por supuesto! Consulta la sección [Cómo Contribuir](Contribuir) para más información.
