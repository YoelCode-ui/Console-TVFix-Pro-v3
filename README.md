# Console TVFix Pro v3

**Console TVFix Pro v3** es una aplicación profesional multiplataforma diseñada para el diagnóstico avanzado, la comunicación serial y la reparación de Smart TVs.

Con un motor de terminal especializado y una interfaz moderna de estilo Hi-Tech, proporciona un entorno de trabajo completo que integra bibliotecas de comandos para distintas tecnologías del mercado, monitorización de actividad en tiempo real y herramientas de diagnóstico.

> **Nota:** Este repositorio funciona como portal oficial de releases, documentación y hoja de ruta. El código fuente es propietario y no está disponible públicamente.
>
> 🌐 **Sitio web oficial:** [YoelCode](https://yoelcode-ui.github.io/YoelCode/)

[![Versión](https://img.shields.io/badge/Versión-v3.4.0-00E5FF?style=flat-square)]()
[![Plataforma](https://img.shields.io/badge/Plataforma-Windows%20x64%20%7C%20Windows%20x86%20%7C%20Android-1A1D27?style=flat-square)]()

---

## ✨ Características principales

### 🔌 Conectividad y comunicación serial
* **Multiplataforma:** Versiones disponibles para Windows y Android.
* **Conexión física y OTG:** Comunicación con televisores mediante puertos COM físicos en Windows o adaptadores USB-OTG en Android.
* **Terminal Bluetooth:** Soporte integrado para conexiones de diagnóstico inalámbricas mediante Bluetooth (exclusivo de Android).
* **Configuración avanzada:** Control de velocidad de transmisión, bits de datos, bits de parada, paridad y parámetros de comunicación serial.
* **Gestión de desconexiones:** Notificaciones que alertan cuando el hardware se desconecta inesperadamente.

### 🖥️ Motor de terminal (VT420 + extensiones xterm)
* **Compatibilidad de terminal:** TrueColor (24 bits), paletas de 256 colores y modo legado VT52.
* **Indicadores en tiempo real:** Medidores TX/RX que muestran la actividad de transmisión y recepción serial.
* **Búsqueda integrada:** Localización de cadenas y coincidencias dentro del historial de la terminal, incluso durante la recepción de datos.
* **Exportación HTML:** Generación de informes de las sesiones de diagnóstico, conservando colores y atributos de texto.
* **Envío continuo:** Repetición temporizada de comandos y pulsaciones de teclas, como `ENTER` y `CTRL+C`, para forzar el acceso a modos DEBUG durante el arranque de la TV.

### 📚 Gestión inteligente de comandos
* **Bibliotecas predefinidas:** Comandos organizados por familias de chipsets y tecnologías.
* **Editor de comandos personalizados:** Herramientas para crear, editar y organizar secuencias de comandos y macros, con representación visual de caracteres de escape (`\r`, `\n`, `\xHH`).
* **Modo Recovery:** Sección dedicada a rutinas de recuperación para diferentes plataformas y sistemas.

### 🎨 Interfaz adaptable y rendimiento
* **Diseño responsivo:** Adaptación de la interfaz a monitores de escritorio y dispositivos móviles.
* **Panel de rendimiento:** Cinco perfiles para equilibrar el uso de recursos y la calidad visual, con ajustes de animaciones, sombras, brillos y efectos.
* **Actualizaciones OTA:** Comprobación de nuevas versiones publicadas en GitHub y descarga de instaladores desde la aplicación en Windows.

---

## 📱 Hardware y chipsets soportados

### Chipsets de Smart TVs

Bibliotecas de comandos disponibles:

* ✅ **Cobertura amplia:** MSTAR, REALTEK, MEDIATEK (DTV y MT58XX), SONY DTV / MT58XX, NUGGUET, PANASONIC, HISILICON y AMLOGIC.
* 🟡 **Soporte parcial:** NOVATEK y SAMSUNG.

> **Nota:** MstarTool 3, disponible en nuestro sitio web, ofrece herramientas adicionales para la edición profunda de dumps de MSTAR.

### Conversores USB-Serial (Android OTG)

La aplicación incluye controladores nativos compatibles con los conversores más habituales:

* **FTDI:** FT232R, FT232H, FT2232H, FT4232H, FT230X y FT231X.
* **Prolific:** PL2303.
* **Silicon Labs:** CP2102 y familia CP210x.
* **WCH:** CH340, CH341A y CH9102.
* **CDC/ACM:** Arduino, Digispark y Microchip MCP2221.

---

## 🖥️ Requisitos del sistema

### Windows

**Edición principal — Windows 10 y Windows 11 (64 bits):**
* Windows 10 versión 1809 o posterior.
* Windows 11.
* Arquitectura exclusivamente x64.

**Edición de compatibilidad — Windows 7 o posterior (aplicación de 32 bits):**
* Windows 7.
* Windows 8.1.
* Windows 10 y Windows 11.
* Aplicación compilada para x86 (32 bits).
* Compatible con sistemas Windows de 32 bits y también con sistemas de 64 bits.

La edición de compatibilidad está destinada a equipos que necesitan una alternativa para ejecutar Console TVFix Pro en versiones anteriores de Windows. No se garantiza que futuras versiones mantengan esta variante.

**Conectividad:** Puerto serial físico o adaptador USB-to-Serial compatible.

### Android
* Android 9 (API 28) o superior.
* Cable o adaptador USB-OTG compatible.
* Permisos necesarios según las funciones utilizadas y la versión de Android.

---

## 📥 Descarga e instalación

Accede a la sección **Releases** y descarga el instalador correspondiente a tu sistema.

### Windows — edición principal (x64)

Para Windows 10 versión 1809 o posterior y Windows 11 de 64 bits.

**Archivo:** `ConsoleTVFixPro_Setup.exe`

[Descargar versión principal para Windows x64](https://github.com/YoelCode-ui/Console-TVFix-Pro-v3/releases/latest/download/ConsoleTVFixPro_Setup.exe)

### Windows — edición de compatibilidad (x86)

Para Windows 7 y sistemas posteriores compatibles. Aplicación de 32 bits, válida tanto para Windows x86 como x64.

**Archivo:** `ConsoleTVFixPro_Windows7Plus_Setup.exe`

[Descargar versión de compatibilidad para Windows 7 o posterior](https://github.com/YoelCode-ui/Console-TVFix-Pro-v3/releases/download/v3.4.0/ConsoleTVFixPro_Windows7Plus_Setup.exe)

### Android

Descarga el paquete APK correspondiente a tu dispositivo desde la sección **Assets** del Release.

[Consultar todas las versiones disponibles](https://github.com/YoelCode-ui/Console-TVFix-Pro-v3/releases/latest)

---

## 🚀 Guía rápida de uso

1. Inicia la aplicación y abre el panel de **Ajustes** (⚙️).
2. Configura el tipo de conexión disponible (Serial o Bluetooth en Android) y establece los parámetros de comunicación. La velocidad habitual de inicio es `115200`.
3. Selecciona la **Tecnología** de la TV en el menú lateral, por ejemplo MSTAR o REALTEK, o elige *Recovery*.
4. Accede al panel de comandos:
   * **Predefinidos:** Comandos organizados para la tecnología seleccionada.
   * **Personalizados:** Tus propias secuencias y macros.
   * **Recovery:** Rutinas de rescate.
5. Selecciona un comando para enviarlo o utiliza la entrada manual de la terminal.
6. Monitorea la actividad RX/TX, analiza el historial y utiliza las herramientas de búsqueda y exportación.

---

## 📞 Soporte y contacto

Para consultas, soporte técnico o reportes de errores, puedes contactar directamente con el desarrollador:

* 👤 **Desarrollador:** Yoel Romero H.
* 📱 **WhatsApp:** [+53 56113984](https://api.whatsapp.com/send?phone=5356113984&text=Hola%2C%20quiero%20información%20sobre%20Console%20TVFix%20Pro%20v3)
* 🌐 **Sitio web:** [YoelCode](https://yoelcode-ui.github.io/YoelCode/)
* 📺 **YouTube:** [@yoelcode](https://www.youtube.com/@yoelcode) — Tutoriales y demostraciones.
* 💬 **Comunidad de Telegram:** [Smart TV Mods Community](https://t.me/+jhrpO99SAy4wZDlh)

---

## ⚙️ Notas de desarrollo

* Este repositorio sirve como portal de releases, documentación y hoja de ruta.
* El código fuente de Console TVFix Pro es propietario y no está disponible públicamente.
* No se requiere hardware propietario ni cajas de flasheo externas para la comunicación serial.
* La comunicación con los dispositivos utiliza protocolos serial estándar.

## ⚖️ Copyright

© 2026 **YoelCode** / Console TVFix Pro. Todos los derechos reservados.

La redistribución, modificación, ingeniería inversa, elusión de licencias o uso no autorizado del software está prohibido, salvo autorización expresa o cuando la legislación aplicable disponga lo contrario.
