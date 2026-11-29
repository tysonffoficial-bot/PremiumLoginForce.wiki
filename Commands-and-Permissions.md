# 📜 Comandos y Permisos

Esta página contiene la referencia oficial de todos los comandos, alias y nodos de permisos de **PremiumLoginForce (v9.0.0-hybrid.beta2)**.

---

## 👤 1. Comandos de Autoservicio y Jugador

Estos comandos permiten a los jugadores interactuar con la suite de seguridad, configurar su propio 2FA o ingresar en modo independiente (*Standalone*).

| Comando | Alias | Descripción | Permiso por Defecto |
| :--- | :--- | :--- | :--- |
| `/register <pass> <pass>` | — | Registra una nueva cuenta (Solo en modo Standalone). | Todos (`true`) |
| `/login <password>` | `/l` | Inicia sesión localmente (Solo en modo Standalone). | Todos (`true`) |
| `/changepassword <old> <new>` | — | Cambia la contraseña actual (Solo modo Standalone). | Todos (`true`) |
| `/logout` | — | Cierra la sesión activa local. | Todos (`true`) |
| `/2fa setup` | `/twofactor`, `/plf2fa` | Inicia la auto-inscripción 2FA (TOTP / Google Authenticator). | `premiumloginforce.2fa.self` |
| `/2fa <código>` | — | Completa el desafío 2FA o Step-Up ingresando un token. | Todos (`true`) |
| `/2fa cancel` | — | Cancela un proceso de auto-inscripción 2FA pendiente. | `premiumloginforce.2fa.self` |
| `/2fa status` | — | Muestra el estado de tu protección 2FA y perfil. | Todos (`true`) |
| `/2fa recovery` | — | Genera nuevos códigos de recuperación de emergencia. | Requiere Step-Up |
| `/plfgui [jugador]` | `/securitygui`, `/authgui` | Abre el Security Center interactivo. | OP / `premiumloginforce.gui` |
| `/plf passkey <enroll\|auth>` | `/plf passkeys` | Inicia la inscripción o elevación mediante Passkeys / WebAuthn. | Jugadores Protegidos |
| `/plf recovery <status\|codes>` | — | Centro de recuperación personal para cuentas protegidas. | Jugadores Protegidos |

---

## 🛡️ 2. Comandos de Administración de Seguridad (`/plf`)

El comando raíz `/plf` (o `/premiumloginforce`) engloba la administración de la suite Zero Trust.

### 🔍 Diagnóstico e Inspección

| Comando | Descripción | Permiso Requerido |
| :--- | :--- | :--- |
| `/plf status <jugador>` | Muestra el estado de autenticación, IP y seguridad de un jugador. | `premiumloginforce.status` |
| `/plf doctor` | Realiza una verificación completa de salud criptográfica, almacén y hooks. | OP / `premiumloginforce.admin` |
| `/plf posture` | Evalúa el índice de seguridad del servidor (Puntuación 0-100 y recomendaciones). | OP / `premiumloginforce.admin` |
| `/plf selftest` | Ejecuta pruebas criptográficas en tiempo real (AES-256-GCM, HMAC, Argon2id). | OP / `premiumloginforce.admin` |
| `/plf risk <jugador>` | Muestra el informe de evaluación del *Risk Engine* para un usuario. | `premiumloginforce.security.manage` |
| `/plf profile <jugador>` | Muestra el perfil de seguridad resuelto (Protected, Critical, 2FA, etc.). | `premiumloginforce.security.manage` |
| `/plf report <jugador> [export]` | Genera o exporta un informe de seguridad redactado en formato archivo. | `premiumloginforce.report.manage` |
| `/plf timeline <jugador> [limite]` | Muestra la línea de tiempo histórica de eventos de seguridad de una cuenta. | `premiumloginforce.timeline.view` |

### ⛔ Control de Accesos y Bloqueos

| Comando | Descripción | Permiso Requerido |
| :--- | :--- | :--- |
| `/forcelogin <jugador>` | Obliga a un jugador conectado (o en cola offline) a re-autenticarse. | OP / `premiumloginforce.force` |
| `/forceloginall` | Fuerza la re-autenticación de todos los jugadores conectados. | OP / `premiumloginforce.force.all` |
| `/plogin <jugador>` | Aprueba el paso de contraseña administrativamente (requiere 2FA si aplica). | `premiumloginforce.login.others` |
| `/plf lockdown <on\|off>` | Activa o desactiva el cierre de emergencia total en la red. | OP / `premiumloginforce.security.manage` |
| `/plf freeze <jugador> [motivo]` | Congela totalmente una cuenta (impide conexiones en toda la red). | `premiumloginforce.freeze.manage` |
| `/plf unfreeze <jugador>` | Descongela una cuenta previamente bloqueada. | `premiumloginforce.freeze.manage` |
| `/plf revoke <jugador>` | Revoca inmediatamente las sesiones activas, tokens e IPs confiables. | `premiumloginforce.security.manage` |

