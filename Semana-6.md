# Semana 6 - Ejecución de Experimento de Arquitectura y Avance de Prototipado

## Resumen de la Iteración
Durante la sexta semana, el equipo se enfocó en la ejecución local del experimento de arquitectura para validar el manejo de concurrencia y en el desarrollo de las primeras versiones de los prototipos funcionales. Se realizaron ajustes al documento de arquitectura basados en la retroalimentación previa y se documentó la evidencia técnica en el repositorio y video semanal.

## Experimento de Arquitectura: Integridad de Datos y Concurrencia
Se llevó a cabo la fase de ejecución local del experimento diseñado para validar la integridad del inventario ante peticiones simultáneas (Race Conditions), correspondiente a la historia de usuario de confirmación de reserva.

### Configuración del Entorno
* **Infraestructura:** Ejecución mediante contenedores Docker en ambiente local.
* **Servicios:** Se implementaron dos microservicios independientes: Servicio de Reservas y Servicio de Inventarios.
* **Persistencia:** * PostgreSQL para el almacenamiento de reservas.
    * PostgreSQL para la gestión de inventario.
    * Redis como motor de bloqueo distribuido (Distributed Lock) para el registro de colisiones.

### Resultados de la Ejecución
La prueba se realizó mediante el consumo de servicios vía HTTP con una carga de 50 usuarios concurrentes intentando reservar la misma habitación para la misma fecha.
* **Efectividad del Bloqueo:** El sistema permitió la reserva exitosa únicamente para el primer usuario en alcanzar el servicio, generando el log correspondiente en Redis y bloqueando el acceso para los 49 usuarios restantes.
* **Desempeño:** Los tiempos de respuesta obtenidos se alinearon con los requerimientos de desempeño planteados en los escenarios de calidad.
* **Próximos Pasos:** La siguiente fase contempla la ejecución de este mismo escenario en ambiente de nube (AWS) para validar el comportamiento en condiciones de red distribuidas.

## Análisis de Resultados y Justificación de Diseño
Frente a los Escenarios de Atributos de Calidad (ASR), se identifican los siguientes puntos:
* **Consistencia:** La decisión de utilizar un Distributed Lock con Redis justifica la necesidad de garantizar integridad sin penalizar excesivamente la latencia en la base de datos relacional.
* **Escalabilidad:** El desacoplamiento entre el servicio de inventario y el de reservas permite escalar de forma independiente el motor de búsqueda y el de confirmación.
* **Puntos de revisión:** Se evalúa la necesidad de ajustar los tiempos de expiración (TTL) del bloqueo en Redis para optimizar la liberación de inventario en caso de abandono de la transacción.

## Prototipado de Interfaces y Usabilidad
Se presentan los avances en las interfaces de usuario para las plataformas móvil y web.

### Versión Móvil
* **Estado:** Primer código funcional desarrollado en React Native disponible en el repositorio.
* **Funcionalidad:** Implementación de navegación básica y pantallas de flujo de reserva.
* **Usabilidad:** Se integraron condiciones de accesibilidad (alto contraste y tamaños de fuente), localización e internacionalización (soporte para múltiples idiomas y formatos de moneda).

### Versión Web
* **Estado:** Diseño de mockups de alta fidelidad y definición de flujos de navegación.
* **Herramienta:** El prototipo se encuentra disponible en Figma, detallando la interacción entre los módulos del portal administrativo.
* **Usabilidad:** El diseño contempla jerarquías visuales claras para cumplir con criterios de accesibilidad y selectores de internacionalización en el header.

## Enlaces y Recursos de la Semana
* **Código Fuente (Experimento y Móvil):** [Enlace al Repositorio](https://github.com/5x5x5-cube/Proyecto-Final-Grupo-11)
* **Prototipo Web (Figma):** [Enlace al Proyecto en Figma](https://www.figma.com/design/cNReTlocrtcJhZCAb1ajw5/Travel-Hub?node-id=0-1&t=3JOLx0lzirJwVCwN-1)
* **Documento de Arquitectura Actualizado:** [Enlace al Documento de Arquitectura](https://uniandes-my.sharepoint.com/:b:/g/personal/ae_pena_uniandes_edu_co/IQBNzvWcnOOFQapHeGXEni7uAb_F7bnWwQ0XVcg5m7Lmxco)
* **Tablero de Actividades:** [Enlace al Tablero Actualizado](https://github.com/users/5x5x5-cube/projects/2/views/1)
* **Video de Evidencia Semanal:** [Enlace al Video de la Semana 6]