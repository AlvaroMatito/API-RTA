--------
En la arquitectura de aplicaciones web y APIs modernas, la persistencia de la información es un componente crítico. Los datos se almacenan de manera centralizada en sistemas gestores de bases de datos. Uno de los enfoques más extendidos es el uso de bases de datos relacionales basadas en **SQL** (_Structured Query Language_ o Lenguaje de Consulta Estructurado).

Debido a que contienen información sensible (como credenciales de acceso, registros financieros o datos personales), estas bases de datos constituyen un objetivo primario para vectores de ataque que buscan comprometer la seguridad del sistema.

## 2. Mecanismo de Ataque: Inyección SQL (SQLi)

La **Inyección SQL (SQLi)** es una vulnerabilidad crítica que se produce en la capa del _backend_ cuando la aplicación web o API no valida ni sanitiza adecuadamente los datos suministrados por el usuario antes de incorporarlos a una consulta SQL dinámica.

> **Principio Operativo:** El atacante introduce caracteres de control sintáctico o instrucciones SQL en los campos de entrada de la aplicación. Al no existir validación, el backend concatena esta entrada directamente, provocando que el motor de la base de datos interprete los datos del usuario como instrucciones lógicas ejecutables.

### Consecuencias Directas de la Vulnerabilidad

- **Manipulación de Sentencias:** Alteración de la lógica booleana original de las consultas para eludir mecanismos de autenticación o restricciones de acceso.
    
- **Ejecución de Comandos Arbitrarios:** Capacidad para invocar funciones nativas del motor de la base de datos o interactuar con el sistema de archivos subyacente.
    
- **Ejecución Remota de Código (RCE):** En escenarios críticos donde el proceso de la base de datos cuenta con privilegios elevados, la ejecución de ciertas queries maliciosas puede derivar en la toma de control total del servidor (_Remote Code Execution_).

## 3. Flujo de una Consulta Normal vs. Comprometida

### Flujo Normal

Bajo una operación legítima, una consulta está diseñada para aislar parámetros específicos de búsqueda dentro de tablas predeterminadas. Por ejemplo, una consulta estructurada estándar para filtrar por categoría:

```
SELECT * FROM productos WHERE categoria = 'entrada_usuario';
```

### Flujo Comprometido (Ataque)

Cuando un atacante introduce una instrucción maliciosa utilizando técnicas como el operador `UNION`, se fuerza la vinculación de dos sentencias independientes de manera simultánea.

Si la entrada del usuario es manipulada para inyectar un comando que extraiga credenciales, la consulta resultante en el backend adopta una estructura similar a la siguiente:

```
SELECT * FROM productos WHERE categoria = 'id' UNION SELECT username, password FROM users --';
```

Al introducir el delimitador de comentario (como `--` o `#`, según el motor de la base de datos), el resto de la consulta original definida por la aplicación es completamente ignorada por el analizador sintáctico.

**Resultado del ataque:** El backend procesa la solicitud fraudulenta, extrae los nombres de usuario junto a sus contraseñas asociadas desde la tabla de usuarios, y devuelve los datos resultantes al _frontend_, exponiendo la información confidencial en la interfaz del cliente.

## 4. Clasificación General de los Tipos de SQLi

Las inyecciones SQL se categorizan formalmente en tres tipologías principales según el canal utilizado por el atacante para enviar la carga útil (_payload_) y la forma en que se extraen u observan los datos comprometidos:

|**Categoría Macro**|**Subtipos Comunes**|**Descripción Operativa**|
|---|---|---|
|**In-band** _(Dentro de banda)_|• Basadas en Errores (_Error-based_)<br><br>  <br><br>• Basadas en `UNION` (_Union-based_)|El atacante utiliza el mismo canal de comunicación tanto para lanzar el ataque como para recolectar los resultados, los cuales se reflejan directamente en la respuesta web.|
|**Inferential / Blind** _(Ciega)_|• Basadas en Contenido (_Boolean-based_)<br><br>  <br><br>• Basadas en Tiempo (_Time-based_)|No se muestran datos ni errores en la pantalla. El atacante reconstruye la información realizando preguntas de lógica booleana y analizando los cambios en la respuesta o los retardos en el tiempo de respuesta del servidor.|
|**Out-of-band** _(Fuera de banda)_|Dependientes de funciones específicas del motor|Se recurre a este método cuando los resultados no se muestran en la aplicación y se fuerza al servidor a realizar peticiones externas (como consultas DNS o HTTP) hacia un servidor controlado por el atacante para exfiltrar los datos.|
# DEMO SQLi

Para identificar si un parámetro dentro de una API o aplicación web es vulnerable a la inyección SQL, se sigue un proceso metodológico de pruebas basado en la alteración de la sintaxis esperada.

