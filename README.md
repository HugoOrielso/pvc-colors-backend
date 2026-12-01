# PVC Colors | Backend

API REST del comercio electrónico de pinturas PVC Colors. Sirve el catálogo y el contenido público, administra el inventario y los datos comerciales, autentica al personal y procesa pedidos y facturas mediante Wompi.

Repositorio complementario · [PVC Colors Frontend](https://github.com/HugoOrielso/pvc-colors-frontend)

## Arquitectura

```mermaid
flowchart LR
    F["Tienda y panel Next.js"] --> R["Rutas Express"]
    R --> M["Middleware: sesión, rol, entradas y archivos"]
    M --> C["Controladores"]
    R --> C
    C --> S["Servicios de negocio"]
    C --> P["Prisma"]
    S --> P
    P --> DB[("PostgreSQL")]
    C --> W["Wompi"]
    W -->|"Evento de pago firmado"| R
    C --> E["Resend"]
    S --> I["Archivos de imágenes y Cloudinary"]
```

Express 5 y TypeScript organizan la API por módulos. `src/index.ts` carga con dotenv, ejecuta la inicialización de datos y arranca el servidor. `src/server.ts` monta las rutas, procesa cookies y configura los orígenes permitidos. Los controladores coordinan las solicitudes y usan servicios o Prisma según el módulo. [Arranque](src/index.ts), [servidor](src/server.ts), [rutas](src/router), [middleware](src/middleware), [controladores](src/controllers) y [servicios](src/services).

Prisma 7 usa PostgreSQL mediante el adaptador `pg`. Una línea agrupa productos y cada producto relaciona presentaciones con precio y stock, imágenes, características y colores. Un cliente puede tener órdenes con ítems y una orden puede tener una factura. Los usuarios internos se almacenan en `User`, aparte de los compradores en `Customer`. [Esquema](prisma/schema.prisma), [migraciones](prisma/migrations) y [conexión](src/database/db.ts).

## Módulos y rutas principales

| Módulo | Rutas base | Responsabilidad |
| --- | --- | --- |
| Catálogo e inventario | `/api/public/lines`, `/api/public/products`, `/api/lines`, `/api/products` | Consulta pública y gestión interna de líneas, productos, variantes, stock e imágenes |
| Artículos y distribuidores | `/api/public/articles`, `/api/public/distributors`, `/api/articles`, `/api/distributors` | Contenido educativo y directorio comercial |
| Compra y facturación | `/api/checkout`, `/api/webhooks`, `/api/orders`, `/api/invoices`, `/api/public/invoices` | Registra la compra, procesa el pago y ofrece consultas de órdenes y facturas |
| Administración y contacto | `/api/auth`, `/api/admin/overview`, `/api/public/contact` | Sesión del personal, resumen del panel y envío de correo con Resend |

`POST /api/checkout/wompi` valida el pedido, consulta precios y stock en la base y prepara la orden y el enlace de pago. `POST /api/webhooks/wompi` verifica la autenticidad del evento de Wompi y actualiza la orden. Para un pago aprobado, el controlador comprueba el stock y registra la factura y el descuento de unidades dentro de una transacción. [Checkout](src/controllers/payments/payments.controller.ts) y [webhook](src/controllers/wompi/wompi.controller.ts).

## Autenticación

| Ruta | Comportamiento |
| --- | --- |
| `POST /api/auth/login` | Valida con Zod, consulta al usuario activo y verifica la contraseña con bcrypt. Emite JWT de acceso y renovación |
| `GET /api/auth/me` | Valida el token de acceso y devuelve los datos del usuario activo |
| `POST /api/auth/refresh` | Verifica el JWT de renovación y su hash almacenado, comprueba que el usuario sigue activo y vuelve a emitir los tokens |
| `POST /api/auth/logout` | Limpia las cookies y elimina el hash de renovación asociado cuando corresponde |
| `POST /api/auth/register` | Crea usuarios con contraseña hasheada. Su ruta está montada sin middleware de autenticación o rol. Esta asignación debe revisarse antes de presentar el RBAC como completo |

Las contraseñas usan bcrypt con factor de coste 10. Los JWT se firman con secretos independientes y los valores de vigencia por defecto son 15 minutos para acceso y 8 horas para renovación. Las cookies usan `HttpOnly` y `SameSite=Lax` y se marcan `Secure` en producción. La base guarda el hash SHA-256 del token de renovación. `requireAuth` admite el token de acceso en cookie o encabezado Bearer y devuelve `401` si la credencial falta o es inválida. `requireRole` compara el rol del token y devuelve `403` ante un rol insuficiente. [Rutas de sesión](src/router/private/auth.routes.ts), [controlador](src/controllers/auth/auth.controller.ts), [JWT y bcrypt](src/utils/auth/auth.utils.ts) y [middleware](src/middleware/auth.middleware.ts).

## Permisos efectivos

El esquema declara `ADMIN`, `OPERATOR` y `GERENT`. La validación de alta admite los dos primeros. La siguiente tabla describe los controles que aplica Express.

| Recurso | Control en API |
| --- | --- |
| Productos y líneas administrativas | Autenticación y rol `ADMIN` |
| Administración de distribuidores, cambios en artículos, órdenes, facturas y resumen del panel | Autenticación para los tres roles |
| Lecturas públicas de catálogo, artículos, distribuidores y consulta pública de factura | Acceso de visitante según la ruta |
| Checkout y webhook de Wompi | Checkout de invitado con validación de entradas. Webhook protegido por verificación del evento |

[Esquema de roles](prisma/schema.prisma), [validación de alta](src/schemas/auth/auth.schema.ts), [rutas administrativas](src/router/private) y [rutas públicas](src/router/public). Las restricciones del menú del frontend son independientes de esta matriz.

## Datos personales y activos críticos

El personal aporta nombre, correo y contraseña. El cliente aporta nombre, correo, teléfono, documento y dirección de entrega. Las órdenes y facturas vinculan la operación comercial con el comprador. Los activos críticos incluyen las cuentas internas, los datos personales, la base de órdenes y facturas, el inventario, los secretos JWT y las credenciales de las integraciones. [Modelos](prisma/schema.prisma) y [esquema del checkout](src/schemas/checkout/checkout.schema.ts).

## Ejecución local

Usa Node.js 22, pnpm y una instancia PostgreSQL con una base de desarrollo. Crea `.env` en la raíz del backend con valores propios.

```dotenv
PORT=4000
DATABASE_URL=postgresql://usuario:contraseña@localhost:5432/pvc_colors
ALLOWED_ORIGINS=http://localhost:3000
FRONTEND_URL=http://localhost:3000
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
RESEND_API_KEY=
```

Completa ambos secretos con valores independientes de desarrollo. El controlador de contacto inicializa Resend al cargar la API, así que el arranque requiere un valor para `RESEND_API_KEY`. Para enviar correos, usa una clave válida y configura `RESEND_FROM_EMAIL`. Para probar pagos configura `WOMPI_PRIVATE_KEY` y `WOMPI_EVENTS_SECRET`. Para imágenes configura `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` y `CLOUDINARY_API_SECRET` cuando uses Cloudinary. `UPLOAD_DIR` permite cambiar el directorio de archivos locales.

```bash
pnpm install --frozen-lockfile
pnpm prisma:generate
pnpm prisma:migrate:dev
pnpm dev
```

La API queda disponible en `http://localhost:4000/api` como prefijo de las rutas de la tabla. El arranque ejecuta la inicialización de [datos de desarrollo](src/database/seed.ts). Usa una cuenta de prueba autorizada para iniciar sesión desde el frontend. `pnpm build` y `pnpm start` ejecutan la compilación y el arranque del artefacto. [Scripts](package.json), [Dockerfile](dockerfile) y [configuración de Prisma](prisma.config.ts).

## Evidencia para el examen

Consulta la [lista de chequeo con los IDs del examen](docs/lista-examen.md), el [plan de calidad](docs/calidad.md) y el [modelo de amenazas y datos personales](docs/seguridad.md).

| Requisito | Evidencia y alcance |
| --- | --- |
| Aplicación ejecutable, REST, persistencia y módulos | Instrucciones de arranque, tabla de rutas, esquema y migraciones de este README |
| Autenticación, RBAC y validación | Código enlazado arriba. Como evidencia funcional faltan pruebas que registren `401` sin sesión, `403` con rol insuficiente y acceso con rol autorizado |
| Criptografía y tratamiento de datos | Se documentaron las contraseñas hasheadas, los JWT y los datos capturados. TLS desplegado, cifrado autenticado de un campo sensible y controles de privacidad requieren evidencia propia |
| Calidad, seguridad y entrega | El examen pide `docs/` con evidencias, checklist e informe PDF. El informe debe incluir SQA, ISO/IEC 25010, CMMI, métricas, pruebas y CI/CD, STRIDE y CIA, OWASP, SAST/DAST/SCA, auditoría, privacidad, licencias, ética y vigilancia tecnológica, con resultados y referencias por ítem |
