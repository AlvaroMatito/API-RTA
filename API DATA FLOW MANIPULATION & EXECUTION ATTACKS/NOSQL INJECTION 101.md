-------
## NoSQL 

No todos los sistemas de almacenamiento de datos dependen del paradigma relacional basado en SQL. Existen tecnologías englobadas bajo el término **NoSQL** (como **MongoDB**), las cuales prescinden del uso de tablas, filas y el lenguaje estructurado de consultas convencional.

- **Estructura de Datos:** MongoDB organiza y almacena la información mediante formatos basados en objetos o pares de **clave-valor** (_key-value pairs_).
    
- **Formato de Intercambio:** Las peticiones e instrucciones dirigidas a la base de datos se estructuran utilizando notaciones de objetos, específicamente en formato **JSON** / **BSON**.

## 2. Inyección NoSQL (NoSQLi)

De manera homóloga a las vulnerabilidades SQLi, las bases de datos NoSQL sufren vectores de ataque por inyección cuando las entradas proporcionadas por usuarios externos no se filtran ni se validan antes de ser procesadas por el motor de la base de datos.

> **Mecanismo de Explotación:** El atacante altera la lógica de la consulta enviando un _payload_ malicioso estructurado directamente en formato JSON. Este código puede ser inyectado tanto en la clave como en el valor de los parámetros de la solicitud HTTP recibida por la API o el backend.

### Caso Práctico: Elusión de Autenticación mediante Operadores

En un flujo de autenticación relacional estándar, se busca una coincidencia exacta entre el usuario y la contraseña. En MongoDB, si el backend toma un objeto JSON del usuario sin verificar si contiene operadores lógicos, la lógica de comparación puede subvertirse por completo.

#### Estructura de un Ataque con el Operador `$ne` (Not Equal)

Para bypassar un panel de inicio de sesión de administrador, se puede inyectar el operador condicional `$ne` (_No Igual a_).

- **Petición JSON Inyectada:**

```
{
  "username": "admin",
  "password": { "$ne": "contraseña_errónea_cualquiera" }
}
```

- **Evaluación en el Backend:** El motor de MongoDB interpreta el objeto e intenta buscar un registro cuyo nombre de usuario sea `admin` y cuya contraseña **no sea igual a** `"contraseña_errónea_cualquiera"`. Debido a que la contraseña real del administrador de la base de datos difiere de la cadena arbitraria enviada por el atacante, la condición lógica se evalúa como **verdadera** (_True_).
    
- **Resultado:** La consulta se ejecuta de manera exitosa, el backend valida la sesión y el atacante logra iniciar sesión de forma ilícita en la cuenta de administración sin conocer la clave legítima.

## 3. Clasificación y Tipologías de Inyección NoSQL

Los ataques de inyección NoSQL se clasifican de acuerdo con la metodología empleada para alterar la consulta y la forma de extraer la información exfiltrada:

|**Tipo de NoSQLi**|**Mecanismo Operativo**|
|---|---|
|**Boolean-based** _(Basadas en Booleans)_|Se evalúan expresiones que devuelven estados lógicos verdaderos o falsos. El atacante infiere la información analizando los cambios en la respuesta del servidor.|
|**Operator-based** _(Basadas en Operadores)_|Consiste en la manipulación directa de la estructura de la consulta mediante la inyección de operadores específicos del motor de base de datos (como `$ne`, `$gt`, `$or`).|
|**Regex-based** _(Basadas en Expresiones Regulares)_|Utiliza operadores de coincidencia de patrones (como `$regex`) para adivinar caracteres individuales (por ejemplo, tokens o contraseñas) de forma progresiva.|
|**Error-based** _(Basadas en Errores)_|Se fuerza al intérprete de la base de datos a generar un fallo de ejecución para que la información interna o los datos sensibles queden expuestos dentro del mensaje de error devuelto por la API.|
# DEMO NoSQL

El proceso de auditoría para identificar vulnerabilidades NoSQL en un endpoint estructurado sigue un flujo metodológico basado en el análisis de las respuestas del servidor ante formatos de datos inesperados.

### Flujo de Intercepción del Endpoint

- **Endpoint de Destino:** La evaluación se realiza sobre peticiones de tipo `POST` dirigidas a endpoints específicos de la API encargados del filtrado de datos (por ejemplo, `/api/users/filters`).
    
- **Análisis sintáctico inicial:** Al enviar datos genéricos o cadenas de texto planas en campos que el backend espera recibir como estructuras de objetos complejas, la aplicación devuelve errores sintácticos de validación:
    
    > _Ejemplo de error del sistema:_ `invalid filter format, an object adjacent string`
    

Este tipo de mensajes confirma que el backend procesa la entrada directamente como un objeto de consulta de base de datos, lo que abre la ventana de transferencia de estructuras de inyección.

## 2. Explotación Basada en Expresiones Regulares (`$regex`)

Una de las técnicas más potentes dentro de la inyección NoSQL es el uso de **expresiones regulares (Regex)**. En motores como MongoDB, el operador `$regex` permite realizar búsquedas basadas en coincidencia de patrones de texto en lugar de requerir cadenas exactas.

### Mecanismo de Abuso con `$regex`

Si el filtro del parámetro de búsqueda (`username`) acepta la inyección de objetos, se puede sustituir un valor de texto plano por un patrón de expresión regular.

- **Payload inyectado en el parámetro `username`:**

    ```
    {
      "username": { "$regex": "admin" }
    }
    ```
    
- **Comportamiento del Backend:** En lugar de buscar exclusivamente al usuario cuyo nombre sea exactamente `"admin"`, la base de datos evalúa y devuelve cualquier registro que **contenga** la subcadena `"admin"` en su interior.
    
- **Impacto del volcado:** Este método permite extraer múltiples cuentas simultáneamente (por ejemplo, `admin`, `superadmin`, `admin_test`), devolviendo toda la información sensible asociada a los registros coincidentes, como los identificadores (`id`), nombres de usuario, correos electrónicos y balances de cuentas.
    

## 3. Volcado Completo de Datos mediante Negación (`$ne`)

En escenarios donde el operador `$regex` se encuentre mitigado o filtrado por reglas de seguridad de la aplicación, se puede recurrir de forma alternativa a operadores de comparación lógica como `$ne` (_Not Equal_ / _No igual a_) para forzar la extracción total de la base de datos.

### Estructura del Payload de Extracción Universal

Para evadir por completo las restricciones del campo de búsqueda y obligar al backend a listar todos los usuarios del sistema, se introduce una condición de negación contra un valor inexistente o inverosímil:

```
{
  "username": { "$ne": "valor_aleatorio_inexistente" }
}
```