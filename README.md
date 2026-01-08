# 🌍 Gunova Dashboard - Financial Edition

> ⚠️ **Estado del Proyecto:** Fase de Prueba (Beta v1.0)
>
> *Este proyecto se encuentra actualmente en desarrollo activo. Las funcionalidades financieras utilizan datos simulados con fines demostrativos.*

![Status](https://img.shields.io/badge/Status-Beta-orange) ![License](https://img.shields.io/badge/License-MIT-blue) ![Technology](https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20JS-yellow)

**News Dashboard** es un panel de control (Dashboard) diseñado para el monitoreo simultáneo de videos y mercados financieros en tiempo real. Desarrollado con un enfoque minimalista y eficiente.
## 🚀 Características Principales

### 📺 Visualización Multimedia
* **Grid Dinámico:** Soporte para múltiples transmisiones de YouTube en vivo simultáneamente.
* **Vistas Personalizables:**
    * **💠 Mosaico:** Distribución equitativa para monitoreo general.
    * **📺 Principal (Focus 1):** Destaca una fuente principal manteniendo las demás visibles.
    * **📺 Comparativo (Focus 2):** Ideal para contrastar la cobertura de dos fuentes (ej. CNN vs BBC) lado a lado.
* **Gestión de Fuentes:** Interfaz modal para añadir o eliminar canales de noticias fácilmente.

### 💹 Herramientas Financieras y Contexto (Simulación)
* **Ticker Financiero:** Barra de cotizaciones en tiempo real (simulada) para divisas clave (USD, EUR, JPY, GBP) frente al Sol Peruano (PEN).
* **Indicadores de Tendencia:** Visualización automática de alzas (verde) y bajas (rojo) en el mercado.
* **Relojes Mundiales:** Hora sincronizada de centros estratégicos: **Lima, Nueva York, Londres y Tokio**.

### 💾 Persistencia de Datos
* **Auto-Guardado:** Utiliza `localStorage` del navegador para recordar tu configuración de canales y tu último diseño de vista. Si cierras la pestaña, todo estará igual al volver.

### 🎨 Interfaz de Usuario (UI)
* Diseño **Glassmorphism** moderno y limpio.
* Modo **Pantalla Completa** (Zen Mode) para proyecciones o monitores dedicados.

---

## 🛠️ Tecnologías Utilizadas

Este proyecto ha sido construido utilizando estándares web modernos, sin dependencias externas pesadas (No Frameworks), lo que garantiza una carga instantánea y compatibilidad universal.

* **HTML5:** Estructura semántica.
* **CSS3:** Grid Layout, Flexbox y efectos de vidrio (Backdrop Filter).
* **JavaScript (ES6+):** Lógica de estado, manipulación del DOM y persistencia de datos.

---

## ⚙️ Cómo Usar

1.  **Carga Inicial:** Al abrir el dashboard, se cargarán canales de noticias por defecto.
2.  **Cambiar Vistas:** Usa el menú desplegable superior izquierdo para alternar entre Mosaico, Principal o Comparativo.
3.  **Personalizar Canales:**
    * Haz clic en el botón **"⚙️ Fuentes"**.
    * Pega el enlace de YouTube de tu preferencia.
    * Elimina los que no necesites.
    * Haz clic en **"Guardar Cambios"**.
4.  **Organizar:** Usa los selectores "Swap" para mover rápidamente un canal a la posición principal sin tener que reconfigurar todo.

---

## 🌐 Despliegue (Deployment)

Puedes visualizar la versión en vivo de este proyecto alojada en GitHub Pages aquí:

👉 https://valbaton.github.io/news-dashboard/
---

## 🤝 Contribuciones

Las sugerencias y pull requests son bienvenidas. Al estar en fase de prueba, el feedback sobre la experiencia de usuario (UX) en diferentes tamaños de pantalla es muy apreciado.

---

*Desarrollado con pasión por la analítica y la diplomacia.*
