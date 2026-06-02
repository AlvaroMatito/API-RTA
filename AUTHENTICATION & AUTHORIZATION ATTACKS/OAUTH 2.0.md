--------
# OAuth 2.0 y Control de Acceso Empresarial

A nivel empresarial, gestionar credenciales individuales para cientos de aplicaciones distintas se vuelve ineficiente, tedioso y difícil de mantener. Para solucionar esto, se utilizan protocolos estandarizados de autorización centralizada.
## 1. El Protocolo OAuth (Open Authentication)

**OAuth** (específicamente en su versión más reciente, **OAuth 2.0**) es un protocolo de autorización que permite a un usuario autenticarse con **un único conjunto de credenciales** y, a partir de ahí, acceder a múltiples aplicaciones de manera segura.
### Control de Acceso Basado en Roles (RBAC - Role Based Access Control)

OAuth facilita los escenarios de **RBAC**, permitiendo controlar y limitar los permisos de un usuario según su puesto o función dentro de la organización.

- **Ejemplo en un entorno Cloud Multi-Proveedor:**
    
    - Se crea un **portal único de acceso** para todos los servicios en la nube.
        
    - Las credenciales del usuario se asocian a su rol laboral, mapeando automáticamente sus capacidades:
        
        - **Equipo de Desarrollo (Developers):** Permiso para acceder a máquinas virtuales específicas en la nube.
            
        - **Equipo de Operaciones (DevOps):** Permiso para abrir rutas en el firewall, crear o eliminar recursos informáticos.

## 2. Flujo de Funcionamiento de OAuth 2.0 (Alto Nivel)

Cuando un usuario intenta consumir recursos en una infraestructura corporativa, el flujo técnico sigue estos pasos:

1. **Petición Inicial:** El usuario intenta acceder a un recurso dentro de una aplicación web.
    
2. **Solicitud de Credenciales:** La aplicación web solicita al usuario que se autentique e introduzca sus credenciales únicas.
    
3. **Validación en el Backend:** La aplicación web redirige o conecta estas credenciales con el **Servidor de Autorización** (_Authorization Server_).
    
4. **Emisión del Token:** Una vez que el Servidor de Autorización valida que las credenciales son correctas, genera y emite un **Access Token** (Token de Acceso).
    
5. **Consumo del Recurso:** La aplicación web toma ese _Access Token_ y lo envía al **Servidor de Recursos** (_Resource Server_), donde se encuentran los datos reales que el usuario solicitó.
    
6. **Respuesta:** El Servidor de Recursos valida el token, procesa la información y devuelve los datos correspondientes para que el usuario pueda visualizarlos en su navegador.

# DEMO OAuth: Manipulación de Parámetros (Tampering)

Esta sesión práctica profundiza en cómo un atacante puede comprometer el flujo de **OAuth 2.0** interceptando y manipulando los parámetros de las solicitudes HTTP (`GET` / `POST`). Se analizan dos vectores de ataque comunes: el robo de credenciales mediante la alteración de la URI de redirección y la escalada de privilegios modificando los _scopes_.

## 1. Ataque 1: Manipulación de la URI de Redirección (`redirect_uri`)

El objetivo de este ataque es robar los tokens o códigos de autorización de los usuarios legítimos redirigiéndolos a un servidor controlado por el atacante.

- **El mecanismo:** Cuando un usuario hace clic en "Iniciar sesión con OAuth", el sistema genera una petición `GET` que contiene parámetros clave: `response_type`, `client_id`, `state` y **`redirect_uri`**.
    
- **El vector de ataque:** Si la aplicación no valida estrictamente la URL de destino mediante una lista blanca (_whitelist_), un atacante puede interceptar la petición y modificar el parámetro `redirect_uri` para enviarsela a una victima.
    
- **Impacto:** * El atacante cambia la URI original por la de su propio servidor local o un sitio web bajo su control (por ejemplo, un servidor de comando y control o _C2_).
    
    - El usuario ve la pantalla de consentimiento legítima y aprueba el acceso.
        
    - Al aceptar, el proveedor de identidad genera el código de autorización y redirige al usuario... pero a la URL manipulada por el atacante.
        
    - El atacante intercepta ese código/token directamente desde los registros de su servidor y compromete la cuenta.

## 2. Ataque 2: Manipulación de Parámetros de Alcance (`scope tampering`)

El objetivo de este ataque es lograr una escalada de privilegios dentro de la aplicación obteniendo acceso a funciones restringidas o de administración.

- **El mecanismo:** El parámetro `scope` define exactamente a qué información o recursos del usuario solicita acceso la aplicación (por ejemplo: `profile`, `email`).
    
- **El vector de ataque (Manipulación en tránsito):** 
	1. Se activa la interceptación de tráfico (utilizando herramientas como Burp Suite). 
	2. El usuario pulsa en "Iniciar sesión con OAuth" con un perfil de accesos normales. 
	3. Se captura la petición antes de que llegue al servidor de autorización y se observa que el parámetro está configurado por defecto como `scope=profile`. 
	4. El atacante edita manualmente el parámetro en tránsito, cambiándolo a valores más sensibles o elevados, como **`scope=openid+admin`**.
    
- **Impacto:** Si el servidor de autorización procesa la solicitud modificada sin verificar si el cliente o el usuario tiene permitido solicitar ese nivel de acceso, presentará una pantalla de consentimiento elevada. Al aprobarse, el atacante obtiene un token con privilegios de administrador (_admin profiles_), evadiendo las restricciones del acceso normal.