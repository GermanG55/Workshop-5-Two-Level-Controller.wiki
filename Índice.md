### Índice

## 1. Introducción
* Breve descripción del proyecto y sus objetivos.
* Explicación de los conceptos clave (I2C, sensores de temperatura, ThingSpeak).
## 2. Diseño del Sistema
* Diagrama de Actividad: Incluir el diagrama que describe el funcionamiento general del sistema.
* Arquitectura del Sistema: Explicar cómo se comunican los diferentes componentes (controlador, periférico, sensor, actuador, y plataforma IoT).
* Descripción de Componentes: Detallar cada componente utilizado (microcontroladores, sensor TMP36 o LM35, LED, plataforma ThingSpeak).
## 3. Implementación del Controlador y Periférico
* Configuración de Comunicación I2C: Descripción de la configuración del controlador y el periférico utilizando I2C.
* Captura de Datos de Temperatura: Explicar el código y la lógica detrás de la captura de datos de temperatura (cada segundo).
* Activación del LED: Detalles sobre la activación del LED cuando la temperatura supera los 30°C.
## 4. Despliegue del Dashboard IoT
* Configuración de ThingSpeak: Instrucciones sobre cómo configuraron la cuenta y los canales en ThingSpeak.
* Publicación de Datos en Tiempo Real: Explicar cómo se envían los datos de temperatura a ThingSpeak.
* Alertas de Temperatura: Explicación de la lógica para las alertas de temperatura (> 30°C).
* Visualización de Datos Históricos: Incluir una captura o enlace al gráfico histórico en el dashboard.
## 5. Documentación del Código
* Estructura General del Código: Descripción de cómo está organizado el código.
* Explicación de Cada Sección: Desglose de las funciones y su propósito.
* Comentarios del Código: Detalles importantes que ayudan a entender el funcionamiento.
## 6. Pruebas y Resultados
* Metodología de Pruebas: Cómo se probó el sistema para asegurar su funcionalidad y fiabilidad.
* Resultados de Pruebas: Mostrar los resultados de las pruebas realizadas y, si es posible, incluir capturas de los datos.
* Análisis de Rendimiento: Discusión sobre el rendimiento del sistema y cualquier ajuste realizado.
## 7. Video Demonstration
* Instrucciones para la Grabación del Video: Resumen de lo que se incluye en el video y el enlace al mismo.
* Contribución de Cada Miembro: Descripción de la contribución de cada miembro del equipo.
## 8. Conclusiones y Lecciones Aprendidas
* Resumen de lo que se aprendió durante el proyecto y desafíos enfrentados.
* Posibles mejoras y extensiones para el proyecto en el futuro.
## 9. Recursos y Referencias
* Enlaces a la documentación de los componentes y plataformas utilizados.
* Referencias externas relevantes.