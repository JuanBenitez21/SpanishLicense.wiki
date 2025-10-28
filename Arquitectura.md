


# Arquitectura y Diseño

## Modelo de Aplicación: Cliente-Servidor

El proyecto SpanishLicense operará bajo un Modelo Cliente-Servidor dado que es una aplicación móvil que requiere manejar grandes volúmenes de datos, sincronización y procesos en tiempo real.

### Cliente
- **Plataforma**: La aplicación móvil (para iOS y Android) que usarán Estudiantes, Profesores y Administradores.
- **Función**: Solicitar servicios (registro, login, agendamiento), mostrar la interfaz, reproducir videos, y enviar/recibir mensajes de chat/video.

### Servidor
- **Infraestructura**: Un servidor central de SpanishLicense (en la nube) donde se alojarán todos los datos y la lógica de negocio.
- **Función**: Gestionar la autenticación (login/register), almacenar clases pregrabadas, administrar horarios de disponibilidad, procesar el progreso de los estudiantes y facilitar la comunicación en tiempo real (chat y videollamadas).

### Comunicación
La comunicación se realizará a través de la red (Internet) para:
- Servicios de autenticación y autorización
- Sincronización de contenido (ruta de estudio, clases pregrabadas)
- Procesamiento de datos (registro de calificaciones y progreso)
- Conexión en tiempo real para chat y videollamadas