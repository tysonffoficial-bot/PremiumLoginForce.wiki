# ⚙️ Guía de Configuración (`config.yml`)

El archivo `config.yml` de **PremiumLoginForce (v9.0.0-hybrid.beta2)** es la espina dorsal de la suite Zero Trust. Permite ajustar desde almacenamiento cifrado hasta defensas adaptativas y reglas de cuatro ojos (*Dual-Control*).

---

## 📌 Índice de Secciones Principales
1. [Base de Datos y Almacenamiento](#-1-almacenamiento-y-base-de-datos-storage)
2. [Protección OP & 2FA](#-2-protección-de-operadores-y-2fa)
3. [Jerarquía de Permisos y Grupos (LuckPerms)](#-3-jerarquía-de-seguridad-y-escudo-de-contraseñas)
4. [Perfiles de Seguridad (Security Profiles)](#-4-perfiles-de-seguridad-security-profiles)
5. [Motor Zero Trust (Step-Up, Dual-Control & Passkeys)](#-5-motor-zero-trust-step-up-dual-control--passkeys)
6. [Sincronización de Red (Redis Network Sync)](#-6-sincronización-de-red-redis-network-sync)
7. [SOC & Respuesta Automática (Playbooks & Incidents)](#-7-consola-soc-y-playbooks-de-respuesta)
8. [Archivo `config.yml` Completo](#-8-archivo-configyml-completo)

---

## 🗄️ 1. Almacenamiento y Base de Datos (`storage`)
Admite `YAML`, `SQLITE`, `MYSQL` y `MARIADB`.  
* **Mirror local:** Aunque uses MySQL o MariaDB, el plugin conserva un espejo local en `YAML` para garantizar la operabilidad *Fail-Closed* si cae la red.
* **Cifrado estricto:** El tráfico remoto exige TLS verificado (`require-verified-tls-for-remote: true`) y las contraseñas de la base de datos se encriptan con **AES-256-GCM**.

## 🛡️ 2. Protección de Operadores y 2FA (`security.op-protection`)
* `fail-closed: true` ➔ Si el puente de autenticación o la base de datos no responden, los operadores **no pueden ingresar**.
* `ip-authentication.only-new-ip-requires-2fa: true` ➔ Si el jugador conecta desde una IP ya verificada y recordada, no se le pide 2FA de nuevo salvo que su perfil lo exija.
* `totp-window: 1` ➔ Limita la ventana de códigos TOTP al periodo estricto para evitar ataques de réplica (*Replay Attacks*).

## 👑 3. Jerarquía de Seguridad y Escudo de Contraseñas
Integración profunda mediante *Reflection* con **LuckPerms**:
* Ningún miembro del Staff puede administrar contraseñas, 2FA o congelar a otro usuario de igual o mayor peso (*weight*).
* Los grupos `owner`, `developer` y `community-manager` están blindados por defecto.

## 📊 4. Perfiles de Seguridad (`security-profiles`)
Asigna niveles de rigor según el grupo del jugador:
* **`critical`:** Exige 2FA en cada sesión, clave en cada sesión, máximo 6 IPs recordadas (expiran en 7 días) y alertas automáticas por cada login.
* **`staff-high` / `staff`:** Equilibrio entre seguridad y accesibilidad.
* **`default`:** Perfil estándar para jugadores convencionales.

## 🔐 5. Motor Zero Trust (`zero-trust`)
* **Step-Up Authentication:** Pausa la ejecución de comandos peligrosos (`/op`, `/stop`, `/lp`, `/plf`, etc.) hasta que el usuario confirme su identidad con `/2fa <código>` o Passkey.
* **Dual-Control (Four-Eyes):** Operaciones destructivas (`/stop`, `/op`, `/plf lockdown on`) requieren la solicitud de un administrador y la **aprobación de un segundo administrador distinto**.
* **Passkeys (WebAuthn):** Verificación mediante firmas criptográficas ES256/P-256 (Huella/FaceID).

## 🌐 6. Sincronización de Red (`network-sync`)
Permite conectar servidores Paper mediante Redis:
* Todos los paquetes Redis viajan firmados con **HMAC**, marca de tiempo (*timestamp*) y **nonce** para evitar ataques de inyección o réplica.

## 🚨 7. Consola SOC y Playbooks de Respuesta
* **SOC & Adaptive Defense:** Captura incidentes en tiempo real y categoriza el riesgo (LOW, MEDIUM, HIGH, CRITICAL).
* **Playbooks:** Ejecuta respuestas automatizadas (Crear incidente, Lockdown, Kick) ante alertas como cuentas señuelo (*Honey Accounts*) o desplazamientos imposibles (*Impossible Travel*).

---

## 📜 8. Archivo `config.yml` Completo

```yaml
# ============================================================================
# PremiumLoginForce 9.0.0 — AXELITY ZERO TRUST NETWORK EDITION
# PremiumLogin 1.1 / Paper 1.21.x / Java 21
# ============================================================================

language: es_ES

startup:
  banner:
    enabled: true
  self-test:
    argon2: false

storage:
  mode: "YAML"
  instance-id: "axelity-survival"
  table-prefix: "plf_"

  connection:
    connect-timeout-ms: 5000
    socket-timeout-ms: 10000

  security:
    require-tls-for-remote: true
    require-verified-tls-for-remote: true

  mysql:
    host: "127.0.0.1"
    port: 3306
    database: "premiumloginforce"
    username: "plf"
    password: "CAMBIA_ESTA_PASSWORD"
    password-encrypted: ""
    ssl: true
    verify-server-certificate: true

  mariadb:
    host: "127.0.0.1"
    port: 3306
    database: "premiumloginforce"
    username: "plf"
    password: "CAMBIA_ESTA_PASSWORD"
    password-encrypted: ""
    ssl: true
    verify-server-certificate: true

  sqlite:
    file: "database/premiumloginforce.db"

messages:
  prefix: "&8[&x&0&0&E&5&F&F&lP&x&1&9&D&8&F&F&lR&x&3&2&C&B&F&F&lE&x&4&B&B&E&F&F&lM&x&6&4&B&1&F&F&lI&x&7&D&A&4&F&F&lU&x&9&6&9&7&F&F&lM&x&A&F&8&A&F&F&lL&x&C&8&7&D&F&F&lO&x&E&1&7&0&F&F&lG&x&F&F&6&3&F&F&lI&x&F&F&4&D&E&8&lN&x&F&F&3&7&D&1&lF&x&F&F&2&1&B&A&lO&x&F&F&0&B&A&3&lR&x&F&F&0&0&9&0&lC&x&F&F&0&0&7&A&lE&8] &r"
  overrides: {}

general:
  force-login:
    allow-offline-queue: true
    join-delay-ticks: 40
    join-retries: 3
    retry-delay-ticks: 20
    kick-after-force: false

audit:
  enabled: true
  include-full-ip: false
  max-size-mb: 5
  keep-files: 7
  remote-anchor:
    enabled: false
    interval-minutes: 60

privacy:
  mask-ip-in-messages: true

ui:
  titles:
    enabled: true
    fade-in: 8
    stay: 45
    fade-out: 12
  sounds:
    enabled: true
    new-ip: "block.note_block.pling"
    password-ok: "block.note_block.harp"
    success: "entity.player.levelup"
    denied: "block.anvil.land"

security:
  alert-permission: "premiumloginforce.alerts"

  hardening:
    minimum-posture-score: 70
    fail-enable-on-self-test-error: true
    auto-lockdown-below-minimum: false

  risk-engine:
    weights:
      lockdown: 20
      new-ip: 45
      locked: 20
      missing-2fa: 25
      hook-unknown: 15
      logged-out: 10
      trusted-ip-discount: 15
      healthy-session-discount: 10

  op-protection:
    enabled: true
    protect-operators: true
    protect-permission: "premiumloginforce.protected"
    fail-closed: true
    require-registered-account: true

    ip-authentication:
      only-new-ip-requires-2fa: true
      import-premiumlogin-ip: true
      remember-verified-ips: true
      max-remembered-ips: 12
      trusted-ip-expiry-days: 90

    require-totp: true
    require-premiumlogin-first: true
    join-check-delay-ticks: 40

    session-guard:
      period-ticks: 100

    totp-issuer: "Axelity"
    totp-window: 1
    enrollment-expires-seconds: 600

    self-enrollment:
      enabled: true
      allow-when-2fa-required: true
      allow-all: false
      permission: "premiumloginforce.2fa.self"

    max-2fa-attempts: 5
    lockout-seconds: 120
    max-lockout-seconds: 1800

    backup-codes:
      enabled: true
      count: 10

    enrollment-output:
      show-to-command-sender: false
      show-to-target-player: true
      show-recovery-codes-to-command-sender: false
      console-may-view-secret: false
      console-may-view-recovery-codes: false

    restrictions:
      movement: true
      interact: true
      chat: true

backups:
  retention: 12
  auto:
    enabled: true
    interval-minutes: 360

security-administration:
  protect-read-operations: true
  permissions:
    override: "premiumloginforce.security.override"
    target-immunity: "premiumloginforce.security.immune"
  group-protection:
    enabled: true
    provider: "LUCKPERMS"
    deny-same-or-higher-weight: true
    fail-closed-if-provider-unavailable: true
    console-bypasses-protection: true
    protected-groups:
      - "owner"
      - "developer"
      - "community-manager"
    fallback-weights:
      owner: 1000
      developer: 900
      community-manager: 800
      staff: 600
      media: 300
      axelity: 250
      vibora: 200
      cobra: 100
      default: 0

password-administration:
  enabled: true
  permissions:
    manage: "premiumloginforce.password.manage"
    override: "premiumloginforce.password.override"
    target-immunity: "premiumloginforce.password.immune"

  group-protection:
    enabled: true
    provider: "LUCKPERMS"
    deny-same-or-higher-weight: true
    fail-closed-if-provider-unavailable: true
    console-bypasses-protection: true
    protected-groups:
      - "owner"
      - "developer"
      - "community-manager"
    fallback-weights:
      owner: 1000
      developer: 900
      community-manager: 800
      staff: 600
      media: 300
      axelity: 250
      vibora: 200
      cobra: 100
      default: 0

  policy:
    min-length: 10
    max-length: 64
    require-uppercase: true
    require-lowercase: true
    require-digit: true
    require-symbol: false
    disallow-player-name: true
    blocked-passwords:
      - "password"
      - "password123"
      - "contraseña"
      - "123456789"
      - "qwerty123"
      - "minecraft"
      - "axelity123"

  generated-password:
    length: 20

  behavior:
    allow-never-joined: false
    allow-create-registration: false
    revoke-trusted-ips-after-change: true
    logout-after-change: true
    force-change-after-admin-set: false

security-profiles:
  enabled: true
  provider: "LUCKPERMS"
  default-profile: "default"
  fail-closed-if-provider-unavailable: true
  fallback-profile-when-provider-unavailable: "critical"
  group-to-profile:
    owner: "critical"
    developer: "critical"
    community-manager: "staff-high"
    staff: "staff"
    media: "media"
  profiles:
    critical:
      protected: true
      critical-account: true
      require-2fa: true
      require-2fa-every-session: true
      require-password-every-session: true
      trusted-ip-expiry-days: 7
      max-trusted-ips: 6
      require-emergency-approval-on-new-ip: true
      alert-every-successful-login: true
      device-signal-weight: 20
    staff-high:
      protected: true
      critical-account: true
      require-2fa: true
      require-2fa-every-session: true
      require-password-every-session: true
      trusted-ip-expiry-days: 14
      max-trusted-ips: 8
      require-emergency-approval-on-new-ip: false
      alert-every-successful-login: true
      device-signal-weight: 15
    staff:
      protected: true
      critical-account: false
      require-2fa: true
      require-2fa-every-session: false
      require-password-every-session: false
      trusted-ip-expiry-days: 30
      max-trusted-ips: 10
      require-emergency-approval-on-new-ip: false
      alert-every-successful-login: false
      device-signal-weight: 10
    media:
      protected: false
      critical-account: false
      require-2fa: false
      require-2fa-every-session: false
      require-password-every-session: false
      trusted-ip-expiry-days: 60
      max-trusted-ips: 8
      require-emergency-approval-on-new-ip: false
      alert-every-successful-login: false
      device-signal-weight: 5
    default:
      protected: false
      critical-account: false
      require-2fa: false
      require-2fa-every-session: false
      require-password-every-session: false
      trusted-ip-expiry-days: 90
      max-trusted-ips: 12
      require-emergency-approval-on-new-ip: false
      alert-every-successful-login: false
      device-signal-weight: 0

trusted-device:
  enabled: true
  auto-trust-after-2fa: true
  max-devices-per-user: 8
  expiry-days: 90
  challenge-on-device-change: false
  alert-on-new-device-signal: true

sessions:
  enabled: true
  heartbeat-seconds: 5
  history-retention-days: 30
  max-history-per-user: 30
  bind-to-ip-fingerprint: true
  close-on-security-revoke: true

emergency-approval:
  enabled: true
  default-required: false
  request-expires-seconds: 300
  required-approvals: 1
  allow-console: true
  allow-self-approval: false
  permission: "premiumloginforce.approval.manage"

network-sync:
  enabled: false
  mode: "REDIS"
  server-name: "survival"
  channel: "premiumloginforce:v8:security"
  shared-secret: "CAMBIA_ESTE_SECRETO_LARGO_Y_UNICO"
  shared-secret-encrypted: ""
  redis:
    host: "127.0.0.1"
    port: 6379
    username: ""
    password: ""
    password-encrypted: ""
    database: 0
    ssl: false
    connect-timeout-ms: 4000
    reconnect-seconds: 5
  security:
    max-clock-skew-seconds: 45
    replay-cache-seconds: 180
    max-seen-nonces: 10000
    max-message-bytes: 32768
    verify-tls-hostname: true
    require-tls-for-remote: false
    allowed-servers: []
  events:
    lockdown: true
    revoke: true
    session-revoke: true
    password-change: true

key-rotation:
  enabled: true
  minimum-days-between-rotations: 30
  keep-encrypted-snapshot: true
  archive-audit-before-rotation: true

critical-alerts:
  enabled: true
  permission: "premiumloginforce.critical"
  groups:
    - "owner"
    - "developer"
    - "community-manager"
  users: []
  events:
    login-success: true
    new-ip: true
    new-device-signal: true
    recovery-code-used: true
    password-admin-change: true
    approval-pending: true

security-operations:
  incidents:
    enabled: true
    capture-critical-logins: true
    dedupe-seconds: 30
    max-records: 2000

  adaptive-defense:
    enabled: true
    mode: "ALERT_ONLY"
    high-risk-threshold: 80
    critical-risk-threshold: 95
    high-action: "ALERT_ONLY"
    critical-action: "ALERT_ONLY"
    response-cooldown-seconds: 60

  maintenance:
    suppress-automatic-containment: true

  reports:
    redact-secrets: true
    include-masked-ip: true
    directory: "reports"

deployment:
  mode: "AUTO"

zero-trust:
  step-up:
    enabled: true
    scope: "PROTECTED"
    grace-seconds: 120
    session-auth-counts-as-step-up: true
    execute-pending-command: true
    protect-gui-actions: true
    message: "&b&lPremiumLoginForce &8» &eComando sensible. Confirma con &f/2fa <codigo> &eo &f/plf passkey auth&e."
    protected-commands:
      - "/op"
      - "/deop"
      - "/stop"
      - "/restart"
      - "/reload"
      - "/rl"
      - "/whitelist"
      - "/plugins"
      - "/paper"
      - "/execute"
      - "/function"
      - "/schedule"
      - "/sudo"
      - "/give"
      - "/setblock"
      - "/fill"
      - "/lp"
      - "/luckperms"
      - "/plogin"
      - "/forcelogin"
      - "/forceloginall"
      - "/plfpassword"
      - "/plf lockdown"
      - "/plf keys rotate"
      - "/plf 2fa reset"
      - "/plf password"
      - "/plf freeze"
      - "/plf unfreeze"
      - "/plf breakglass generate"
      - "/plf configintegrity sign"
      - "/plf network"
      - "/plf storage migrate"
      - "/plf web token"

  dual-control:
    enabled: true
    scope: "CRITICAL"
    required-distinct-approvers: 2
    ttl-seconds: 180
    commands:
      - "/stop"
      - "/op"
      - "/deop"
      - "/plf lockdown on"
      - "/plf keys rotate"
      - "/plf 2fa reset"

  account-freeze:
    kick-message: "&c&lCUENTA CONGELADA\n\n&7Esta cuenta fue bloqueada por seguridad.\n&7Contacta con un administrador autorizado."

  break-glass:
    code-count: 6
    elevation-minutes: 10

  distributed-rate-limit:
    enabled: true
    max-attempts: 10
    window-seconds: 60

  signed-sessions:
    ttl-seconds: 900

  timeline:
    enabled: true
    max-events-per-user: 200

  password-history:
    enabled: true
    remember: 5
    argon2:
      memory-kib: 32768
      iterations: 2
      parallelism: 1

  passkeys:
    enabled: false
    rp-id: "localhost"
    origin: "https://localhost:8765"
    public-url: "https://localhost:8765"
    ticket-seconds: 180
    max-credentials: 8
    require-user-verification: true
    risk-if-missing-on-critical: false
    missing-risk: 15

  geo-risk:
    enabled: false
    max-plausible-kmh: 1000
    minimum-distance-km: 500
    impossible-travel-risk: 45
    anomaly-minutes: 60
    provider:
      url-template: ""
      latitude-field: "latitude"
      longitude-field: "longitude"
      region-field: "country"
      connect-timeout-ms: 1500
      read-timeout-ms: 2000

  honey-accounts:
    enabled: false
    accounts: []
    kick-message: "&cAccess denied."

  playbooks:
    enabled: true
    kick-message: "&cSecurity response activated."
    event-map:
      HONEY_ACCOUNT: "canary-compromise"
      IMPOSSIBLE_TRAVEL: "high-risk-login"
      STEPUP_FAILURE: "stepup-abuse"
    definitions:
      canary-compromise:
        actions: ["CREATE_INCIDENT", "LOCKDOWN", "KICK"]
      high-risk-login:
        actions: ["CREATE_INCIDENT"]
      stepup-abuse:
        actions: ["CREATE_INCIDENT"]

  config-integrity:
    enabled: false
    lockdown-on-failure: false
    files:
      - "config.yml"
      - "critical-alerts.yml"
      - "web.yml"
      - "reconnect.yml"
      - "single-session.yml"

standalone-auth:
  enabled: true
  minimum-password-length: 10
  maximum-password-length: 128
  max-attempts: 5
  lockout-seconds: 300
  timeout-seconds: 120
  require-2fa-for-all: false
  require-2fa-for-staff: true
  issuer: "Axelity Network"
  two-factor:
    enabled: true
    bypass:
      enabled: false
      uuids: []