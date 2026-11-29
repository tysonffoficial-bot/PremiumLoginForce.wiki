<div align="center">

<img src="https://raw.githubusercontent.com/tysonffoficial-bot/PremiumLoginForce/main/assets/banner.png" alt="PremiumLoginForce Banner" width="100%">

# 🛡️ PremiumLoginForce Wiki
### *Zero Trust Identity & Enterprise Security Suite for Minecraft Networks*

[![Release](https://img.shields.io/badge/Release-v9.0.0--hybrid.beta2-blue?style=for-the-badge&logo=github&color=00b8d4)](https://github.com/tysonffoficial-bot/PremiumLoginForce)
[![Platform](https://img.shields.io/badge/Paper-1.21.x-cyan?style=for-the-badge&logo=papermc&color=1e293b)](https://papermc.io)
[![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&color=ea580c)](https://www.oracle.com/java/)
[![Security](https://img.shields.io/badge/Architecture-Zero%20Trust-emerald?style=for-the-badge&color=10b981)](https://github.com/tysonffoficial-bot/PremiumLoginForce)
[![BuiltByBit](https://img.shields.io/badge/Get_It_On-BuiltByBit-0066FF?style=for-the-badge&logo=builtbybit&logoColor=white&color=0066FF)](https://builtbybit.com/resources/premiumloginforce.142191/)

<div align="center">
  <h2>¿Buscas seguridad de nivel militar para tu servidor?</h2>
  <p>PremiumLoginForce no es un plugin de login más. Es una suite Zero Trust diseñada para evitar ataques de fuerza bruta, secuestro de sesiones y amenazas de red en entornos Multiserver.</p>
  
  <a href="https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Installation">
    <img src="https://img.shields.io/badge/Instalar_Beta_Ahora-00b8d4?style=for-the-badge&logo=minecraft&logoColor=white">
  </a>
</div>

---

> ⚠️ **DESPLIEGUE BETA OFICIAL (`v9.0.0-hybrid.beta2`)**  
> Esta versión cuenta con motores de autenticación autónoma, puente nativo con PremiumLogin, cifrado Argon2id/AES-256-GCM y consola SOC. Si detectas alguna anomalía en producción, por favor abre un **Issue**.

---

## 🗺️ Índice de Documentación

| 🚀 Inicio y Configuración | 🔐 Módulos de Seguridad | 🌐 Red y Almacenamiento |
| :--- | :--- | :--- |
| 📦 [Guía de Instalación Rápida](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Installation) | 🔑 [2FA & TOTP Self-Enrollment](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Commands-and-Permissions#1-comandos-de-autoservicio-y-jugador) | 🔄 [Redis Network Sync](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration#-6-sincronizaci%C3%B3n-de-red-redis-network-sync) |
| 📜 [Lista de Comandos y Permisos](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Commands-and-Permissions) | 🪪 [Passkeys / WebAuthn](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration#-5-motor-zero-trust-step-up-dual-control--passkeys) | 🖥️ [Web Security Console](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Commands-and-Permissions#3-comandos-de-infraestructura-soc-y-operaciones) |
| ⚙️ [Explicación del config.yml](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration) | 🛡️ [Step-Up Auth & Dual-Control](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration#-5-motor-zero-trust-step-up-dual-control--passkeys) | 🗄️ [Base de Datos](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration#-1-almacenamiento-y-base-de-datos-storage) |
| 🩺 [Diagnóstico `/plf doctor`](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Diagnostics) | 📊 [Risk Engine](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Configuration#-7-consola-soc-y-playbooks-de-respuesta) | 🚨 [Break-Glass & Freeze](https://github.com/tysonffoficial-bot/PremiumLoginForce/wiki/Commands-and-Permissions#-control-de-accesos-y-bloqueos) |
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