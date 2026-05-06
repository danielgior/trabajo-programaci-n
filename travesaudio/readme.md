TravesAudio - Simulador de Conversión de Audio
TravesAudio es una aplicación web desarrollada como proyecto académico para la asignatura de Programación de Audio. El sistema permite explorar la lógica de flujo de trabajo en herramientas de gestión multimedia, centrándose en la validación de archivos y la experiencia de usuario en el frontend.
Información del Proyecto
• Institución: Universidad de San Buenaventura
• Asignatura: Programación de Audio
• Autores:
• Daniel Gil
• Samuel Gómez
• Sebastián Castro
Tecnologías Utilizadas
Para el desarrollo de esta herramienta se han empleado estándares web modernos que garantizan un despliegue ligero:
• HTML5: Definición de la estructura semántica y componentes de interfaz.
• CSS3: Implementación del diseño visual y maquetación responsiva.
• JavaScript (Vanilla): Gestión de la lógica de aplicación, validaciones de archivos y manipulación del DOM.
Funcionamiento del Sistema
El proceso operativo de la aplicación se divide en las siguientes etapas:
1.	Acceso: Ejecución de la aplicación a través del navegador.
2.	Carga de datos: El usuario selecciona un archivo local con extensión WAV.
3.	Procesamiento: Al accionar el botón de conversión, el sistema realiza una comprobación de seguridad para confirmar que el archivo ha sido cargado correctamente.
4.	Simulación: Se ejecuta un algoritmo visual que representa el tiempo de procesamiento.
5.	Finalización: El sistema entrega una confirmación del estado del proceso mediante un mensaje en pantalla.
Características Técnicas
• Interfaz Minimalista: Diseño orientado a la funcionalidad y la facilidad de uso.
• Validación de Entradas: Control de errores para evitar ejecuciones sin archivos seleccionados.
• Gestión de Estados: Sistema de notificaciones dinámicas que informan al usuario sobre el progreso de la tarea.
• Arquitectura de Cliente: Ejecución íntegra en el navegador sin dependencias de servidor.
Limitaciones del Software
Al tratarse de un prototipo de carácter educativo, el sistema presenta las siguientes restricciones:
• No realiza una conversión de frecuencia de muestreo o profundidad de bits real.
• Carece de procesamiento en el lado del servidor (Backend).
• No dispone de almacenamiento persistente de datos ni historial de sesiones.
Roadmap y Mejoras Futuras
Se han identificado los siguientes puntos para escalar la aplicación a una versión de producción:
1.	Integración de FFmpeg.js: Para habilitar la conversión real de formatos directamente en el cliente.
2.	Entorno Backend: Implementación de Node.js para el manejo de archivos a gran escala.
3.	Persistencia de Datos: Creación de una base de datos para perfiles de usuario e historial de actividades.
4.	Descarga de Archivos: Funcionalidad para exportar el material procesado.
Estructura de Archivos
El repositorio está organizado de la siguiente manera:
• index.html: Punto de entrada y estructura de la aplicación.
• style.css: Definiciones de estilos y diseño visual.
• script.js: Lógica de programación y controladores de eventos.
• README.md: Documentación técnica del proyecto.
Nota Final: Este proyecto ha sido desarrollado exclusivamente con fines pedagógicos para comprender la interacción entre interfaces web y la gestión lógica de archivos de audio.