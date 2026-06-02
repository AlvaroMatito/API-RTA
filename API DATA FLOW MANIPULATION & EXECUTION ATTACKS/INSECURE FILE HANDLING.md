-----
## 1. Gestión Insegura de Archivos 

En las plataformas digitales modernas, el procesamiento e interacción con archivos suministrados por el usuario (como imágenes de perfil, documentos o contenido multimedia) es una funcionalidad estándar gestionada por el _backend_ a través de APIs.

Si estos flujos de trabajo se diseñan de manera deficiente, la aplicación se vuelve vulnerable a la **Gestión Insegura de Archivos**. Esta debilidad suele actuar como el detonante de una **cadena de vulnerabilidades** que escala rápidamente hasta el compromiso total de la infraestructura.

## 2. Subida Insegura de Archivos (Arbitrary File Upload)

Esta vulnerabilidad se manifiesta cuando la API permite el almacenamiento de archivos en el servidor web confiando exclusivamente en validaciones superficiales.

### El Riesgo de la Validación por Extensión

Muchos desarrolladores cometen el error de validar la legitimidad de un archivo analizando únicamente su extensión (ej. `.pdf`, `.txt`, `.mp4`, `.png`) o el nombre del archivo enviado por el cliente.

- **El Vector de Evasión:** Los sistemas basados en Linux no dependen de las extensiones para determinar las propiedades de ejecución de un archivo. Un atacante puede interceptar la petición y renombrar un script de comandos malicioso o una _reverse shell_ añadiéndole una extensión aparentemente inofensiva (ej. `archivo.png`).
    
- **Falta de Inspección de Contenido:** Al no validar el contenido real ni las firmas binarias (_magic bytes_) del archivo, el servidor acepta el recurso falsificado y lo almacena dentro de su estructura de directorios web.

## 3. Ataque de Salto de Directorio (Path Traversal / Arbitrary File Read)

El **Path Traversal** o salto de directorio es una vulnerabilidad sintáctica que ocurre cuando la API expone parámetros destinados a cargar y visualizar archivos locales del servidor (ej. `?file=imagen.jpg`), pero no sanea los caracteres de navegación.

### Mecanismo de Salto Sintáctico

Los sistemas operativos interpretan la secuencia de caracteres `../` como una instrucción para retroceder un nivel en el árbol de directorios.

Si el parámetro de la API no restringe esta sintaxis, un atacante puede manipular el valor del parámetro para forzar la lectura de archivos confidenciales del sistema de archivos interno:

HTTP

```
-- Petición manipulada para leer el archivo de usuarios en Linux
GET /api/view?file=../../../../etc/passwd HTTP/1.1
```

**Impacto:** Al concatenar la secuencia de escape, el servidor retrocede de forma iterativa hasta el directorio raíz del sistema operativo y lee cualquier archivo de configuración local o bases de datos internas que se encuentren al alcance de los privilegios del proceso web.

## 4. Explotación Encadenada: Ejecución Remota de Código (RCE)

La verdadera peligrosidad de estas debilidades radica en la capacidad del atacante para **encadenar** ambas vulnerabilidades (File Upload + Path Traversal) con el fin de romper por completo la seguridad del sistema operativo a nivel de OS.

### Flujo de la Explotación Encadenada:

1. **Inyección del Binario (Fase de Subida):** El atacante sube una puerta trasera o un script malicioso diseñado para interactuar con la consola de comandos del servidor, camuflándolo bajo el nombre de `imagen.png`. El servidor guarda el archivo de forma pasiva en un directorio estático aislado.
    
2. **Forzado de Ejecución (Fase de Path Traversal):** Aprovechando una vulnerabilidad de salto de directorio o inclusión de archivos, el atacante apunta el parámetro de lectura hacia la ruta física exacta donde se almacenó su script inyectado (`imagen.png`).
    
3. **Activación de la Shell Inversa:** Al forzar al intérprete web del backend a abrir y procesar ese archivo, el código malicioso oculto se activa dentro del servidor de aplicaciones.

