-----
## 1. Concepto de Manipulación de Parámetros (Parameter Tampering)

La **Manipulación de Parámetros** (_Parameter Tampering_) es una vulnerabilidad de lógica de negocio que se fundamenta en la modificación ilícita de los datos intercambiados entre el cliente y el servidor. Este vector de ataque se produce cuando el _backend_ de una aplicación web o API confía ciegamente en los datos enviados desde el navegador o dispositivo del usuario sin realizar una verificación de integridad del lado del servidor.

### Puntos de Inyección Habituales

Los atacantes interceptan y alteran los parámetros de control del cliente a través de múltiples canales de entrada de datos:

- **Query Strings (Cadenas de consulta):** Parámetros expuestos directamente en la barra de direcciones URL (ej. `?precio=100`).
    
- **Campos Ocultos de Formularios (Hidden Fields):** Elementos HTML invisibles para el usuario común pero modificables en el código fuente (ej. `<input type="hidden" name="price" value="100">`).
    
- **Cookies:** Valores de estado almacenados en el navegador que controlan variables de sesión o preferencias de facturación.
    
- **Cuerpos de Petición (Payloads):** Estructuras de datos JSON o XML enviadas en peticiones HTTP de tipo `POST` o `PUT`.

Al alterar estos valores antes de que la solicitud llegue al servidor, el atacante subvierte la lógica interna y las reglas de negocio de la aplicación.

## 2. Escenario Práctico: Fraude en Aplicaciones de Comercio Electrónico (E-Commerce)

Esta vulnerabilidad es especialmente frecuente y crítica en plataformas de comercio rápido (_quick commerce_) y tiendas virtuales, donde el flujo de transacciones gestiona directamente precios, costes de envío e impuestos.

Si una API de carrito de compras está mal diseñada, delegará el control del precio al cliente en lugar de consultar el coste real de forma aislada en su base de datos interna de productos.

### Escenario A: Manipulación previa a la adición del carrito

1. Un usuario selecciona un artículo de alto valor (por ejemplo, una taza de café premium tasada en $100).
    
2. Antes de confirmar la acción en la interfaz, se intercepta la petición de adición al carrito mediante un proxy de prueba.
    
3. El atacante sobrescribe el parámetro del precio, cambiando el valor original de **$100** a **$1** o **$0**.
    
4. Se transmite la solicitud modificada al servidor. Si el _backend_ procesa la petición y añade el artículo al carrito reflejando el coste de $1, la vulnerabilidad queda confirmada, permitiendo al atacante proceder directamente al pago con el precio fraudulento.

### Escenario B: Manipulación durante la fase de Checkout (Caja)

En caso de que la plataforma cuente con validaciones básicas que impidan alterar el coste inicial en el carrito, el ataque puede redirigirse hacia la fase final de facturación (_checkout_).

Al iniciar la pasarela de pago, el sistema calcula el desglose final, sumando variables dinámicas:

- **Precio del producto:** $100
- **Gastos de envío (Shipping):** $10
- **Impuestos (Taxes):** $5
- **Monto total de facturación:** $115

```
// Petición JSON original enviada a la pasarela de pago
{
  "cart_id": "98432",
  "total_billing": 115.00,
  "shipping_fee": 10.00
}
```

- **La Inyección en la Transacción:** El atacante intercepta la solicitud HTTP final de confirmación de pago y altera el objeto JSON del _payload_, modificando el parámetro del total acumulado a un valor arbitrario inferior (por ejemplo, reduciendo **$115.00** a **$1.15** o **$11.50**).
    
- **Impacto del fallo de lógica:** Si el código de la API procesa el cobro bancario basándose únicamente en el valor del parámetro `total_billing` enviado en la petición en lugar de recalcular la suma de forma aislada en el servidor, la transacción se aprueba por la cantidad fraudulenta, consolidando la adquisición del bien por una fracción de su costo real.

# DEMO

Un aspecto avanzado de la **Manipulación de Parámetros** implica el descubrimiento y abuso de funciones o variables que no están expuestas de forma visible en la interfaz gráfica de usuario, pero que siguen activas en el código de la aplicación.

A menudo, los desarrolladores implementan parámetros específicos para pruebas en entornos de desarrollo (como códigos de descuento de prueba o mecanismos para anular precios) y olvidan eliminarlos o deshabilitarlos al desplegar la API en entornos de producción.

### Análisis del Código Fuente (Page Source) y Ficheros JavaScript

El método para descubrir estos componentes latentes se basa en la auditoría del lado del cliente:

- **Inspección de comentarios HTML:** Revisión del código fuente de la página en busca de anotaciones de desarrollo o variables ocultas (`<input type="hidden">`).
    
- **Análisis de archivos JS (`.js`):** Análisis detallado de los scripts de JavaScript del _frontend_. Estos ficheros suelen contener de forma inadvertida:
    
    - Rutas y endpoints alternativos de la API.
        
    - Credenciales incrustadas o tokens de pruebas.
        
    - Lógica de negocio oculta o condicionales que controlan descuentos, privilegios o pasarelas de pago.

## 2. Inyección de Parámetros Ocultos

Una vez identificado un parámetro oculto o un código especial mediante la fase de reconocimiento, se puede forzar su inclusión dentro de una petición HTTP legítima para beneficiarse de sus propiedades en el _backend_.

### Caso Práctico: Adquisición de Activos con Descuento Forzado

Imaginemos una funcionalidad de compra de un vehículo (por ejemplo, un Ford F-150 con un coste de **$25,000**) donde la cuenta del usuario dispone de un balance limitado de **$64,500**.

1. **Intercepción de la Transacción:** Al hacer clic en el botón de compra, se intercepta la solicitud HTTP `POST` antes de que sea procesada por la pasarela de la API.
    
2. **Inyección de la Variable Descubierta:** Si la petición original solo transmite parámetros estándar como el identificador del producto (`vehicle_id`) y el método de pago, el atacante manipula el cuerpo de la solicitud agregando el parámetro oculto descubierto en el código JavaScript (por ejemplo, un código de descuento crítico como `discount_code: "C99"`).

```
// Petición original manipulada mediante la adición del parámetro oculto
{
  "vehicle_id": "Ford-F150",
  "payment_method": "balance",
  "discount_code": "C99"
}
```

3. **Procesamiento de la Lógica Subvertida:** Si el _backend_ de la API reconoce el parámetro inyectado pero no valida si el usuario tiene derecho a aplicarlo o si el código sigue vigente para producción, ejecuta la reducción del coste asociada (por ejemplo, aplicando una rebaja drástica de $24,750).
    
- **Impacto en el balance:** La transacción se procesa exitosamente cobrando un importe residual de únicamente **$250**. Al completarse la operación, el balance del usuario se reduce sutilmente de $64,500 a $64,250, consolidando la adquisición del activo de forma fraudulenta gracias a la falta de control de parámetros en el servidor.