### 🔑 Gestión de 2FA, IPs y Credenciales

| Comando | Descripción | Permiso Requerido |
| :--- | :--- | :--- |
| `/plf 2fa enroll <jugador>` | Fuerza el inicio de inscripción 2FA para un jugador. | `premiumloginforce.security.manage` |
| `/plf 2fa reset <jugador>` | Elimina y resetea el 2FA / TOTP asignado a una cuenta. | `premiumloginforce.security.manage` |
| `/plf 2fa backup <jugador>` | Regenera y muestra los códigos de recuperación para un jugador. | `premiumloginforce.security.manage` |
| `/plf trustip <jugador> [ip]` | Añade manualmente una IP a la lista de confianza de un jugador. | `premiumloginforce.security.manage` |
| `/plf untrustip <jugador> <ip\|all>` | Elimina una o todas las IPs confiables registradas. | `premiumloginforce.security.manage` |
| `/plfpassword <set\|generate\|expire>` | Administra contraseñas sin revelar credenciales en texto plano. | `premiumloginforce.password.manage` |

---

## 💻 3. Comandos de Infraestructura, SOC y Operaciones

| Comando | Descripción | Permiso Requerido |
| :--- | :--- | :--- |
| `/plf web <status\|start\|stop\|token rotate>` | Controla el panel de administración HTTPS y sus tokens de acceso. | Solo Consola / `premiumloginforce.web.manage` |
| `/plf incident <list\|show\|ack\|close\|purge>` | Gestiona los incidentes de seguridad en el Security Operations Center (SOC). | `premiumloginforce.incident.manage` |
| `/plf operation <list\|approve\|deny>` | Gestiona solicitudes que requieren autorización *Dual-Control* (cuatro ojos). | `premiumloginforce.operation.approve` |
| `/plf breakglass <generate\|use\|revoke>` | Genera o utiliza códigos de recuperación de emergencia *Break-Glass*. | `premiumloginforce.breakglass.manage` |
| `/plf backup <create\|verify\|restore>` | Crea, verifica o restaura copias de seguridad cifradas `.plfb`. | `premiumloginforce.security.manage` |
| `/plf keys <status\|rotate>` | Inspecciona la salud del Key Vault o rota las claves maestras. | `premiumloginforce.keys.manage` |
| `/plf network <status\|reload\|test>` | Administra el estado de sincronización Redis en redes Multiserver. | `premiumloginforce.network.manage` |
| `/plf integrity <sign\|verify>` | Verifica o firma digitalmente los archivos de configuración críticos YAML. | `premiumloginforce.integrity.manage` |
| `/plf maintenance <on\|off>` | Activa o desactiva ventanas de mantenimiento de seguridad. | `premiumloginforce.maintenance.manage` |
| `/plf playbook run <nombre> <jugador>` | Ejecuta un libro de jugadas de respuesta automática ante amenazas. | `premiumloginforce.playbook.manage` |
| `/plf reload` | Recarga las configuraciones, lenguajes e integraciones del plugin. | OP / `premiumloginforce.admin` |

---

## 🛡️ 4. Jerarquía de Permisos e Inmunidad (LuckPerms)

PremiumLoginForce incluye un sistema de protección jerárquica para evitar que miembros del Staff de menor rango afecten a cuentas superiores.

### 🌟 Permisos Especiales de Jerarquía

* **`premiumloginforce.security.immune`**  
  Hace que la cuenta sea **completamente inmune** a modificaciones administrativas de 2FA, congelamientos, reseteo de contraseñas o revocación de IPs por parte de otros jugadores.
  
* **`premiumloginforce.security.override`**  
  Permiso de superusuario. Permite saltarse la protección de jerarquía e inmunidad.  
  > ⚠️ **ADVERTENCIA:** Otorgar este permiso únicamente a la consola o a los propietarios del servidor.

* **`premiumloginforce.critical`**  
  Marca la cuenta como perfil crítico. Exige automáticamente verificaciones 2FA estrictas, alertas en Discord/SMTP e inspección continua de IP.

* **`premiumloginforce.stepup.required`**  
  Fuerza la elevación mediante *Step-Up Auth* al ejecutar comandos sensibles como `/op`, `/lp`, `/stop` o `/plf`, incluso si la cuenta no tiene OP.

---

## 📦 5. Permiso Wildcard (Superusuario)

Si deseas otorgar control total de la suite a un rol de administración en LuckPerms:

```yaml
premiumloginforce.*