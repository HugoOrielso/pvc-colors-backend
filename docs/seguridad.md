# Modelo de amenazas y datos personales

Análisis inicial de diseño para B1, B3, B5 y B9. Los riesgos se estimaron por revisión del código. No se probaron en ejecución.

## Flujo de datos

```mermaid
flowchart LR
    subgraph U["Dispositivo del usuario"]
        B["Visitante o personal"]
    end
    subgraph A["Aplicación PVC Colors"]
        F["Next.js"]
        E["API Express"]
    end
    subgraph D["Persistencia"]
        P[("PostgreSQL")]
    end
    subgraph T["Proveedores"]
        W["Wompi"]
        R["Resend"]
        C["Cloudinary"]
    end
    B -->|"Credenciales, carrito y datos de contacto"| F
    F -->|"Cookies de sesión o datos de compra"| E
    E -->|"Usuarios, clientes, órdenes y facturas"| P
    E -->|"Preparación de pago"| W
    W -->|"Evento firmado"| E
    E -->|"Consulta de contacto"| R
    E -->|"Imágenes de catálogo"| C
```

## Matriz CIA

| Activo | Confidencialidad | Integridad | Disponibilidad |
| --- | --- | --- | --- |
| Cuentas, cookies y claves JWT | Alta | Alta | Alta |
| Datos de contacto y documento del comprador | Alta | Alta | Media |
| Órdenes, facturas y estado de pagos | Alta | Alta | Alta |
| Stock y precios | Media | Alta | Alta |
| Imágenes y contenido público | Baja | Media | Media |

## STRIDE y riesgo inicial

Probabilidad e impacto van de 1 (bajo) a 3 (alto). El producto es la prioridad estimada, sujeta a verificación.

| Categoría | Escenario | P × I | Control observado o acción pendiente |
| --- | --- | --- | --- |
| Suplantación | Identidad de personal o de proveedor no válida | 2 × 3 = 6 | JWT firmados y firma del webhook. Verificar rechazo y vigencia. [Sesión](../src/utils/auth/auth.utils.ts), [Wompi](../src/controllers/wompi/wompi.controller.ts). |
| Manipulación | Alteración de precios o cantidades en una compra | 2 × 3 = 6 | El servidor consulta precio y stock y valida la entrada. Verificar consistencia ante pagos concurrentes. [Checkout](../src/controllers/payments/payments.controller.ts). |
| Repudio | Disputa sobre un cambio de permisos o acceso a datos personales | 2 × 2 = 4 | Pendiente evidencia de auditoría y correlación de eventos. |
| Divulgación | Exposición de datos del comprador en la consulta pública de facturas | 3 × 3 = 9 | El servicio carga el cliente y devuelve la orden. Revisar autorización y reducir la respuesta pública a los campos imprescindibles. [Consulta](../src/services/public/invoices/getInvoiceByInvoiceNumber.service.ts). |
| Denegación de servicio | Saturación de recursos con solicitudes o archivos | 2 × 2 = 4 | Express y Multer tienen límites de tamaño. Falta verificar límites de tráfico y controles sobre contenido. [Subidas](../src/middleware/uploads.middleware.ts). |
| Elevación de privilegios | Alta de personal con un rol que excede el autorizado | 3 × 3 = 9 | La ruta de alta carece de control de acceso. Restringir el alta y la asignación de roles y alinear la API con el menú. [Rutas de autenticación](../src/router/private/auth.routes.ts). |

## Validación y tratamiento de datos

- Zod valida contratos de entrada y Prisma construye consultas estructuradas a PostgreSQL. Multer limita las imágenes de producto a 5 MiB por archivo en el middleware revisado. Quedan pendientes pruebas negativas y evidencia de filtrado de tipo, inspección de contenido y codificación de salidas en los flujos aplicables. [Esquemas](../src/schemas) y [archivos](../src/middleware/uploads.middleware.ts).
- **Personal.** Nombre, correo, rol y credenciales para autenticación y operación del panel. **Compradores.** Nombre, correo, teléfono, documento y dirección para procesar pedidos, pagos y entregas. **Contacto.** Nombre, correo, teléfono y mensaje para responder consultas. [Datos persistidos](../prisma/schema.prisma) y [contacto](../src/controllers/emails/sendContactEmail.controller.ts).
- Los términos del frontend mencionan el tratamiento y los derechos del titular. El checkout presenta texto de aceptación. Queda por verificar la política y el aviso aprobados, el registro de autorización, los plazos de conservación y un procedimiento verificable para consulta, actualización y supresión. El alcance de GDPR depende de si se atienden usuarios de la UE.

## Mapeo OWASP Top 10 (B2)

Se usa la edición 2025. Las diez categorías aplican al alcance de la tienda y su API. [OWASP Top 10:2025](https://top10.owasp.org/2025/).

| Categoría | Control observado o evidencia pendiente |
| --- | --- |
| A01 Control de acceso | Middleware de roles en productos y líneas. Revisar el alta de cuentas y la consulta pública de facturas. [Middleware](../src/middleware/auth.middleware.ts). |
| A02 Configuración | Orígenes permitidos en Express y cookies seguras en producción. Verificar TLS y revisión de configuración en el ambiente evaluado. [Servidor](../src/server.ts). |
| A03 Cadena de suministro | Dependencias fijadas con el lockfile. Falta reporte SCA y revisión del proceso de publicación de imágenes. [Lockfile](../pnpm-lock.yaml). |
| A04 Criptografía | bcrypt y firma de JWT. Falta acreditar cifrado autenticado de datos y gestión de claves. [Utilidades de sesión](../src/utils/auth/auth.utils.ts). |
| A05 Inyección | Zod y consultas estructuradas con Prisma en los flujos revisados. Faltan pruebas negativas. [Esquemas](../src/schemas). |
| A06 Diseño inseguro | Modelo STRIDE anterior. Falta incorporar criterios de autorización y minimización de datos a la aceptación de cambios. |
| A07 Autenticación | JWT con vencimiento y comprobación del estado del usuario al iniciar y renovar sesión. Verificar limitación de intentos. [Controlador](../src/controllers/auth/auth.controller.ts). |
| A08 Integridad de software y datos | Se verifica la firma del webhook de pago. Falta evidencia de verificación de la procedencia de imágenes de despliegue. [Webhook](../src/controllers/wompi/wompi.controller.ts). |
| A09 Registro y alertas | Hay mensajes de error del servidor. Falta auditoría con eventos de seguridad y alertas. [Controlador de sesión](../src/controllers/auth/auth.controller.ts). |
| A10 Condiciones excepcionales | El webhook agrupa cambios en una transacción. Verificar estados y consistencia cuando fallen la base, el proveedor o una solicitud concurrente. [Webhook](../src/controllers/wompi/wompi.controller.ts). |
