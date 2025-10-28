Proyecto - Tercer Corte  
SpanishLicense
 
Gestión de Proyectos de Software 
 
Juan Pablo Benitez Bernal
 
Profesor: Hans Camilo Correa Castro
 
Actores: 
•	Estudiante
•	Profesor
•	Administrador

Contexto:  SpanishLicense buscan una app móvil que les permita conectar a Profesores nativos, con estudiantes que buscan aprender español de forma remota. 

Objetivo: Los estudiantes puedan practicar idiomas, aprender sobre otras culturas y tener una experiencia de conexión global, mediante clases pregrabadas, cuestionarios y exámenes, chat en tiempo real con profesores, opción de agendar (programar) clases y ver las clases mediante la misma aplicación.

Objetivos de éxito :
1.	Sistema de register con verificación de código 
2.	Sistema de loging con usuario y contraseña
3.	Conectar a los estudiantes con profesores nativos
4.	Mostrar diferentes culturas
5.	Espacio de clases pregrabadas con una ruta 
6.	Cuestionarios y exámenes dinámicos
7.	Chat en tiempo real entre estudiantes y profesores
8.	Sistema de calendario para ver las clases programadas
9.	Sistema de agendamiento de clases 
10.	Video llamadas 
Criterios de éxito: 

•	El sistema diferencia entre profesor y estudiante al hacer el loging
•	El estudiante puede ver en alta calidad las clases pregrabadas
•	El estudiante tiene una ruta de estudio
•	El estudiante puede ver sus tareas asignadas
•	El estudiante puede ver su progreso mediante una “barra de progreso”
•	El profesor puede ver el progreso de los estudiantes
•	El profesor puede ver lo exámenes/cuestionarios de sus estudiantes
•	El profesor puede asignar tareas
•	El profesor puede subir y editar su disponibilidad horaria 
•	El estudiante puede agendar clases de acuerdo a la disponibilidad de los profesores
•	En el calendario del profesor y del estudiante se muestra el espacio de hora(s) reservada(s) para la clase
•	No se pueden programar más de dos clases en la misma hora para el profesor o estudiante 
•	El chat debe ser en tiempo real con una demora menor de 2 segundos de tiempo de envio 

Historias de Usuario :


Título: Registro de nuevo estudiante en la app móvil
ID: HU-001 
Usuario: Estudiante
Historia:
El estudiante ingresa a la app móvil por primera vez, donde ingresa nombre, apellido, correo electrónico, contraseña, verifica contraseña, y código del producto.


Título: Ingreso de usuario en la app móvil
ID: HU-002
Usuarios: Estudiante, profesor o administrador
Historia: 
El usuario ingresa con sus credenciales, (Usuario y contraseña) e ingresa al sistema

Título: Ruta de aprendizaje
ID: HU-003
Usuarios: Estudiante
Historia: El estudiante ve su ruta de aprendizaje, junto a su progreso actual, donde puede seleccionar a que clase pregrabada asistir.

Título: Clases/quiz/cuestionario
ID: HU-004
Usuarios: Estudiante
Historia: El estudiante ve la clase pregrabada en alta calidad/ cuestionario u examen donde al acabar le aparece el resultado y errores

Título: calendario y Agendamiento de clases
ID: HU-005
Usuarios: Estudiante
Historia: El estudiante ingresa a calendario donde puede agendar clases de acuerdo con la disponibilidad de los profesores, y ver las clases programadas en el calendario




Título: Calendario de clases
ID: HU-006
Usuarios: Profesor
Historia: El profesor puede ver sus clases programadas y ajustar su disponibilidad horaria

Título: Chat en tiempo real
ID: Hu-007
Usuarios: Profesor, Estudiante, Administrador
Historia: Los usuarios puede enviar y recibir mensajes en tiempo real

Título: Video llamada
ID: Hu-008
Usuarios: Profesor, Estudiante
Historia: Los usuarios entran a la videollamada a la hora programada de la clase. (límite de 5 estudiantes por clase)

Título: Gestión de empresa
ID: Hu-009
Usuarios: Administrador
Historia: El administrador puede ver las clases programadas, entre profesores y alumnos 

Título: Progreso alumno
ID: Hu-010
Usuarios: Administrador, Profesor
Historia: El usuario puede ver el progreso y resultado del estudiante, además de poder ver, agregar y modificar las tareas

Título: Gestión de usuarios
ID: Hu-010
Usuarios: Administrador
Historia: El usuario puede agregar, editar o eliminar usuarios.

