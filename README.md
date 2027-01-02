<div align="center">

# Depwise VPN — Descargas Oficiales

**Cliente VPN multiprotocolo de alto rendimiento, seguridad reforzada y soporte multilenguaje para Android.**

[![Última versión](https://img.shields.io/badge/versi%C3%B3n-v1.6.3-2563EB?style=for-the-badge)](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)
[![Protocolos](https://img.shields.io/badge/protocolos-17-7C3AED?style=for-the-badge)](#-protocolos-soportados)
[![Idiomas](https://img.shields.io/badge/idiomas-7-0891B2?style=for-the-badge)](#-idiomas-disponibles)
[![Firma APK](https://img.shields.io/badge/firma-V1%2BV2%2BV3-16A34A?style=for-the-badge)](#-verificaci%C3%B3n-de-integridad-sha-256)

[Descargar última versión](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest) · [Historial de versiones](https://github.com/Depwisescript/DepwiseVPN-Releases/releases) · [Canal de Telegram](https://t.me/Depwise2) · [Bot de Cuentas](https://t.me/Depwise_bot)

</div>

---

> **Aviso:** Este repositorio público está dedicado **exclusivamente** a la distribución oficial de APKs firmados y notas de lanzamiento de **Depwise VPN** (así como a la verificación automática de actualizaciones OTA desde la propia aplicación). El código fuente del proyecto se mantiene en un repositorio privado.

---

## Descarga Directa (`v1.6.3`)

Elige la variante que mejor se adapte a tu dispositivo Android:

| Variante | Arquitectura | Tamaño | Recomendada para | Enlace directo |
| :--- | :--- | :---: | :--- | :---: |
| **ARM64 (Recomendada)** | `arm64-v8a` | 49.1 MB | Teléfonos Android modernos de 64 bits (motor completo). | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-arm64-v8a.apk) |
| **Universal** | `arm64-v8a` + `armeabi-v7a` | 59.3 MB | Instalador único compatible con 64 bits y 32 bits. | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-universal.apk) |
| **ARM32 (Ligera)** | `armeabi-v7a` | 15.0 MB | Dispositivos Android antiguos de 32 bits (protocolos DNS/túnel compatibles). | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-armeabi-v7a.apk) |

> **Tip:** Si no sabes qué arquitectura usa tu teléfono, descarga **`DepwiseVPN-universal.apk`**. En la mayoría de equipos actuales (2018 en adelante), **`DepwiseVPN-arm64-v8a.apk`** es la opción ideal y más ligera.

---

## Verificación de Integridad (SHA-256)

Todas las APKs están firmadas con esquemas **V1 + V2 + V3** usando la llave oficial de Depwise VPN. Antes de instalar, puedes comprobar que el archivo no haya sido alterado:

| Archivo | SHA-256 |
| :--- | :--- |
| `DepwiseVPN-arm64-v8a.apk` | `f240f6b80e424e107062605334fdb3e5cb03a9b1c777128d68f48fd8e3db7e63` |
| `DepwiseVPN-universal.apk` | `9eb3570918d6b1ccb2c376a273982ad925e0515ba4f173690b6b391f5045ea54` |
| `DepwiseVPN-armeabi-v7a.apk` | `1fa4083212255d7e31c452aab0d27cadc69037155af2cc48321546a77a2838ca` |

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

## Novedades Destacadas en `v1.6.3`

- **Integración nativa de Unity Ads (`4.17.0`) adaptable a la velocidad y diferida:** reemplaza la monetización anterior con carga secuencial según la velocidad real de red (`FAST` / `MEDIUM` / `SLOW`), respaldo automático en anuncios recompensados, limpieza de tareas `WorkManager` cuando no hay red usable y descarga en segundo plano al conectar para mostrar el anuncio al volver a la aplicación (con textos en los 7 idiomas).
- **Motor `Socks5Server` optimizado:** grupos de hilos separados con liberación por inactividad, socket UDP bajo demanda, buffers ajustados y tiempos de cierre adaptativos para evitar saturación y cortes en otras apps.
- **Enrutamiento interno inteligente para actualizaciones, catálogo y anuncios:** permite usar el túnel VPN en los 9 modos protegidos por `VpnService.protect()` (SSH/HTTP/XHTTP) manteniendo el aislamiento seguro para binarios nativos.
- **Compatibilidad Android `5.0+` (API 21–36), `0` errores de Lint y catálogo depurado (`395` servidores):** corrección de avisos de API en versiones antiguas y sincronización del catálogo global (`versionCode 65`).

### Aspectos heredados de `v1.6.0`–`v1.6.2`

- **Aviso inteligente de actualizaciones OTA con verificación real de internet**, notificación local en segundo plano y diálogos traducidos a los 7 idiomas.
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

1. Descarga la APK recomendada desde la tabla de [Descarga Directa](#descarga-directa-v163) (o desde [Releases](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)).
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
