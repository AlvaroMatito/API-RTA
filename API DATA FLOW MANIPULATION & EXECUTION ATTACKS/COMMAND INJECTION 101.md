-------
## Command Injection

La **Inyección de Comandos** es catalogada como una de las vulnerabilidades más críticas y peligrosas en la seguridad de aplicaciones web y APIs. Se origina cuando una aplicación web transfiere datos aportados por el usuario directamente al shell del sistema operativo (como _bash_ o _cmd_) para ejecutar funciones del sistema, sin realizar validaciones, filtrados ni saneamientos rigurosos.

A diferencia de la inyección SQL, que se limita al entorno de la base de datos, la inyección de comandos otorga al atacante la capacidad de interactuar de forma directa con el **sistema operativo subyacente** del servidor de aplicaciones.

## 2. Impacto Técnico y Vectores de Explotación

Una vez comprometido un componente vulnerable, el impacto para la infraestructura suele ser total. Los atacantes explotan este fallo a través de diferentes fases operativas:

- **Reconocimiento local:** Ejecución de comandos del sistema para identificar privilegios y usuarios activos (ej. `whoami`).
    
- **Exfiltración y destrucción:** Capacidad de leer, extraer o borrar de manera permanente la totalidad de los archivos del sistema de archivos.
    
- **Descarga de código malicioso:** El componente vulnerable puede ser forzado a descargar archivos maliciosos o herramientas de persistencia desde servidores externos mediante URLs específicas (por ejemplo, descargando un _backdoor_ o puerta trasera).
    
- **Control Remoto (Shells):** Uso de las herramientas nativas del propio sistema operativo para establecer canales de comunicación interactivos.
    

> ### Tipos de Conexiones Remotas Comunes:
> 
> - **Reverse Shell (Shell Inversa):** El servidor comprometido inicia una conexión de salida hacia una IP y puerto controlados por el atacante. Es el método más efectivo para evadir las restricciones normales de los cortafuegos (_firewalls_).
>     
> - **Bind Shell (Shell Pasiva):** El servidor abre un puerto de escucha local y espera a que el atacante se conecte directamente a él para tomar el control.
>     

## 3. Funciones de Alto Riesgo en Lenguajes de Programación

Aunque las APIs modernas suelen estar protegidas o evitan el uso de llamadas directas al sistema operativo, existen funciones nativas en los lenguajes de programación del _backend_ que, si se implementan erróneamente con variables dinámicas, introducen esta vulnerabilidad.

### Funciones Críticas por Lenguaje:

- **PHP:** Uso de la función nativa `eval()` o constructores como `system()`, `exec()` y `passthru()`.
    
- **Python:** Uso de funciones como `exec()`, `eval()`, o métodos mal parametrizados dentro del módulo `subprocess` u `os.system`.
# DEMO Inyección de Comandos en APIs

El análisis de vulnerabilidades orientadas a la ejecución de comandos en el lado del servidor (_Server-Side_) se efectúa auditando funciones específicas de la API que interactúan con utilidades de diagnóstico o registro del sistema operativo (por ejemplo, herramientas de consulta de eventos o _event logs_).

### Metodología de Intercepción y Análisis

1. **Aislamiento del Parámetro:** Se introduce un valor genérico identificable (como `1, 2, 3, 4`) en el campo de entrada de la funcionalidad web para rastrear el comportamiento del reflejo de datos.
    
2. **Evaluación de la Respuesta:** Tras capturar y replicar la solicitud mediante un módulo de pruebas (_Repeater_), se inspecciona el cuerpo de la respuesta HTTP. Si el servidor devuelve cadenas de texto estructuradas de forma similar a los mensajes de consola del sistema, indica que la API procesa la entrada directamente pasándola a un shell interno del sistema operativo.

## 2. Ejecución Arbitraria de Comandos y Enumeración del Sistema

Cuando se constata que la entrada del usuario se transfiere de forma íntegra a un shell del sistema, se procede a sustituir los datos legítimos por comandos nativos del sistema operativo para verificar el nivel de compromiso y los privilegios de ejecución.

### Pruebas de Concepto Clave (PoC)

- **Identificación del Contexto de Seguridad (`id`):** Al inyectar el comando `id`, el servidor devuelve el identificador único del usuario (_UID_) y del grupo (_GID_) bajo el cual corre el proceso web.
    
- **Volcado de Variables de Entorno (Environment Variables Dump):** La inyección de comandos permite listar las variables de configuración del sistema operativo. Esto se convierte en un vector crítico de exfiltración de datos, ya que en el desarrollo de APIs modernas es una práctica estándar almacenar secretos de producción dentro del entorno del sistema.

### Datos Críticos Exfiltrados Habitualmente mediante esta Vulnerabilidad:

- **Credenciales de Infraestructura:** Claves de APIs de terceros, contraseñas de bases de datos de respaldo y llaves criptográficas de producción.
    
- **Claves GPG / SSH:** Llaves privadas utilizadas para el cifrado de datos o la comunicación segura entre servidores.
    
- **Información del Entorno de Desarrollo:** El nombre de host (_hostname_), versiones específicas del intérprete en ejecución (como la versión exacta de _Python_), rutas de directorios internos y secretos de aplicaciones.