| ID      | Nombre                           | Tipo       | Prioridad | Actores                           | Entrada                                              | Salida                                                          | Relación                     | Descripción                                                                                                                              |
|---------|----------------------------------|------------|-----------|-----------------------------------|------------------------------------------------------|-----------------------------------------------------------------|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| RF-001  | Registro de clases en la app móvil | Funcional  | Alta      | Administrador                     | Videos, cuestionarios y exámenes                     | Registro en la DB, confirmación de subida                       | HU-003, HU-004              | El sistema debe permitir al administrador subir clases, cuestionarios y exámenes, además de permitirle organizarlos en la ruta de estudio. |
| RF-002  | Disponibilidad de clases         | Funcional  | Alta      | Profesor                          | Día y horas de disponibilidad                        | Registro en la DB y mensaje de confirmación                     | HU-005, HU-006, HU-009      | El sistema debe permitir al profesor ingresar y editar su disponibilidad horaria para dar las clases.                                   |
| RF-003  | Agendamiento de clases           | Funcional  | Alta      | Estudiantes                       | Selección de horario de acuerdo a disponibilidad del profesor | Registro en la DB, notificación al profesor, y mensaje de confirmación | HU-005, HU-006, HU-009      | El sistema debe permitir al estudiante agendar una clase de acuerdo a la disponibilidad horaria de los profesores, respetando la restricción de no superposición. |
| RF-004  | Clases en vivo                   | Funcional  | Media     | Estudiante, Profesor              | Ingreso a la sala de videollamada                    | Conexión de audio/video y control de participantes (máx. 5 estudiantes) | HU-005, HU-006, HU-008      | Los usuarios deben poder ingresar a la sala de videollamada a la hora programada para tener la clase.                                   |
| RF-005  | Chat en tiempo real              | Funcional  | Media     | Estudiante, Profesor, Administrador | Mensaje de texto                                     | Visualización instantánea del mensaje, y notificación de mensaje nuevo | HU-007                      | Los usuarios pueden intercambiar mensajes en tiempo real con una demora de envío menor a 2 segundos.                                   |
| RF-006  | Gestión de usuarios              | Funcional  | Alta      | Administrador                     | Nombre, Rol, Email, Contraseña (y otros datos de perfil) | Registro/Actualización/Eliminación en la DB, mensaje de confirmación | HU-011 (Corregida)          | El administrador puede agregar, editar o eliminar cuentas de usuario (Estudiante, Profesor, Administrador) y asignar roles.             |
| RF-007  | Visualización de Progreso        | Funcional  | Alta      | Estudiante, Profesor, Administrador | N/A                                                  | Barra de progreso, resultados de exámenes/cuestionarios, lista de tareas | HU-003, HU-010              | El sistema debe mostrar el progreso del estudiante (barra, puntajes, tareas asignadas/completadas) al estudiante, profesor y administrador (con distinto nivel de detalle). |


| ID      | Nombre                           | Prioridad | Descripción                                                                                                                               | Relación con Criterios/HU                                                         |
|---------|----------------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| RNF-001 | Tiempo de Respuesta del Chat     | Alta      | El tiempo de demora para el envío y visualización de un mensaje en el chat debe ser menor a 2 segundos.                                   | Criterio: "El chat debe ser en tiempo real..."                                  |
| RNF-002 | Latencia de Videollamada         | Media     | La latencia de la videollamada para las clases en vivo no debe exceder los 200 ms para garantizar una conversación fluida.                | HU-008                                                                          |
| RNF-003 | Carga de Contenido               | Media     | Las clases pregrabadas, cuestionarios y rutas de estudio deben cargarse en un tiempo máximo de 3 segundos bajo condiciones de red estándar. | HU-003, HU-004                                                                  |
| RNF-004 | Verificación de Código de Registro | Alta      | El sistema debe implementar un mecanismo seguro (e.g., código enviado por email) para la verificación del usuario durante el registro.     | Objetivo de Éxito #1                                                            |
| RNF-005 | Diferenciación y Permisos de Rol | Alta      | El sistema debe garantizar que las funcionalidades y la información solo sean accesibles por el rol correspondiente (Estudiante, Profesor, Administrador), validando la diferencia tras el login. | Criterio: "El sistema diferencia entre profesor y estudiante al hacer el loging" |
| RNF-006 | Protección de Datos Personales   | Media     | Todos los datos personales y credenciales de acceso deben ser almacenados utilizando técnicas de cifrado estándar de la industria.         | HU-001, HU-002                                                                  |
| RNF-007 | Compatibilidad Móvil             | Alta      | La aplicación debe ser compatible con las últimas 3 versiones principales de los sistemas operativos iOS y Android.                        | Contexto: "app móvil"                                                           |
| RNF-008 | Escalabilidad de Usuarios        | Media     | El sistema debe poder soportar hasta 1000 usuarios activos simultáneamente sin degradación significativa del rendimiento (latencia RNF-001 y RNF-003). | Crecimiento del negocio                                                         |
| RNF-009 | Calidad de Streaming             | Alta      | El reproductor de las clases pregrabadas debe soportar reproducción en Alta Calidad (HD) y adaptarse dinámicamente a la velocidad de conexión del estudiante. | Criterio: "El estudiante puede ver en alta calidad las clases pregrabadas"     |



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

