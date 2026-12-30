<div align="center">

# Depwise VPN — Descargas Oficiales

**Cliente VPN multiprotocolo de alto rendimiento, seguridad reforzada y soporte multilenguaje para Android.**

[![Última versión](https://img.shields.io/badge/versi%C3%B3n-v1.6.1-2563EB?style=for-the-badge)](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)
[![Protocolos](https://img.shields.io/badge/protocolos-17-7C3AED?style=for-the-badge)](#-protocolos-soportados)
[![Idiomas](https://img.shields.io/badge/idiomas-7-0891B2?style=for-the-badge)](#-idiomas-disponibles)
[![Firma APK](https://img.shields.io/badge/firma-V1%2BV2%2BV3-16A34A?style=for-the-badge)](#-verificaci%C3%B3n-de-integridad-sha-256)

[Descargar última versión](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest) · [Historial de versiones](https://github.com/Depwisescript/DepwiseVPN-Releases/releases) · [Canal de Telegram](https://t.me/Depwise2) · [Bot de Cuentas](https://t.me/Depwise_bot)

</div>

---

> **Aviso:** Este repositorio público está dedicado **exclusivamente** a la distribución oficial de APKs firmados y notas de lanzamiento de **Depwise VPN** (así como a la verificación automática de actualizaciones OTA desde la propia aplicación). El código fuente del proyecto se mantiene en un repositorio privado.

---

## Descarga Directa (`v1.6.1`)

Elige la variante que mejor se adapte a tu dispositivo Android:

| Variante | Arquitectura | Tamaño | Recomendada para | Enlace directo |
| :--- | :--- | :---: | :--- | :---: |
| **ARM64 (Recomendada)** | `arm64-v8a` | 47.8 MB | Teléfonos Android modernos de 64 bits (motor completo). | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-arm64-v8a.apk) |
| **Universal** | `arm64-v8a` + `armeabi-v7a` | 58.1 MB | Instalador único compatible con 64 bits y 32 bits. | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-universal.apk) |
| **ARM32 (Ligera)** | `armeabi-v7a` | 13.7 MB | Dispositivos Android antiguos de 32 bits (protocolos DNS/túnel compatibles). | [Descargar APK](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest/download/DepwiseVPN-armeabi-v7a.apk) |

> **Tip:** Si no sabes qué arquitectura usa tu teléfono, descarga **`DepwiseVPN-universal.apk`**. En la mayoría de equipos actuales (2018 en adelante), **`DepwiseVPN-arm64-v8a.apk`** es la opción ideal y más ligera.

---

## Verificación de Integridad (SHA-256)

Todas las APKs están firmadas con esquemas **V1 + V2 + V3** usando la llave oficial de Depwise VPN. Antes de instalar, puedes comprobar que el archivo no haya sido alterado:

| Archivo | SHA-256 |
| :--- | :--- |
| `DepwiseVPN-arm64-v8a.apk` | `d075e05246ccd390f19dccf2cf40b6a67a3647137c9fc82f66e18245c11a5131` |
| `DepwiseVPN-universal.apk` | `b5d70050328c604ff2d09324cb07f5d242ee300972bc2e054e5ab42bc85b7990` |
| `DepwiseVPN-armeabi-v7a.apk` | `fce95cd54a51c9ae2073ef7260bf11665d0e8e87a209aebeedc77a421886925f` |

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

## Novedades Destacadas en `v1.6.1`

- **Selección y favoritos por clave única:** evita colisiones entre servidores con el mismo nombre, manteniendo compatibilidad con favoritos anteriores.
- **Filtro local más preciso y manejo mejorado de caché:** conserva el catálogo remoto actualizado dentro de la misma versión y renueva los servidores integrados al actualizar la app.
- **Autenticación dinámica en Java puro:** elimina la dependencia de librería nativa externa para la firma de credenciales dinámicas en conexiones SSH.
- **Validación mejorada de V2Ray en Red Global:** los servidores V2Ray de Red Global ya no solicitan UUID manual del cliente y validan la configuración incluida.
- **Catálogo de Red Global actualizado (`684` servidores):** incluye filtrado de entradas SlowDNS incompletas y soporte ampliado para perfiles V2Ray.

### Aspectos heredados de `v1.6.0`

- **4 nuevos protocolos DNS de última generación:** **SoarDNS**, **Slipstream**, **VayDNS** y **NoizDNS**.
- **Blindaje de seguridad `DW3:` y librería nativa `libdwsec.so`:** cifrado `AES-256-GCM` con `PBKDF2-HMAC-SHA256` (30 000 iteraciones) vinculado al certificado de firma, retrocompatible con archivos `DW2:` y `V1`.
- **Protección de datos y privacidad:** almacenamiento local cifrado, sanitización completa de logs, protección contra capturas (`FLAG_SECURE`) y control anti-retroceso de reloj.
- **Interfaz multilenguaje con soporte RTL y actualizaciones OTA públicas.**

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

1. Descarga la APK recomendada desde la tabla de [Descarga Directa](#descarga-directa-v161) (o desde [Releases](https://github.com/Depwisescript/DepwiseVPN-Releases/releases/latest)).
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
