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

Requerimientos: 
Funcionales: 
ID 	RF-001 
Nombre 	Registro de clases en la app móvil
Tipo 	Funcional  
Prioridad 	Alta 
Actores 	Administrador
Entrada 	Videos, cuestionarios y examenes
Salida 	Registro en la DB, confirmación de subida
Relación 	HU-003, HU-004
Descripción 	El sistema debe permitir al administrador el subir clases, cuestionarios y examnes, además de permitirle organizarlo en la ruta de estudio 


ID: Rf-002
Nombre: Disponibilidad de clases
Tipo: Funcional
Prioridad: Alta
Actores: Profesor
Entrada: Dia y horas de disponibilidad
Salida: Registro en la DB y mensaje de confirmación
Relación: HU-005, HU-006, HU-009
Descripción: El sistema debe permitir al usuario ingresar su disponibilidad horaria para dar las clases

ID: Rf-003
Nombre: Agendamiento de clases
Tipo: Funcional
Prioridad: Alta
Actores: Estudiantes
Entrada: Selección de horario de acuerdo a disponibilidad
Salida: Registro en la DB y mensaje de confirmación 
Relación: HU-005, HU-006, HU-009
Descripción: El sistema debe permitir al usuario agendar una clase de acuerdo a la disponibilidad horaria de los profesores

ID: Rf-004
Nombre: Clases en vivo
Tipo: Funcional
Prioridad: Media
Actores: Estudiante, Profesor
Entrada: …
Salida: …
Relación: HU-005, HU-006, HU-008
Descripción: Los usuarios deben poder ingresar a la video llamada para tener la clase.

ID: Rf-005
Nombre: Chat en tiempo real
Prioridad: Media
Actores: Estudiante, Profesor, Administrador
Entrada: Mensaje
Salida: Visualización del mensaje y envió
Relación: HU-007
Descripción: Los usuarios pueden intercambiar mensajes en tiempo real



ID: Rf-006
Nombre: Gestión de usuarios
Prioridad: Alta
Actores: Administrador
Entrada: Nombre, Rol, us
Salida:
Relación:
Descripción:

