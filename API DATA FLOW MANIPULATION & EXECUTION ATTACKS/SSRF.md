---------
## 1. Fundamentos de SSRF (Server-Side Request Forgery)

La **Falsificación de Peticiones del Lado del Servidor (SSRF)** es una vulnerabilidad crítica que se genera cuando una aplicación web o API acepta una URL suministrada por el usuario y la utiliza para realizar una petición HTTP (u otro protocolo) desde el propio servidor backend, sin validar ni restringir adecuadamente el destino de dicha solicitud.

> **Principio Operativo:** El atacante no ataca al servidor directamente para extraer información, sino que **fuerza al servidor a actuar como un proxy** o intermediario para realizar peticiones arbitrarias hacia redes a las que el atacante no tiene acceso directo.

### El Concepto de Confianza en Redes Internas

Imaginemos un escenario de red estructurado de la siguiente manera:

- **Segmento Público:** Una aplicación web expuesta a Internet en la dirección IP pública `10.10.10.10`. Cualquier usuario de Internet puede comunicarse con esta IP.
    
- **Segmento Privado (Localhost):** En el mismo servidor, o dentro de su red local, corren servicios internos críticos (bases de datos, paneles de autenticación o endpoints secretos) mapeados en la interfaz de bucle de retorno o _localhost_ (`127.0.0.1`).

Bajo condiciones normales, un usuario externo tiene el acceso estrictamente bloqueado hacia `127.0.0.1`. Sin embargo, si la aplicación web en `10.10.10.10` es vulnerable a SSRF, el atacante puede enviarle una petición que la obligue a consultar internamente a `127.0.0.1`. Como la solicitud nace desde el propio servidor local, los sistemas de seguridad perimetrales se eluden, procesando la acción fraudulenta.

## 2. Impacto de SSRF en Entornos Cloud (Servicios de Metadatos)

La proliferación de la infraestructura en la nube (_Cloud Computing_) ha incrementado drásticamente la peligrosidad de los ataques SSRF debido a la existencia de los **Servicios de Metadatos de Instancias (IMDS)**.

### ¿Qué es el Servicio de Metadatos?

Tanto en Amazon Web Services (AWS), Google Cloud Platform (GCP) como en Azure, las instancias virtuales (ej. máquinas _EC2_ en AWS) disponen de un endpoint HTTP interno por defecto encargado de gestionar la configuración, autenticación y autorización de la instancia. Este servicio expone de forma dinámica tokens de acceso y credenciales temporales vinculadas a los roles de administración (**Roles IAM** - _Identity and Access Management_).

### Direcciones IP de Metadatos Estándar (Link-Local Addresses):

- **AWS / GCP / Azure (General):** `169.254.169.254`

Cualquier aplicación que corra dentro de la máquina virtual puede consultar esa dirección IP sin necesidad de autenticación previa para obtener las credenciales con las que interactúa con el resto del entorno Cloud.

### Vector de Explotación Cloud

Si una API desplegada en una instancia de AWS es vulnerable a SSRF, un atacante puede estructurar un ataque enviando solicitudes dirigidas a la IP de metadatos:

```
http://10.10.10.10/vulnerable-endpoint?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/nombre_rol
```

Al procesar la petición, el servidor web interroga al endpoint local de la nube, extrae las claves secretas de acceso de AWS y se las devuelve al atacante en la respuesta HTTP. Con estas credenciales en su poder, el atacante puede conectarse directamente desde su propio equipo a la infraestructura Cloud de la organización, comprometiendo todo el entorno virtual de la empresa.

## 3. Caso Práctico: Importación de Recursos mediante URLs

Un vector clásico donde se manifiesta SSRF en las APIs es en las funcionalidades que permiten cargar o importar recursos externos, como la personalización de la imagen de perfil de un usuario.

### Métodos de Carga de Archivos Habituales:

1. **Carga Directa (Upload):** El cliente envía el archivo de imagen binario a través de un formulario multipart. (Vector seguro frente a SSRF).
    
2. **Carga por URL (Fetch):** El cliente proporciona un enlace web donde está alojada su imagen de perfil (ej. `http://imagenes.com/foto.jpg`), y el servidor se encarga de descargar ese archivo para almacenarlo localmente.

### Abuso de la Funcionalidad Fetch

Si el parámetro que recibe la URL no implementa una lista blanca de dominios permitidos (_whitelisting_), el atacante puede sustituir la ruta de la imagen por comandos de sondeo de red o peticiones a los servicios de metadatos (`IMDS`).

