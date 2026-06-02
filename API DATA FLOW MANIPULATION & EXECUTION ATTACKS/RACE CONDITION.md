-------
## 1. Fundamentos de las Condiciones de Carrera 

Una **Condición de Carrera** (_Race Condition_) es un fallo de lógica e infraestructura que ocurre cuando un sistema informático, API o aplicación web intenta ejecutar múltiples hilos o procesar peticiones simultáneas sobre un recurso compartido, asumiendo erróneamente que las operaciones se realizarán de manera estrictamente secuencial.

Si el _backend_ recibe hilos concurrentes que acceden a los mismos datos exactamente al mismo tiempo y no está configurado de forma robusta para controlar la concurrencia, el orden de ejecución de las operaciones se vuelve impredecible. Esto altera el flujo lógico del software y provoca comportamientos anómalos o vulnerabilidades de lógica de negocio.

## 2. Analogía en Sistemas de Archivos y Mitigación mediante Mutex

Para comprender la raíz matemática y lógica del problema, se puede analizar el comportamiento de un sistema de archivos nativo (como un sistema operativo Linux):

### El Escenario de Conflicto

Supongamos que existen dos procesos de edición de texto independientes (por ejemplo, los editores `nano` y `vi`) que intentan acceder y modificar un único archivo compartido (denominado `abc.txt`) en el mismo instante temporal.

Sin controles de concurrencia, ambos procesos abren el recurso simultáneamente. Si ambos aplican cambios y guardan el archivo, la persistencia de los datos dependerá exclusivamente del orden de milisegundos con el que el sistema operativo procese los bloques de escritura. El último proceso en escribir sobrescribirá por completo y de forma destructiva las modificaciones realizadas por el primero.

### Mecanismo de Defensa: El MUTEX (Exclusión Mutua)

Para evitar estas colisiones de datos, los sistemas operativos y de desarrollo emplean primitivas de sincronización denominadas **MUTEX** (_Mutual Exclusion Token_ o Token de Exclusión Mutua):

> **Principio del Mutex:** Cuando un proceso solicita interactuar con un recurso compartido, se le asigna y bloquea un componente lógico (Mutex). Mientras este token permanezca activo y asignado a ese proceso, ninguna otra aplicación o hilo del sistema puede acceder ni modificar el recurso. Los hilos secundarios quedan retenidos en una cola de espera hasta que el token se libere formalmente, garantizando la integridad de las operaciones lineales.

## 3. Condiciones de Carrera en Aplicaciones Web y APIs

Trasladado al entorno de las APIs y aplicaciones web modernas, este fenómeno se explota combinando ráfagas de peticiones concurrentes con análisis de tiempos de respuesta (_timing-based attacks_). Su objetivo es subvertir las reglas de negocio para obtener beneficios ilegítimos (como aplicar cupones de descuento ilimitados, realizar compras gratuitas o duplicar saldos).

### Caso Práctico: Explotación de Cupones de Único Uso (`uni`)

Consideremos una lógica de negocio en una plataforma de comercio electrónico diseñada bajo el siguiente algoritmo secuencial para validar un código de descuento de un solo uso llamado `uni`:

1. **Paso de Verificación:** La API consulta la base de datos para comprobar el estado del cupón: `¿El código "uni" ya ha sido utilizado?`.
    
2. **Paso de Aplicación:** Si la respuesta es falsa (`False`), el sistema aplica la deducción económica al carrito del usuario.
    
3. **Paso de Persistencia:** El sistema actualiza la base de datos cambiando el estado del cupón a verdadero (`True`), marcándolo como consumido.

### La Ventana de Oportunidad (Race Window)

Aunque la secuencia parece lógica, existe una pequeña ventana de tiempo (un intervalo crítico de **1 o 2 milisegundos**) entre el momento en que se ejecuta la verificación (Paso 1) y el momento en que el estado se actualiza en la base de datos (Paso 3). El proceso de explotación se aprovecha de este desfase temporal:

- **El Ataque Concurrente:** El atacante envía una ráfaga masiva y simultánea de peticiones idénticas exigiendo aplicar el código `uni`.
    
