-----
## Interacción y Pruebas Prácticas

En esta demostración se utiliza una "máquina de atacante" para interactuar con aplicaciones web que exponen endpoints de **REST** y **GraphQL**.
### 1. El Proceso de Autorización (REST)

Para interactuar con la mayoría de las APIs, primero necesitamos "permiso". El video muestra dos métodos comunes:

- **Basic Auth:** Usuario y contraseña simples.
- **Token-based Auth:** Uso de claves de API o Tokens generados.

**El flujo de la demo:**

1. Se registra una cuenta nueva en el endpoint `/register`.
2. Se realiza un login para obtener un **Access Token**.
3. Este token es el que permite "abrir las puertas" de los demás endpoints.
### 2. Análisis del Botín: JWT (JSON Web Tokens)

Una vez obtenido el token, un auditor de seguridad lo analiza en herramientas como **`jwt.io`**.

- **¿Qué buscamos en el token?**
    
    - **Claims (Reclamaciones):** ¿El token dice que soy administrador (`admin: true`)? ¿Aparece mi email?
    - **Expiration (Expiración):** ¿Cuánto tiempo dura este token antes de caducar?
    - **Algorithm:** ¿Qué algoritmo se usó para firmarlo? (Si es débil, podría intentarse un ataque).
### 3. Escenarios de Pruebas

- **White Box Testing (Caja Blanca):** Cuando tenemos acceso total a la documentación y endpoints identificados.
- **Gray Box Testing (Caja Gris):** Cuando tenemos acceso parcial o credenciales de usuario básico para intentar escalar privilegios.
### 4. Demo de GraphQL: El Poder de la Introspección

En la demo de GraphQL, se muestra cómo extraer información sensible que no debería ser pública, como **hashes de contraseñas**.
#### A. La Query de Introspección (Para listar el esquema)

Como pediste, aquí tienes la query estándar que se usa en la demo para "volcar" (dump) el esquema y ver qué tipos de datos existen (como `users` o `vehicles`):

GraphQL

```
query {
  __schema {
    types {
      name
      kind
      description
    }
  }
}
```

_Con esta consulta, el servidor te confiesa todos los objetos que tiene definidos._
#### B. Query para Listar Datos (Usuarios y Privilegios)

En el video, el atacante ejecuta una consulta para ver quién es administrador y obtener hashes. Se vería así:

GraphQL

```
query {
  users {
    id
    username
    email
    isAdmin
    passwordHash
  }
}
```

#### C. Modificación de la Query (Ejemplo de Vehículos)

Si descubres que existe un tipo llamado `vehicles` mediante la introspección, simplemente cambias el objeto:

GraphQL

```
query {
  vehicles {
    id
    model
    licensePlate
    ownerId
  }
}
```