**Resultado Final:** El script invoca las utilidades del shell del sistema operativo del servidor, estableciendo de forma inmediata una **inyección de comandos a nivel de sistema operativo (OS level)** y otorgando al atacante acceso interactivo directo para controlar remotamente la máquina comprometida.

## 1. Demostración de Explotación Encadenada para RCE

El proceso práctico para consolidar la **Ejecución Remota de Código (RCE)** mediante el abuso de los sistemas de gestión de archivos requiere coordinar de forma secuencial la subida de un script binario ejecutable y su posterior llamada lógica en el servidor web de aplicaciones.

### Fase 1: Subida del Archivo Malicioso (Reverse Shell)

En una funcionalidad legítima de la API (por ejemplo, un módulo de actualización de estados o perfiles vinculado a registros específicos como la flota de vehículos de un usuario), se realiza la inyección del código.

- **Naturaleza del Archivo:** Se diseña un script en lenguaje de _backend_ (por ejemplo, un archivo Python o PHP) que actúa como una **Shell Inversa**.
    
- **Parámetros del Socket de Red:** El código malicioso embebe sockets TCP programados con parámetros específicos del atacante:
    
    - **IP de Destino:** Dirección IP del host de escucha bajo control directo del atacante (ej. `127.0.0.1` en entornos locales o IPs públicas específicas).
        
    - **Puerto de Destino:** Puerto de red configurado a la escucha mediante utilidades de consola (ej. puerto `1337`).
        
- **Estructura de la Petición:** Al realizar la carga a través de la interfaz web, el tráfico HTTP interceptado empaqueta la solicitud bajo la cabecera `Content-Type: multipart/form-data`, transmitiendo los tokens de sesión del usuario, los identificadores del registro y el código binario plano de la shell. El backend, al carecer de validaciones sobre el contenido binario real, almacena el archivo en una ruta de subida predeterminada del servidor (_app uploads_).
    

## 2. Fase de Activación y Ejecución de Comandos (`CMD`)

Una vez alojada la puerta trasera de forma pasiva dentro de la infraestructura, se requiere forzar su ejecución interactiva. Esto se logra abusando de un segundo endpoint que procese rutas dinámicas de exportación o lectura de archivos (_directory traversal_ / _file execution_).

```
-- Petición manipulada enviada a la API para disparar el archivo inyectado
POST /api/export HTTP/1.1
Host: api.organizacion.com
Content-Type: application/json

{
  "file_path": "/app/uploads/rev.py"
}
```

### El Proceso de Ejecución en el Servidor

1. Al recibir el parámetro con la ruta del archivo inyectado (`rev.py`), el backend invoca internamente utilidades de ejecución mediante llamadas de sistema (como el módulo `subprocess` de Python).
    
2. Se dispara el intérprete de comandos con el archivo indicado, forzando la duplicación de descriptores de archivos estandarizados (`stdout` / `stderr`) hacia el socket TCP remoto.
## 3. Consolidación del Acceso y Reconocimiento Post-Explotación

Tras enviar la solicitud fraudulenta que activa el script, el servidor web experimenta un retardo en el tiempo de respuesta o un _timeout_. Esto representa un indicador de éxito, reflejando que el hilo del proceso web ha transferido de forma exitosa el control de ejecución hacia la conexión remota del atacante.

### Interfaz del Atacante (Consola Remota)

En el terminal del atacante (donde se encontraba activo el puerto de escucha `1337`), se consolida e inicializa una sesión de consola interactiva directa. A partir de este momento, se ejecutan comandos de diagnóstico nativos del sistema operativo para auditar el entorno comprometido:

- **`whoami`:** Permite contrastar la identidad del usuario del sistema que ha heredado el shell remoto, determinando los niveles de privilegio del servidor web.
    
- **Enumeración de Variables de Entorno:** Se listan los secretos de la aplicación para extraer de manera masiva claves criptográficas, credenciales internas del ecosistema de la organización y configuraciones ocultas.
    

**Conclusión del Vector de Ataque:** La combinación sistémica de una subida de archivos insegura (_insecure file upload_) junto con fallas en la delimitación de rutas y directorios (_directory trouble / path traversal_) anula por completo el perímetro de aislamiento del servidor, transformando una API web expuesta en una consola de control arbitrario para el atacante.