- **La Falla de Sincronización:** Si dos o más peticiones impactan contra el _endpoint_ exactamente dentro del mismo margen de milisegundos, el hilo de procesamiento de cada petición ejecutará de forma paralela la fase de verificación. Como la base de datos aún no se ha actualizado al estado ocupado, **todas las peticiones concurrentes recibirán una confirmación válida (`False`)**.

**Resultado del Ataque:** El sistema aprueba el descuento en cada una de las peticiones concurrentes antes de que el primer hilo logre escribir el bloqueo en la base de datos. Como consecuencia, el usuario logra aplicar múltiples veces un beneficio programado para un único uso, alterando la contabilidad financiera de la aplicación.

# 1. DEMO Condición de Carrera Bancaria

El análisis de vulnerabilidades mediante ataques de concurrencia permite evidenciar fallos graves en la integridad lógica de las APIs financieras. Un escenario clásico consiste en subvertir el control de saldos durante los procesos de transferencia de fondos entre cuentas.

### Definición del Entorno de Pruebas

El laboratorio cuenta con dos cuentas de usuario inicializadas con los siguientes estados financieros:

- **Cuenta de Origen (Admin):** Balance inicial de **$89,209.99**.
    
- **Cuenta de Destino (User Test):** Balance inicial de **$64,250.00**.

### El Vector de Ataque Programado

Para forzar el error de concurrencia, se implementa un script de automatización que opera bajo las siguientes fases técnicas:

1. **Extracción de Identidad:** El script captura de forma automatizada el token de autenticación (_Bearer/Session Token_) de la cuenta del administrador.
    
2. **Almacenamiento en Variable:** El token se guarda en memoria para firmar las solicitudes de la API de forma legítima.
    
3. **Ráfaga Concurrente:** En lugar de ejecutar una transferencia secuencial lineal, el script ordena el envío masivo e inmediato de **10 peticiones concurrentes** idénticas, cada una exigiendo la transferencia de una suma aproximada de **$90,000.00** hacia la cuenta de destino.

## 2. Análisis del Impacto Logístico en el Balance

Bajo condiciones de programación segura, la API procesaría la primera solicitud de la ráfaga, validaría que la cuenta dispone de fondos suficientes ($89,209.99 $\ge$ $90,000.00 es falso, por lo que requeriría un balance ligeramente menor o un reajuste), restaría el dinero y dejaría la cuenta origen en cero o saldo residual. Las 9 peticiones simultáneas restantes deberían ser denegadas inmediatamente con un código de error de tipo `400 Bad Request` por fondos insuficientes.

Sin embargo, debido a la falta de mecanismos de bloqueo de concurrencia, los hilos de ejecución colisionan dentro de la ventana de tiempo del backend, provocando resultados inesperados:

### Resultados Cuantitativos del Primer Intento:

- **Saldo de Origen tras la ráfaga:** Queda fijado de forma anómala en **$83,099.99**.
    
- **Saldo de Destino:** Se incrementa sutilmente reflejando un balance parcial, pero no se transfiere la totalidad esperada de forma coherente debido a restricciones temporales y colisiones de escritura en el microsegundo de impacto.

### Resultados Cuantitativos del Segundo Intento (Re-explotación):

Al limpiar el entorno y relanzar el script concurrente una segunda vez sobre los nuevos balances, la asincronía vuelve a manifestarse:

- **Balance de Origen de partida:** $83,099.99.
    
- **Balance de Origen final:** $85,609.99.
    
- **Efecto de la Colisión:** Se genera una variación y desajuste de aproximadamente **$30,000.00** de forma descontrolada. El sistema procesa los débitos de forma caótica, sumando y restando valores basados en lecturas de saldo desactualizadas que se cruzan entre los hilos activos.

## 3. Conclusión de la Vulnerabilidad de Concurrencia

Este comportamiento errático de los balances financieros confirma que la API padece una vulnerabilidad crítica de lógica de negocio por condición de carrera.

Al no implementar mecanismos de exclusión mutua o transacciones atómicas con aislamiento estricto en el gestor de bases de datos, las peticiones paralelas leen el saldo disponible de forma simultánea antes de que los hilos anteriores consoliden la deducción del dinero.

Como resultado, la consistencia de los datos se rompe por completo, permitiendo eludir controles de saldo y posibilitando la clonación, evaporación o transferencia fraudulenta de capitales dentro del sistema.