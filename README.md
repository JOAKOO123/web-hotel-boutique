web-hotel-boutique

Frontend de AndesStay / Hotel Boutique (DSY1107). Aplicación web en Angular 21 donde los clientes consultan habitaciones y gestionan sus reservas, y los administradores gestionan reservas, ocupación y la topología de RabbitMQ.

El login se hace con Amazon Cognito (IDaaS) usando OAuth 2.0 / OpenID Connect con Authorization Code + PKCE, y el JWT obtenido se envía en cada llamada al backend a través de API Gateway.

Stack
Angular 21 (standalone components, rutas con carga perezosa, signals)
oidc-client-ts para el flujo OIDC con Cognito
Chart.js para el panel de administración
Despliegue: Cloudflare Workers
Autenticación
El usuario pulsa Iniciar sesión y se le redirige al Hosted UI de Cognito (Authorization Code + PKCE).
Cognito vuelve a /auth/callback con un código; oidc-client-ts lo canjea por los tokens (ID token y access token).
auth-interceptor agrega Authorization: Bearer <JWT> a cada petición HTTP.
API Gateway valida el JWT (issuer, audience y expiración) antes de enviar la petición al BFF, que lo valida de nuevo.

Roles: el grupo de Cognito ADMIN da acceso al panel de administración (adminGuard); un usuario sin grupo es cliente.

Vistas
Ruta	Acceso	Descripción
/	Público	Inicio y habitaciones disponibles
/login, /auth/callback	Público	Inicio de sesión con Cognito
/reservations/new	Autenticado	Crear una reserva (calendario de disponibilidad)
/my-reservations	Autenticado	Reservas del usuario
/reservations	ADMIN	Listado de reservas, check-in, check-out y cancelación
/admin	ADMIN	Panel de administración
/admin/rooms	ADMIN	Estado de ocupación de las habitaciones
/admin/rabbitmq	ADMIN	Administración de colas, exchanges y bindings de RabbitMQ
Estructura
src/app/
  core/       auth (servicio, guards, interceptor, callback) y usuarios
  features/   home, auth/login, reservations, admin (dashboard, rooms-status, rabbitmq)
  layout/     header, footer y layout principal
  shared/     utilidades compartidas
Configuración

El archivo src/environments/environment.ts no se versiona. Copiar el ejemplo y completar los valores:

bash
cp src/environments/environment.example.ts src/environments/environment.ts
Campo	Uso
cognito.region, cognito.userPoolId	User Pool de Cognito
cognito.clientId	App client de Cognito (flujo Authorization Code)
cognito.domain	Dominio del Hosted UI de Cognito
bffApiUrl	En desarrollo, el BFF (http://localhost:8080). En la nube, la URL de API Gateway

El App client de Cognito debe tener registrados como callback URL <origen>/auth/callback y como sign-out URL <origen>/, tanto para http://localhost:4200 como para la URL desplegada.

Ejecutar y compilar

Requiere Node.js y npm.

bash
npm ci
npm start        # servidor de desarrollo en http://localhost:4200
npm run build    # build de producción en dist/web-hotel-boutique
npm test         # pruebas unitarias (Vitest)