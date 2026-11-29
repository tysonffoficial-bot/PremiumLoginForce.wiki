<div align="center">

<img src="https://raw.githubusercontent.com/tysonffoficial-bot/PremiumLoginForce/main/assets/banner.png" alt="PremiumLoginForce Banner" width="100%">

# 🛡️ PremiumLoginForce Wiki
### *Zero Trust Identity & Enterprise Security Suite for Minecraft Networks*

[![Release](https://img.shields.io/badge/Release-v9.0.0--hybrid.beta2-blue?style=for-the-badge&logo=github&color=00b8d4)](https://github.com/tysonffoficial-bot/PremiumLoginForce)
[![Platform](https://img.shields.io/badge/Paper-1.21.x-cyan?style=for-the-badge&logo=papermc&color=1e293b)](https://papermc.io)
[![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&color=ea580c)](https://www.oracle.com/java/)
[![Security](https://img.shields.io/badge/Architecture-Zero%20Trust-emerald?style=for-the-badge&color=10b981)](https://github.com/tysonffoficial-bot/PremiumLoginForce)

</div>

---

> ⚠️ **DESPLIEGUE BETA OFICIAL (`v9.0.0-hybrid.beta2`)**  
> Esta versión cuenta con motores de autenticación autónoma, puente nativo con PremiumLogin, cifrado Argon2id/AES-256-GCM y consola SOC. Si detectas alguna anomalía en producción, por favor abre un **Issue**.

---

## 🗺️ Índice de Documentación

| 🚀 Inicio y Configuración | 🔐 Módulos de Seguridad | 🌐 Red y Almacenamiento |
| :--- | :--- | :--- |
| 📦 [Guía de Instalación Rápida](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Installation) | 🔑 **[2FA & TOTP Self-Enrollment](#)** | 🔄 **[Redis Network Sync](#)** |
| 📜 [Lista de Comandos y Permisos](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Commands-and-Permissions) | 🪪 **[Passkeys / WebAuthn (HTTPS)](#)** | 🖥️ **[Web Security Console](#)** |
| ⚙️ [Explicación del config.yml](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration) | 🛡️ **[Step-Up Auth & Dual-Control](#)** | 🗄️ **[Base de Datos (MySQL/SQLite)](#)** |
| 🩺 **[Diagnóstico `/plf doctor`](#)** | 📊 **[Risk Engine & Threat Detection](#)** | 🚨 **[Break-Glass & Account Freeze](#)** |

---

## ⚡ Capas de Seguridad Destacadas

- 🔒 **Zero Trust Framework:** Re-verificación mandatoria en comandos de alto riesgo (`/op`, `/lp`, `/stop`, etc.).
- 🔑 **Autenticación Multi-Factor:** Compatibilidad con Google Authenticator, Authy, códigos de recuperación HMAC y Passkeys.
- 👥 **Dual-Control (Four-Eyes):** Operaciones críticas requieren aprobación explícita de un segundo administrador.
- 🧠 **Adaptive Defense Engine:** Análisis de riesgo en tiempo real según IP, comportamiento, dispositivo e impossible-travel.
- 🖥️ **Web SOC Console:** Panel administrativo HTTPS independiente con telemetría de eventos en vivo y gestión de incidentes.
- 🌐 **Arquitectura Híbrida:** Funciona en servidores independientes (Standalone) o en redes complejas (Velocity / BungeeCord).

---

## 🛠️ Comandos de Comprobación Iniciales

Tras instalar el archivo `.jar`, ejecuta estos comandos en consola para validar tu postura de seguridad:

```bash
# 1. Comprueba la salud criptográfica y conectores
/plf doctor

# 2. Revisa la puntuación de seguridad de tu servidor (0 - 100)
/plf posture

# 3. Realiza un autocontrol de cifrado AES/Argon2
/plf selftest