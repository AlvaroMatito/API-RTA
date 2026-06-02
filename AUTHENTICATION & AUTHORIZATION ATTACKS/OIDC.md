---------
# OIDC (OpenID Connect)

**OpenID Connect (OIDC)** es una implementación para la gestión de identidades que funciona como una capa de autenticación integrada directamente sobre el protocolo **OAuth 2.0**.
## 1. ¿Qué es OIDC?

Mientras que OAuth 2.0 se encarga principalmente de la _autorización_ (conceder acceso a recursos), OIDC añade la capa que falta: la **autenticación** (verificar la identidad del usuario).

- **Uso de JWT:** OIDC utiliza el estándar de los JSON Web Tokens (JWT).
    
- **El ID Token:** El proveedor de OIDC emite un tipo específico de token llamado **ID Token**, el cual contiene la información de perfil y el estado de la identidad del usuario autenticado.

## 2. Flujo de Autenticación en OIDC

El proceso involucra a tres actores principales: el **Resource Owner** (el usuario), la **Web Application** (la aplicación de un tercero) y el **OIDC Provider** (el proveedor de identidad centralizado).

```
[ Usuario ]                     [ Aplicación Web ]               [ Proveedor OIDC ]
     |                                  |                                |
     | -- 1. Intentar Login ----------> |                                |
     |                                  | -- 2. Redirige flujo --------> |
     | <-- 3. Pide Credenciales (MFA) ---------------------------------- |
     | -- 4. Envía Usuario/Password -----------------------------------> |
     |                                  | <--- 5. Envía ID Token --------|
     | <-- 6. Sesión Iniciada --------- |                                |
```

1. **Intento de Acceso:** El usuario (_Resource Owner_) intenta iniciar sesión en una aplicación web.
    
2. **Redirección:** La aplicación web redirige el flujo de autenticación hacia el proveedor de OIDC confiable.
    
3. **Interacción Directa:** El flujo pasa a ocurrir directamente entre el usuario y el proveedor de OIDC. El usuario introduce sus credenciales (nombre de usuario, contraseña, códigos de autenticación multifactor o MFA).
    
4. **Verificación y Emisión:** Una vez que el proveedor de OIDC autentica con éxito al usuario, genera y envía el **ID Token** de vuelta a la aplicación web.
    
5. **Finalización:** La aplicación web recibe el token, lee los datos de identidad cargados en él y permite al usuario acceder a su cuenta con la sesión ya iniciada.

# DEMO OIDC: Abuso de Endpoints de Configuración y Falsificación de Tokens

Esta sesión práctica demuestra cómo un atacante puede abusar de los endpoints expuestos de **OIDC** para recopilar metadatos de claves públicas y, ante la falta de una validación estricta en el servidor, falsificar tokens de identidad para suplantar a otros usuarios.
## 1. Descubrimiento y Exposición de Endpoints en OIDC

Para que las aplicaciones externas puedan integrarse con un proveedor de OIDC, este necesita exponer ciertos endpoints públicos de configuración. El más conocido es:

- **`/openid-configuration`**: Este archivo de configuración expone las rutas de autorización, los parámetros de los _claims_ soportados y, crucialmente, el endpoint **JWKS** (JSON Web Key Sets).
    
- **Endpoint JWKS (JSON Web Key Sets):** Expone las claves públicas que se utilizan para firmar los tokens. Al acceder a él, se pueden observar propiedades técnicas esenciales como:
    
    - **`kid` (Key ID):** El identificador único de la clave utilizada para la firma.
        
    - **Algoritmo:** El método de cifrado/firma empleado (por ejemplo, RS256).
## 2. El Vector de Ataque: Suplantación de Identidad (_Impersonation_)

Si el backend que consume el token no valida correctamente la procedencia y la firma contra la clave privada legítima del proveedor de identidad, el sistema se vuelve vulnerable a la suplantación.
### El proceso del ataque paso a paso:

1. **Recopilación de metadatos:** El atacante lee los datos públicos del endpoint JWKS (como el `kid`) para estructurar la cabecera de un token falso idéntico a uno legítimo.
    
2. **Creación del Token Falso (Forged Token):** Utilizando una herramienta específica (como un script personalizado en Python, por ejemplo `oidc.py`), el atacante genera un **ID Token** malicioso.
    
3. **Manipulación del Payload:** En el cuerpo (_payload_) del token, el atacante introduce y autofirma los detalles del usuario objetivo que desea suplantar (por ejemplo, el correo `john@email.com`).
    
4. **Inyección y Despliegue:** El atacante envía este token manipulado en la aplicación web.
### Impacto del Ataque:

Si el sistema acepta el token falsificado por falta de validaciones internas de entrada (_input validation_):

- El atacante logra **suplantar por completo** la cuenta de la víctima (en este caso, el usuario John).
    
- Obtiene acceso completo a la información privada del perfil: métodos de autenticación del usuario, historial de pagos, vehículos registrados en la cuenta y cualquier otro dato sensible expuesto en la aplicación.
## 3. Conclusión y Mitigación General del Curso

El flujo general de vulnerabilidades en estos entornos se resume en:

> **Regla de Oro de la Seguridad en OIDC:** Si no se implementa una **validación estricta de entradas** en el backend y el sistema no es capaz de detectar parámetros o tokens manipulados (_tampered tokens_), cualquier flujo de OIDC puede ser completamente comprometido.