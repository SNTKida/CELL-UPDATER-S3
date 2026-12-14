
<div align="center">

  ![CELL UPDATER-S3 Logo](https://raw.githubusercontent.com/SNTKida/CELL-UPDATER-S3/master/assets/icon_main.png)

  <h1>CELL UPDATER-S3</h1>

  <h2>Actualiza RPCS3. Entiende exactamente qué cambió.</h2>

 <p>
  <strong>🇪🇸 Español</strong> · <a href="README_EN.md">🇺🇸 English</a>
</p>

  <p>
    <strong>Gestor autónomo de actualizaciones para el emulador RPCS3, impulsado por el agente de IA AMAZONA.</strong><br/>
    Respaldos atómicos garantizan cero pérdida de datos. El Cerebro Multi-IA traduce los cambios técnicos en resúmenes en lenguaje natural.
  </p>

  <p>
    <img src="https://img.shields.io/badge/version-v0.2.3-orange?style=flat-square" alt="Version"/>
    <img src="https://img.shields.io/badge/status-Experimental-yellow?style=flat-square" alt="Status"/>
    <img src="https://img.shields.io/badge/Python-3.14-blue?style=flat-square&logo=python&logoColor=white" alt="Python"/>
    <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows"/>
    <img src="https://img.shields.io/badge/license-GPLv3-green?style=flat-square" alt="License"/>
    <img src="https://img.shields.io/github/downloads/SNTKida/CELL-UPDATER-S3/total?style=flat-square&label=Downloads&color=0078D6" alt="Downloads"/>
  </p>

  <p>
    <a href="https://github.com/SNTKida/CELL-UPDATER-S3/releases/latest">
      <img src="https://img.shields.io/badge/⬇%20Descargar%20Última%20Versión-181717?style=for-the-badge&logo=github&logoColor=white" alt="Descargar"/>
    </a>
  </p>

</div>

---

## ¿Qué es?

**CELL UPDATER-S3** es un sistema de gestión autónomo para el emulador RPCS3. No solo descarga actualizaciones: **AMAZONA**, el agente de IA integrado, orquesta todo el ciclo de vida.

Monitorea tu hardware, ejecuta respaldos atómicos para que nunca pierdas una partida, y traduce los cambios técnicos de cada build en resúmenes inteligentes que puedes leer en segundos.

---

## Estado del Proyecto

| Módulo | Estado |
|--------|--------|
| Respaldo Atómico | ✅ Operativo |
| Cerebro Multi-IA  | ✅ Operativo |
| Telemetría de Hardware  | ✅ Operativo |
| Soporte Multi-idioma (EN/ES) | ✅ Operativo |
| Auto-actualización de Cell Updater | ✅ Operativo |
| Inicio automático con Windows | ✅ Operativo |
| Descargas resilientes (reintentos) | ✅ Operativo |
| Soporte Multiplataforma (Linux/macOS) | 📋 Planificado |

---

## Características

- **Zero Data Loss:** Respaldo atómico de `dev_hdd0`, `config`, `config.yml`, `GuiConfigs`, `input_configs`, `dev_flash` y `cache` antes de cada actualización.
- **Cerebro Multi-IA:** Fallback en cascada → DeepSeek ☁️ → Ollama 🦙 → Texto Crudo 📄.
- **Multi-idioma:** Interfaz completa en español e inglés, con preferencia persistente.
- **Badge de actualización:** Indicador visual rojo (!) cuando hay una nueva versión de CELL Updater disponible.
- **Segundo Plano:** Verificación automática cada 2 horas.
- **Telemetría Real:** CPU, RAM, GPU y SO en el dashboard, en tu idioma.
- **Saludo Dinámico:** El dashboard te saluda por tu nombre y se adapta a la hora del día.
- **Inicio con Windows:** Opción de arrancar minimizado en la bandeja del sistema.
- **Descargas Resilientes:** Reintentos automáticos ante conexiones inestables.
- **Privacidad:** Credenciales nunca empaquetadas. Configuración desacoplada.

---

## Requisitos

### 1. RPCS3 Instalado
Debes tener RPCS3 instalado y **al menos haberlo ejecutado una vez** para que genere su estructura de carpetas.
- **Descarga oficial:** [rpcs3.net](https://rpcs3.net/download)
- **Ubicación recomendada:** `C:\Emulators\RPCS3\` (sin caracteres especiales ni espacios).

### 2. Ollama
Para resúmenes con IA local, sin costos de API:
- Instala [Ollama](https://ollama.com).
- Ejecuta en terminal: `ollama pull phi3`
- Asegúrate de que el servicio esté corriendo.

---

## Instalación

1. Ve a [Releases](https://github.com/SNTKida/CELL-UPDATER-S3/releases).
2. Descarga el `.exe` más reciente desde **Assets**.
3. Colócalo en una carpeta permanente (ej: `C:\Tools\CELL-Updater\`).
4. Ejecuta el `.exe`. En el primer uso te pedirá tu nombre e idioma.
5. (Opcional) Activa "Iniciar con Windows" en Configuración.

---

## Ubicación de Archivos

Toda la información de usuario se guarda en `%APPDATA%\Cell Updater-S3\User\`:

| Archivo | Descripción |
|---------|-------------|
| `user.json` | Tu configuración: nombre, idioma, tema. |
| `historial_actualizaciones.json` | Historial de actualizaciones con fechas y resúmenes. |
| `TempUpdate7z\` | Respaldos atómicos temporales (se eliminan solos). |
| `TempUpdate7zApp\` | Carpeta usada para actualizaciones internas de la app (se elimina sola igual que la anterior). |
> **Nota:** `%APPDATA%` está oculta por defecto. Accede con `Win + R` → `%APPDATA%\Cell Updater-S3\User\`.

---

## Ecosistema de IA

- **AMAZONA** 🤖 — Agente principal. Genera resúmenes de changelog, gestiona actualizaciones, reconoce al usuario y monitorea el sistema.
- **CELL Updater** ⚙️ — Interfaz gráfica. Valida configuraciones, gestiona respaldos y supervisa el ciclo de vida del binario.

---

## Soporte y Donaciones

Este proyecto es **gratuito y de código abierto**. Si te resulta útil, considera apoyar su desarrollo:

- 💳 **PayPal:** (https://paypal.me/SNTKida)](https://paypal.me/SNTKida)
- 💰 **USDT (TRC-20):** `TSArnmgzJjPC94G6WqcPVmdvnao9jp5Lwn`
- ⭐ **Dale estrella al repo**, Ayuda con la visibilidad.
- 🐛 **Reporta bugs**, Abre un issue en GitHub.

---

## Contacto

- **GitHub:** [SNTKida](https://github.com/SNTKida)
- **Patreon:** [patreon.com/c/SNTKida](https://www.patreon.com/c/SNTKida)
- **LinkedIn:** [Pedro Alejandro Rengel Torres](https://www.linkedin.com/in/pedro-alejandro-rengel-torres-50240936b/)

---

## Licencia

© 2026 SNT Kida. Todos los derechos reservados.

Proyecto desarrollado como parte de una tesis académica en la Universidad de Oriente, Venezuela. CELL UPDATER-S3 no está afiliado al equipo de RPCS3.

Si encuentras un error o tienes una sugerencia, no dudes en abrir un *Issue* en este repositorio. Tu feedback es vital para las próximas iteraciones.

---

