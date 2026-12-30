<div align="center">

# Depwise VPN — Descargas Oficiales

**Cliente VPN multiprotocolo de alto rendimiento, seguridad reforzada y soporte multilenguaje para Android.**

[![Última versión](https://img.shields.io/badge/versi%C3%B3n-v1.6.2-2563EB?style=for-the-badge)](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)
[![Protocolos](https://img.shields.io/badge/protocolos-17-7C3AED?style=for-the-badge)](#-protocolos-soportados)
[![Idiomas](https://img.shields.io/badge/idiomas-7-0891B2?style=for-the-badge)](#-idiomas-disponibles)
[![Firma APK](https://img.shields.io/badge/firma-V1%2BV2%2BV3-16A34A?style=for-the-badge)](#-verificaci%C3%B3n-de-integridad-sha-256)

[Descargar última versión](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest) · [Historial de versiones](https://github.com/Depwisescript/DepwiseVPN-Releases/releases) · [Canal de Telegram](https://t.me/Depwise2) · [Bot de Cuentas](https://t.me/Depwise_bot)

</div>

---

> **Aviso:** Este repositorio público está dedicado **exclusivamente** a la distribución oficial de APKs firmados y notas de lanzamiento de **Depwise VPN** (así como a la verificación automática de actualizaciones OTA desde la propia aplicación). El código fuente del proyecto se mantiene en un repositorio privado.

---

## Descarga Directa (`v1.6.2`)

Elige la variante que mejor se adapte a tu dispositivo Android:

| Variante | Arquitectura | Tamaño | Recomendada para | Enlace directo |
| :--- | :--- | :---: | :--- | :---: |
| **ARM64 (Recomendada)** | `arm64-v8a` | 47.6 MB | Teléfonos Android modernos de 64 bits (motor completo). | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-arm64-v8a.apk) |
| **Universal** | `arm64-v8a` + `armeabi-v7a` | 57.9 MB | Instalador único compatible con 64 bits y 32 bits. | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-universal.apk) |
| **ARM32 (Ligera)** | `armeabi-v7a` | 13.5 MB | Dispositivos Android antiguos de 32 bits (protocolos DNS/túnel compatibles). | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-armeabi-v7a.apk) |

> **Tip:** Si no sabes qué arquitectura usa tu teléfono, descarga **`DepwiseVPN-universal.apk`**. En la mayoría de equipos actuales (2018 en adelante), **`DepwiseVPN-arm64-v8a.apk`** es la opción ideal y más ligera.

---

## Verificación de Integridad (SHA-256)

Todas las APKs están firmadas con esquemas **V1 + V2 + V3** usando la llave oficial de Depwise VPN. Antes de instalar, puedes comprobar que el archivo no haya sido alterado:

| Archivo | SHA-256 |
| :--- | :--- |
| `DepwiseVPN-arm64-v8a.apk` | `1cc18665888f77b9a217a8def3771325285b9459b5dbca0b7840a61c7fd0f61c` |
| `DepwiseVPN-universal.apk` | `02e505a5978cdb830720951f35bc75e5b727beeee9c3850d809039b7db4f6d8e` |
| `DepwiseVPN-armeabi-v7a.apk` | `ad49342f2e11a5298e594a1a91f8f5523169101cd1dd8fbec9ab603551f3e092` |

```bash
sha256sum DepwiseVPN-arm64-v8a.apk DepwiseVPN-universal.apk DepwiseVPN-armeabi-v7a.apk
```

---

## Protocolos Soportados

Depwise VPN integra **17 modos de túnel** organizados para máxima compatibilidad y velocidad:

| Categoría | Protocolos incluidos |
| :--- | :--- |
| **SSH y Payloads** | `SSH Directo` · `SSH + SSL/TLS (SNI)` · `SSH + WebSocket Directo` · `SSH + SSL + WebSocket` · `SSH + HTTP Proxy` · `SSH + SSL/TLS + Proxy` |
| **HTTP Avanzado** | `SSH + BHTTP` *(Bidirectional HTTP)* · `SSH + HCR` *(HTTP Custom Request)* · `SSH + XHTTP` *(HTTP/2 CONNECT)* |
| **V2Ray / Xray Core** | `Xray / V2Ray` *(VMess / VLESS / Trojan)* |
| **UDP de Alta Velocidad** | `ZiVPN UDP` *(Túnel UDP Custom)* · `UDP Custom` *(Hysteria UDP)* |
| **Túneles DNS** | `SlowDNS` · **`SoarDNS`** *(Ed25519)* · **`Slipstream`** *(QUIC sobre DNS / 443)* · **`VayDNS`** *(Optimizado)* · **`NoizDNS`** *(Anti-DPI / Stealth)* |

---

## Novedades Destacadas en `v1.6.2`

- **Aviso inteligente de actualizaciones OTA con verificación real de internet:** comprueba nuevas versiones solo cuando existe conexión validada o un túnel VPN activo (incluidos servidores preconfigurados), reintentando automáticamente al conectarse o recuperar red.
- **Notificación de actualización en segundo plano:** avisa mediante notificación local si se detecta una nueva versión mientras la app está minimizada (respetando permisos de Android 13+).
- **Mensajes y diálogo de actualización traducidos a los 7 idiomas:** distingue correctamente entre *"Ya tienes la última versión"*, *"Sin conexión a internet"* y errores temporales.
- **Catálogo integrado depurado (`399` servidores de Red Global):** limpieza de fuentes externas retiradas y sincronización más ligera.

### Aspectos heredados de `v1.6.0`–`v1.6.1`

- **Selección y favoritos por clave única, filtro local preciso y autenticación dinámica en Java puro.**
- **4 nuevos protocolos DNS de última generación:** **SoarDNS**, **Slipstream**, **VayDNS** y **NoizDNS**.
- **Blindaje de seguridad `DW3:` y librería nativa `libdwsec.so`:** cifrado `AES-256-GCM` con `PBKDF2-HMAC-SHA256` (30 000 iteraciones) vinculado al certificado de firma, retrocompatible con archivos `DW2:` y `V1`.
- **Protección de datos y privacidad:** almacenamiento local cifrado, sanitización completa de logs, protección contra capturas (`FLAG_SECURE`) y control anti-retroceso de reloj.

---

## Idiomas Disponibles

Detección automática según el sistema o cambio manual desde **Ajustes** o el menú de **Opciones**:

- **Español** (`es`)
- **English** (`en`)
- **Português** (`pt`)
- **Français** (`fr`)
- **Bahasa Indonesia** (`in`)
- **العربية** (`ar` — soporte RTL)
- **فارسی** (`fa` — soporte RTL)

---

## Guía Rápida de Instalación

1. Descarga la APK recomendada desde la tabla de [Descarga Directa](#descarga-directa-v162) (o desde [Releases](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)).
2. Abre el archivo descargado en tu dispositivo Android.
3. Si el sistema lo solicita, autoriza **Instalar aplicaciones desconocidas** para tu navegador o gestor de archivos.
4. Instala (o actualiza sobre tu versión anterior sin perder tus datos si coincide la firma oficial).
5. Abre **Depwise VPN**, elige tu idioma y configura o importa tu archivo `.dev`.

---

## Canales Oficiales

- **Canal oficial de novedades:** [@Depwise2](https://t.me/Depwise2)
- **Bot de cuentas y acceso:** [@Depwise_bot](https://t.me/Depwise_bot)
- **Historial de lanzamientos:** [GitHub Releases](https://github.com/Depwisescript/DepwiseVPN-Releases/releases)

---

<div align="center">
  <sub>© Depwise VPN — Distribución oficial de lanzamientos para Android. Verifica siempre la firma y los checksums SHA-256 antes de instalar.</sub>
</div>