Al procesarse, en lugar de descargar una imagen, la API ejecuta una consulta hacia su propia red interna, permitiendo la exfiltración de credenciales administrativas o la realización de un mapeo de puertos y servicios internos que originalmente estaban aislados del tráfico público de Internet.

# DEMO SSRF

La identificación empírica de una vulnerabilidad SSRF se realiza localizando parámetros destinados a la comunicación o recolección de datos externos (por ejemplo, utilidades de red de la API encargadas de realizar peticiones como un `network fetch`).

### Flujo de Análisis Semicuantitativo y Manejo de Esquemas

Al interceptar una solicitud `POST` orientada a estos endpoints, se evalúa cómo reacciona el backend ante la manipulación del parámetro `url`:

- **Inyección de Cadenas Arbitrarias:** Si se introduce un valor genérico sin un protocolo explícito, el backend suele arrojar errores detallados de las librerías de conexión:
    
    > _Ejemplo de error:_ `invalid URL, no schema supplied`
    
- **Análisis del Esquema (Scheme):** Esta respuesta confirma que el código espera obligatoriamente un esquema o protocolo de red formal (como `http://` o `https://`) para inicializar el socket de conexión.
    
- **Confirmación de Conectividad:** Al estructurar la URL de forma correcta (ej. `http://<IP_Objetivo>`), si el servidor responde con códigos de error de red del tipo `max three try exceeded` o retrasos por _timeout_, se constata que el servidor está intentando realizar la resolución DNS y la posterior conexión hacia el objetivo de forma activa.

## 2. Automatización mediante Fuzzing y Mapeo Interno

Una vez confirmado que el servidor procesa y ejecuta peticiones HTTP salientes, se emplean técnicas de **Fuzzing** para mapear recursos ocultos dentro de la propia red local del backend.

### Escaneo de Endpoints Locales

Un atacante puede parametrizar el proxy de intercepción para probar de forma masiva palabras clave comunes en infraestructura de desarrollo (como `/debug`, `/admin`, `/status`, `/config`).

- **Análisis de Respuestas HTTP:**
    
    - Si el diccionario inyecta rutas inexistentes, el servidor local interceptado responderá internamente con un código de estado `404 Not Found`, el cual es encapsulado y devuelto por la API al atacante.
        
    - Cuando el proceso de fuzzing acierta con un recurso configurado válido (por ejemplo, un archivo de configuración expuesto en un puerto interno), el backend procesa la petición con éxito (`200 OK`) y extrae los datos.

### Información Sensible Expuesta en Endpoints de Debug:

- Detalles exactos de la configuración del sistema gestor de bases de datos.
    
- Direcciones IP y puertos internos donde escuchan otros microservicios.
    
- Nombres de usuario, correos electrónicos corporativos, rutas físicas del sistema de archivos y propiedades de inicialización del entorno.

## 3. Explotación Avanzada: Extracción de Claves Cloud IMDS

En entornos de nube, la validación de la vulnerabilidad concluye al redirigir la petición del backend hacia las interfaces de metadatos locales de los proveedores Cloud.

### Mecanismo de Evasión de Errores de Conexión

Si se intenta consultar únicamente la raíz de la dirección IP link-local (`http://169.254.169.254`), es habitual que los servicios devuelvan mensajes de error genéricos indicando que el servicio no responde o que está bloqueado. Sin embargo, esto no implica que la vulnerabilidad esté mitigada, sino que se requiere especificar una **ruta completa de API válida**.

### Estructura de Payloads para la Extracción de Credenciales (IMDSv1)

El atacante expande la petición añadiendo los subdirectorios específicos del esquema de metadatos del proveedor (como las rutas de credenciales de seguridad de AWS IAM):

```
-- Solicitud maliciosa enviada al endpoint vulnerable de la API
POST /api/network/fetch HTTP/1.1
Host: api.organizacion.com
Content-Type: json

{
  "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/rol-produccion"
}
```

### El Resultado del Compromiso

El motor de la aplicación web realiza la llamada interna, salta las restricciones perimetrales y extrae directamente los metadatos de autorización de la nube. La respuesta HTTP final devuelta al atacante contendrá un objeto JSON con las **claves temporales de IAM** (_AccessKeyId_, _SecretAccessKey_ y _Token_), permitiendo la suplantación de identidad de la instancia y comprometiendo toda la seguridad del entorno Cloud.