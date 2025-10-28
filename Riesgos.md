


#  Riesgos (Risks)
Los riesgos son eventos o condiciones que podrían afectar negativamente el éxito del proyecto.

##  Riesgos de Seguridad

| Riesgo | Impacto | Mitigación Propuesta |
|--------|---------|---------------------|
| **Vulnerabilidad y Fugas de Datos (RNF-006)**: Exposición de datos personales o credenciales de estudiantes y profesores. | **Alto**. Pérdida de confianza, sanciones legales (si aplica), interrupción del servicio. | Implementar cifrado de datos tanto en tránsito (SSL/TLS) como en reposo (DB). Revisión de seguridad y pruebas de penetración. |
| **Suplantación de Identidad (RNF-005)**: Agentes maliciosos que se hacen pasar por Estudiantes o Profesores. | **Alto**. Acceso no autorizado a clases, información o funcionalidades de gestión. | Reforzar el sistema de autenticación (login) y el proceso de verificación de registro (código). Implementar validación de roles en cada solicitud al servidor. |

##  Riesgos Técnicos y de Rendimiento

| Riesgo | Impacto | Mitigación Propuesta |
|--------|---------|---------------------|
| **Fallo en la Conexión en Tiempo Real (RNF-001, RNF-002)**: El chat y/o las videollamadas no cumplen con los requisitos de baja latencia. | **Crítico**. Falla en el objetivo principal de la aplicación (clases interactivas y comunicación fluida). | Uso de tecnologías especializadas para tiempo real (WebSockets, WebRTC) y pruebas de carga rigurosas antes del lanzamiento. |
| **Problemas de Escalabilidad (RNF-008)**: El servidor colapsa o se degrada significativamente ante un alto número de usuarios concurrentes. | **Alto**. Interrupción del servicio, mala experiencia de usuario generalizada. | Diseño de una arquitectura en la nube escalable y elástica (auto-escalamiento) y optimización de consultas a la base de datos. |