### Flujo de Trabajo Técnico (Intercepción de Tráfico)

1. **Captura de la Solicitud:** Se utiliza un proxy de intercepción (como _Burp Suite_) para capturar la petición HTTP legítima generada por funciones de la interfaz, por ejemplo, un buscador de usuarios (`user search`).
    
2. **Aislamiento en Herramientas de Pruebas:** La solicitud capturada se transfiere a un módulo de repetición de peticiones (_Repeater_) para manipular los parámetros de entrada de forma aislada y controlada.
### Inyección de Caracteres de Control (Prueba de la Comilla Simple)

El método fundamental para descubrir una vulnerabilidad SQLi consiste en romper la cadena de texto (_string_) de la consulta mediante la introducción de una **comilla simple (`'`)**.

- **Comportamiento Vulnerable:** Si el backend concatena el carácter directamente sin sanitizarlo, la comilla desequilibra la sintaxis interna de la consulta mapeada, forzando un error de base de datos.
    
- **Información de Depuración (Debug):** Al provocar intencionadamente un fallo sintáctico, los motores de bases de datos mal configurados devuelven errores descriptivos en la respuesta HTTP (ej. _Operational Error / Unrecognized Token_).
    

> **Importancia del Mensaje de Error:** Estos mensajes de error exponen información crítica del backend, revelando la estructura exacta de la consulta, los nombres de las columnas involucradas y la lógica del mapa de la base de datos:
> 
> ```
> SELECT ID, username, email, password_hash FROM user WHERE username LIKE '...';
> ```

## 2. Explotación Mediante Payloads Tautológicos (`OR 1=1`)

Una vez confirmada la vulnerabilidad a través del error sintáctico, se pueden emplear técnicas de explotación básicas para alterar las condiciones lógicas de la base de datos.

### El Principio de la Tautología

Las sentencias basadas en condiciones lógicas del tipo `OR 1=1` se conocen como tautologías porque siempre evalúan como verdaderas (_True_), independientemente de que la primera condición de búsqueda se cumpla o no.

```
-- Estructura interna modificada por el payload
SELECT ID, username, email, password_hash FROM user WHERE username = 'test' OR 1=1 --';
```

### Mecanismo de Codificación (URL Encoding)

Las aplicaciones y APIs web modernas aceptan y procesan de forma nativa datos codificados. Al realizar la inyección de forma manual en herramientas de intercepción, los caracteres especiales y espacios deben convertirse a formato **URL Encode** para asegurar que el servidor web transporte el _payload_ de forma íntegra hasta el intérprete SQL del backend.

- **Resultado del Ataque:** Al volverse verdadera toda la cláusula de filtrado (`WHERE`), el motor de la base de datos omite cualquier restricción de usuario y realiza un volcado completo de los registros de la tabla (_database dump_), exponiendo masivamente nombres de usuario, correos electrónicos y hashes de contraseñas de cuentas ajenas.
## 3. Enumeración de Columnas Mediante el Operador `UNION`

Para ejecutar ataques avanzados (como la extracción de datos de tablas completamente distintas a la de la consulta original), se requiere el uso del operador `UNION`. Este operador actúa como un nexo de unión que combina los resultados de dos o más sentencias `SELECT` en un único conjunto de resultados.

### Reglas Estrictas de la Inyección `UNION`

Para que una consulta que utiliza el operador `UNION` sea válida y no rompa el flujo de ejecución, se deben cumplir obligatoriamente dos condiciones técnicas:

1. La consulta inyectada debe tener **exactamente el mismo número de columnas** que la consulta original.
    
2. Los tipos de datos de las columnas correspondientes deben ser compatibles entre sí.
### Determinación Dinámica del Número de Columnas

Dado que un atacante habitualmente desconoce la estructura interna de la tabla afectada, se realiza un proceso de adivinación estructurada o fuerza bruta sintáctica inyectando valores numéricos correlativos (`1, 2, 3, 4...`):

- **Prueba Exitosa (Ejemplo con 4 columnas):**

    ```
    UNION SELECT 1, 2, 3, 4 --
    ```
    
Si la aplicación responde correctamente y muestra los valores numéricos reflejados en la respuesta web, significa que la consulta original selecciona exactamente **cuatro columnas**.
    
- **Prueba Fallida (Ejemplo con 5 columnas):**
    
    ```
    UNION SELECT 1, 2, 3, 4, 5 --
    ```
    
Si se introduce un número incorrecto de columnas (por exceso o por defecto), el motor de la base de datos arroja un error inmediato indicando que los lados izquierdo y derecho del operador `UNION` no poseen la misma cantidad de elementos.