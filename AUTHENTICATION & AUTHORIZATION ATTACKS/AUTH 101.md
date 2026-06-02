-----------
# Autenticación vs. Autorización

El concepto general de **Auth** (Control de Acceso) en cualquier software, aplicación web o sistema se divide en dos procesos esenciales y secuenciales: **Autenticación** y **Autorización**.
## 1. Autenticación (Authentication / AuthN)

Determina **quién eres**. Es el proceso que verifica si un usuario existe en el sistema y valida su identidad.

- **¿Cómo se implementa?** A través de credenciales, tokens compartidos, cookies de sesión o biometría.
- **Pilares fundamentales (Los 3 factores de autenticación):**
    - **Algo que sabes:** Una contraseña, una frase de seguridad o un PIN.
    - **Algo que tienes:** Aplicaciones de MFA (Multi-Factor Authentication), códigos recibidos por SMS o por correo electrónico.
    - **Algo que eres:** Biometría (huella dactilar, escaneo de retina o reconocimiento facial).
- **Métodos comunes:** Autenticación basada en contraseñas, MFA, biometría, certificados o **SSO (Single Sign-On)** este último permite iniciar sesión una sola vez y acceder a múltiples aplicaciones sin reintroducir credenciales.
- **Código de error asociado:** Si las credenciales no son válidas, el sistema devuelve un error **`401 Unauthorized`** (que técnicamente significa "no autenticado").

## 2. Autorización (Authorization / AuthZ)

Determina **qué puedes hacer**. Una vez que estás autenticado y el sistema sabe quién eres, la autorización define tus niveles de acceso y tus límites de permisos.

- **Lógica principal:** Estar autenticado no significa tener acceso a todo. El sistema define políticas de permisos (_permission boundaries_).
- **Gestión por grupos/roles:** Los administradores de sistemas o de identidad (IAM) agrupan a los usuarios para asignarles permisos específicos:
    - _Ejemplo:_ El "Usuario A" puede hacer las operaciones 1 y 3, pero no la 2. Un "Empleado" puede hacer la 1 y la 2, pero no la 3.
- **Código de error asociado:** Si intentas realizar una acción para la que no tienes permiso (por ejemplo, ver el saldo de la cuenta bancaria de otro usuario estando en tu propia app de banco), el sistema devuelve un error **`403 Forbidden`**.
## 3. Resumen y Comparativa Rápida

|**Concepto**|**Pregunta clave**|**Resultado si falla**|
|---|---|---|
|**Autenticación (AuthN)**|¿Quién eres? ¿Eres un usuario válido?|**`401 Unauthorized`**|
|**Autorización (AuthZ)**|¿Qué tienes permitido hacer? ¿Cuáles son tus permisos?|**`403 Forbidden`**|

## 4. Ejemplo Práctico: Flujo en Kubernetes API

El video cierra con un ejemplo de cómo interactúan ambos conceptos cuando un usuario realiza una solicitud a la API de Kubernetes (por ejemplo, pedir el estado de los _deployments_):

1. **Petición:** El usuario envía una solicitud con parámetros a la API.
2. **Paso 1 - Autenticación:** La API consulta el backend para validar las credenciales. Si son inválidas, rebota un error `401`. Si son válidas, pasa a la siguiente etapa.
3. **Paso 2 - Autorización:** El sistema comprueba si esa identidad verificada tiene asignados los permisos necesarios para listar los _deployments_. Si no los tiene, se deniega el acceso.
4. **Resolución:** Si pasa ambos filtros, la solicitud llega a la base de datos del controlador y el sistema devuelve con éxito la lista de _deployments_ al usuario.