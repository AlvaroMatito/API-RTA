-------------
## Reconocimiento (API Reconnaissance)

El reconocimiento es la inspección o exploración del objetivo. En el caso de las APIs, no buscamos botones visuales, sino **Endpoints** (rutas específicas) y los métodos que aceptan.

### 1. ¿Qué buscamos recolectar?

- **Endpoints:** Las rutas de la API (ej: `/api/v1/users`).
- **Métodos HTTP:** Saber si aceptan `GET`, `POST`, `PUT`, `DELETE`, etc. (En la transcripción aparece como "STP methods").
- **Tipos de datos:** ¿Acepta JSON, XML, o parámetros en la URL?
- **Parámetros ocultos:** Variables que no son obvias pero que el servidor procesa.
### 2. Técnicas Principales de Descubrimiento

#### A. Crawling (Rastreo)

Consiste en navegar por las rutas conocidas para encontrar pistas sobre otras rutas ocultas.

- **Archivos de configuración:** Revisar el archivo `robots.txt` o el `sitemap.xml`. Estos archivos suelen listar rutas que el dueño del sitio no quiere que los buscadores indexen, lo que las convierte en objetivos interesantes.
- **Archivos JavaScript:** Analizar los archivos `.js` del frontend. Los desarrolladores suelen dejar ahí las llamadas `fetch()` que revelan las rutas de la API interna.
#### B. Fuzzing (Pruebas de fuerza bruta inteligente)

El _fuzzing_ consiste en enviar entradas inesperadas o aleatorias a los "puntos de inserción" para ver cómo reacciona el sistema.

- **Fuzzing de rutas:** Probar variaciones en la URL. Si existe `/api/v1`, probamos `/api/v2` o `/api/v3`.
- **Fuzzing de nombres:** Probar palabras comunes como `/admin`, `/login`, `/register`, `/config`, o incluso letras simples (`/a`, `/b`) para descubrir rutas no documentadas.
- **Análisis de Patrones:** Si descubrimos que la API sigue un patrón (ej: `/user/get_data`), podemos deducir y probar otros como `/user/delete_data` o `/admin/get_all_data`.
#### C. Análisis de Identificadores y Sesiones

No solo se "fuzzean" las URLs, también los elementos que mantienen la sesión:

- **Cookies y Session IDs.**
- **JWT (JSON Web Tokens):** Aunque suelen estar firmados, se pueden analizar para entender qué información contienen.
- **El objetivo:** Si la seguridad está mal configurada, cambiar estos valores podría permitirnos **ganar acceso como otro usuario**.