##  Restricciones (Constraints)

Las restricciones son limitaciones que impactan el desarrollo y diseño del sistema.

### Tecnología y Entorno (RNF-007)
- La aplicación debe ser multiplataforma (iOS y Android), limitando la elección de tecnologías a aquellas que permitan un desarrollo eficiente en ambos sistemas operativos (e.g., React Native o Flutter).

### Calidad de Servicio (RNF-001)
- El chat en tiempo real debe mantener una latencia de envío de mensajes menor a 2 segundos.

### Funcionalidad (Criterio de Éxito)
- El sistema de agendamiento debe asegurar que no se puedan programar más de dos clases en la misma hora para un profesor o estudiante.

### Operacionales (Límite de Clase)
- El límite de participantes en una videollamada de clase debe ser de máximo 5 estudiantes por profesor.


# ⚠️ Riesgos (Risks)
Los riesgos son eventos o condiciones que podrían afectar negativamente el éxito del proyecto.

## 🛡️ Riesgos de Seguridad

| Riesgo | Impacto | Mitigación Propuesta |
|--------|---------|---------------------|
| **Vulnerabilidad y Fugas de Datos (RNF-006)**: Exposición de datos personales o credenciales de estudiantes y profesores. | **Alto**. Pérdida de confianza, sanciones legales (si aplica), interrupción del servicio. | Implementar cifrado de datos tanto en tránsito (SSL/TLS) como en reposo (DB). Revisión de seguridad y pruebas de penetración. |
| **Suplantación de Identidad (RNF-005)**: Agentes maliciosos que se hacen pasar por Estudiantes o Profesores. | **Alto**. Acceso no autorizado a clases, información o funcionalidades de gestión. | Reforzar el sistema de autenticación (login) y el proceso de verificación de registro (código). Implementar validación de roles en cada solicitud al servidor. |

## 📉 Riesgos Técnicos y de Rendimiento

| Riesgo | Impacto | Mitigación Propuesta |
|--------|---------|---------------------|
| **Fallo en la Conexión en Tiempo Real (RNF-001, RNF-002)**: El chat y/o las videollamadas no cumplen con los requisitos de baja latencia. | **Crítico**. Falla en el objetivo principal de la aplicación (clases interactivas y comunicación fluida). | Uso de tecnologías especializadas para tiempo real (WebSockets, WebRTC) y pruebas de carga rigurosas antes del lanzamiento. |
| **Problemas de Escalabilidad (RNF-008)**: El servidor colapsa o se degrada significativamente ante un alto número de usuarios concurrentes. | **Alto**. Interrupción del servicio, mala experiencia de usuario generalizada. | Diseño de una arquitectura en la nube escalable y elástica (auto-escalamiento) y optimización de consultas a la base de datos. |

# 💻 Arquitectura y Diseño

## 🌐 Modelo de Aplicación: Cliente-Servidor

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

## 🚧 Restricciones (Constraints)

Las restricciones son limitaciones que impactan el desarrollo y diseño del sistema.

### Tecnología y Entorno (RNF-007)
- La aplicación debe ser multiplataforma (iOS y Android), limitando la elección de tecnologías a aquellas que permitan un desarrollo eficiente en ambos sistemas operativos (e.g., React Native o Flutter).

### Calidad de Servicio (RNF-001)
- El chat en tiempo real debe mantener una latencia de envío de mensajes menor a 2 segundos.

### Funcionalidad (Criterio de Éxito)
- El sistema de agendamiento debe asegurar que no se puedan programar más de dos clases en la misma hora para un profesor o estudiante.

### Operacionales (Límite de Clase)
- El límite de participantes en una videollamada de clase debe ser de máximo 5 estudiantes por profesor.