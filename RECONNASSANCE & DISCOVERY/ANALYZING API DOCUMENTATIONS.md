-----
## Análisis de Documentación (API Documentation)

Si la fase de reconocimiento fue exitosa, es probable que hayamos encontrado un archivo o una interfaz de documentación. Esta contiene las reglas exactas de cómo funciona el sistema.
### 1. El Estándar: OpenAPI y Swagger

Históricamente, las APIs eran difíciles de entender porque cada desarrollador las documentaba a su manera.

- **Swagger (2011):** Fue la primera herramienta popular para definir guías estandarizadas sobre cómo documentar rutas, métodos y tipos de datos.
- **OpenAPI Specification (OAS):** Es la evolución y el estándar actual ("el upgrade de Swagger"). Es un lenguaje que describe toda la API: qué parámetros acepta, qué tipo de autenticación usa y qué errores devuelve.
- **Swagger UI:** Es la interfaz visual que permite a los humanos leer el archivo de OpenAPI e incluso **probar las peticiones** directamente desde el navegador.
### 2. Herramientas de Interacción: Postman

**Postman** es la herramienta líder para interactuar con APIs. En el contexto de seguridad, nos interesan dos funciones:

- **Postman Collections (Colecciones):** Son grupos de peticiones ya configuradas. Un auditor puede importar una colección y tener acceso instantáneo a todos los puntos de interacción de la API, incluyendo la autenticación.
- **Proxy de Tráfico:** Postman permite actuar como un "proxy", capturando el tráfico que sale de una aplicación para analizar cómo se envían los datos realmente.
- **Workflows Automatizados:** Permite crear pruebas que se ejecutan una tras otra para verificar comportamientos complejos.
### 3. El "Tesoro" de GraphQL: Introspección

En las APIs de **GraphQL**, la documentación suele estar "viva" dentro de la propia API.

- **Punto de Introspección:** Es un endpoint especial que permite al cliente preguntar: _"Oye, ¿cuál es tu estructura?"_.
- **Schema Dump:** Mediante una consulta de introspección, un atacante o auditor puede descargar (dump) el esquema completo. Esto revela todos los objetos, campos y relaciones de la base de datos, lo cual es información crítica para encontrar vulnerabilidades.
### 4. ¿Qué buscamos en la documentación como Pentesters?

Al analizar estos documentos, un auditor de seguridad busca:

- **Endpoints no protegidos:** Rutas que no mencionan requisitos de autenticación.
- **Parámetros sensibles:** Campos como `is_admin`, `role`, `debug` o `password_reset_token`.
- **Tipos de datos:** Si un campo espera un número, podemos probar a enviarle texto o código malicioso (_fuzzing_).
- **Estructura de respuestas:** Entender qué datos devuelve el sistema para buscar **excesos de exposición de información**.