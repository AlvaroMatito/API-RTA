------
## 1. Arquitectura y Funcionamiento de GraphQL

**GraphQL** es un lenguaje de consultas y un entorno de ejecución (_runtime_) para APIs diseñado para optimizar la comunicación entre el cliente y el servidor. A diferencia de las arquitecturas REST tradicionales, que dependen de múltiples endpoints fijos, GraphQL opera centralizadamente a través de un **único endpoint**.

### Componentes Clave del Flujo de Trabajo

- **Servidor GraphQL:** Actúa como la capa intermedia que recibe todas las solicitudes del cliente de manera unificada.
    
- **Entorno de Ejecución en Tiempo de Realización (_Runtime Executor_):** Es el componente encargado de parsear, validar y ejecutar las consultas recibidas. Interactúa directamente con las fuentes de datos subyacentes (bases de datos, servicios internos o APIs de terceros) para recopilar la información exacta solicitada y estructurar la respuesta que se enviará de vuelta al usuario.

## 2. Inyección en Parámetros de GraphQL

El hecho de que GraphQL utilice un lenguaje de consultas propio no lo exime de sufrir vulnerabilidades de inyección. Estos fallos de seguridad se presentan cuando los argumentos o parámetros integrados dentro de una consulta de GraphQL se procesan de forma insegura.

> **El Vector de Vulnerabilidad:** Si las variables o argumentos enviados por el usuario hacia el endpoint de GraphQL no son sometidos a procesos estrictos de **sanitización y validación**, el motor interpretará los caracteres de control como parte de la lógica operativa.

### Consecuencias de una Inyección en GraphQL

Al alterar la estructura sintáctica de los campos o argumentos de la query, un atacante puede manipular el comportamiento del _runtime executor_ para lograr:

- **Ejecución de Comandos:** Forzar al servidor a procesar instrucciones no autorizadas.
    
- **Control de Acceso Ilegítimo:** Modificar los parámetros de búsqueda para evadir restricciones de nivel de objeto o de usuario, ganando acceso a recursos protegidos.
    
- **Exfiltración de Datos Sensitive:** Manipular los argumentos de los campos para extraer registros confidenciales almacenados en las bases de datos de respaldo que de otro modo estarían fuera de su alcance o privilegios.