<div align="center">

# 📡 Servicios mediante Carteles Inteligentes: QR, NFC y Balizas Bluetooth

### *Análisis de Plataformas y Propuesta de Servicios Interactivos con Códigos QR, Etiquetas NFC y Balizas iBeacon/Eddystone*

[![Asignatura](https://img.shields.io/badge/Asignatura-Tecnologías%20Emergentes-blueviolet.svg)]()
[![Status](https://img.shields.io/badge/Status-Completado-success.svg)]()
[![Tecnologías](https://img.shields.io/badge/Tecnologías-QR%20%7C%20NFC%20%7C%20BLE-orange.svg)]()
[![Plataformas](https://img.shields.io/badge/Plataformas-Uniqode%20%7C%20Bleesk-2ea44f.svg)]()

**[Descripción](#-descripción-del-proyecto) • [Ejes del Análisis](#-ejes-del-análisis) • [Temas Abordados](#-temas-abordados) • [Arquitectura](#arquitectura) • [Contenido](#-contenido-del-repositorio) • [Metodología](#-metodología-aplicada) • [Autor](#-autor)**

<img src="https://img.shields.io/badge/Categoría-Servicios%20de%20Proximidad-blue?style=flat-square" alt="Categoría"/>
<img src="https://img.shields.io/badge/Plataformas-Uniqode%20%7C%20TapSpot%20%7C%20Ventipix%20%7C%20Bleesk%20%7C%20Kontakt.io%20%7C%20Estimote-green?style=flat-square" alt="Plataformas Analizadas"/>
<img src="https://img.shields.io/badge/Formato-PDF%20%7C%20PNG-red?style=flat-square" alt="Formato"/>
<img src="https://img.shields.io/badge/Idioma-Español-lightgrey?style=flat-square" alt="Idioma"/>

</div>

---

## 📋 Tabla de Contenidos

- [🎯 Descripción del Proyecto](#-descripción-del-proyecto)
- [✨ Ejes del Análisis](#-ejes-del-análisis)
- [🧭 Temas Abordados](#-temas-abordados)
- [🏗️ Arquitectura](#arquitectura)
- [📁 Contenido del Repositorio](#-contenido-del-repositorio)
- [🔎 Metodología Aplicada](#-metodología-aplicada)
- [📂 Estructura del Proyecto](#-estructura-del-proyecto)
- [📡 Plataformas Analizadas](#-plataformas-analizadas)
- [👨‍💻 Autor](#-autor)

---

## 🎯 Descripción del Proyecto

Este repositorio contiene la evidencia y el informe final del **Laboratorio de Tecnologías Emergentes: Servicios mediante Carteles Inteligentes**, desarrollado mediante el análisis de plataformas de gestión de códigos QR, etiquetas NFC y balizas Bluetooth (iBeacon/Eddystone), con propuestas de servicios interactivos reales probados sobre **Uniqode** y **Bleesk**.

### 🌟 ¿Por qué este análisis es relevante?

- 🔍 **Pruebas reales, no solo teoría**: registro, configuración y ejecución efectiva de un QR dinámico y verificación técnica de una trama iBeacon.
- 📱 **Dos tecnologías de proximidad complementarias**: códigos QR/NFC para interacción por escaneo y balizas Bluetooth para contenido disparado por cercanía.
- 📊 **Evaluación comparativa rigurosa**: seis plataformas analizadas mediante matrices de decisión multicriterio ponderadas.
- 🗺️ **Propuestas de servicio aplicadas**: Ruta Patrimonial Inteligente en La Candelaria y UNIR Innovation Fair.
- 🔐 **Enfoque en analítica y privacidad**: indicadores clave (KPI) y consideraciones de privacidad para cada propuesta.

---

## ✨ Ejes del Análisis

<table align="center" width="100%">
  <tr>
    <td width="50%" valign="top">

<h3>📷 Códigos QR y NFC</h3>

<ul>
  <li>✅ Generación de códigos QR dinámicos y editables</li>
  <li>✅ Landing pages móviles personalizadas</li>
  <li>✅ Panel de analítica con geolocalización y dispositivo</li>
  <li>✅ Comparación entre Uniqode, TapSpot y Ventipix</li>
  <li>✅ Prueba real de escaneo y verificación funcional</li>
</ul>

<h3>📶 Balizas Bluetooth (iBeacon/Eddystone)</h3>

<ul>
  <li>📊 Apps White Label con contenido por proximidad</li>
  <li>📊 Comparación entre Bleesk, Kontakt.io y Estimote</li>
  <li>📊 Verificación de disponibilidad de la app Bleesk</li>
  <li>📊 Prueba técnica independiente de trama iBeacon</li>
  <li>📊 Analítica de visitas y tiempo de permanencia</li>
</ul>

  </tr>
</table>

---

## 🧭 Temas Abordados

<div align="center">

| 📚 **Marco Teórico** | 🧪 **Pruebas Realizadas** | 📈 **Propuestas de Servicio** |
|:----------------------------------:|:-----------------------------:|:---------------------------:|
| Códigos QR dinámicos vs estáticos | Registro y configuración en Uniqode | Ruta Patrimonial Inteligente (La Candelaria) |
| Etiquetas NFC | Generación y escaneo real del QR | UNIR Innovation Fair |
| Balizas iBeacon / Eddystone | Verificación de trama iBeacon vía Bluetooth LE Explorer | Indicadores clave (KPI) por propuesta |

</div>

El análisis desarrolla, entre otros puntos:
- Comparación de seis plataformas de carteles inteligentes (QR/NFC y balizas Bluetooth).
- Matrices de decisión multicriterio ponderadas y cuadro comparativo global.
- Evidencia real de configuración, escaneo y analítica en Uniqode.
- Verificación técnica independiente del protocolo iBeacon.
- Dos propuestas de servicios interactivos con KPI y consideraciones de privacidad.

---

## Arquitectura

```mermaid
flowchart TD
    A[Cartel inteligente QR/NFC] --> B[Uniqode - QR dinamico]
    B --> C[Landing page movil - Historia, Audio, Trivia]
    C --> D[Panel de analitica - Escaneos, GPS, dispositivo]

    E[App White Label Bleesk] --> F[Balizas iBeacon por stand]
    F --> G[Contenido disparado por proximidad]
    G --> H[Panel de analitica - Visitas, permanencia]

    D & H --> I[Evidencia documentada en el informe]
```

---

## 📁 Contenido del Repositorio

<table align="center">
  <tr>
    <th>Archivo</th>
    <th>Descripción</th>
  </tr>
  <tr>
    <td><code>Desarrollo Proyecto Alejandro De Mendoza.pdf</code></td>
    <td>📄 Informe final completo con el análisis de las seis plataformas (Uniqode, TapSpot, Ventipix, Bleesk, Kontakt.io, Estimote), las matrices de decisión, el cuadro comparativo global y las dos propuestas de servicio</td>
  </tr>
  <tr>
    <td><code>WEBSITE 12_8_2026.png</code></td>
    <td>🔳 Código QR dinámico real generado en Uniqode, listo para imprimir, verificado y funcional (redirige a la página piloto de la Ruta Patrimonial)</td>
  </tr>
  <tr>
    <td><code>Imagenes/</code></td>
    <td>🖼️ Evidencia fotográfica completa: registro y configuración en Uniqode, generación y escaneo del QR, panel de analítica con datos reales de escaneo, intento de descarga de la app de Bleesk y prueba técnica independiente de verificación de una trama iBeacon mediante Bluetooth LE Explorer</td>
  </tr>
</table>

> ℹ️ El repositorio versiona **únicamente el PDF final, el QR y las evidencias fotográficas**. El documento editable (`.docx`) y el enunciado original de la actividad quedan excluidos.

---

## 🔎 Metodología Aplicada

1. 📚 Revisión de las tecnologías de proximidad: códigos QR, etiquetas NFC y balizas Bluetooth (iBeacon/Eddystone).
2. 🔍 Selección y evaluación de tres plataformas por apartado (QR/NFC y balizas Bluetooth).
3. 🧮 Construcción de matrices de decisión multicriterio ponderadas por plataforma.
4. 🧪 Registro, configuración y prueba real en Uniqode: generación, escaneo y analítica del QR dinámico.
5. 📶 Verificación de disponibilidad de la app Bleesk y prueba técnica independiente de una trama iBeacon con Bluetooth LE Explorer.
6. 🗺️ Diseño de dos propuestas de servicio interactivo con KPI y consideraciones de privacidad.

---

## 📂 Estructura del Proyecto

```
carteles-inteligentes-qr-nfc-ble/
│
├── 📄 Desarrollo Proyecto Alejandro De Mendoza.pdf   # Informe final
├── 🔳 WEBSITE 12_8_2026.png                          # Código QR dinámico (Uniqode)
├── 🖼️ Imagenes/                                       # Evidencia fotográfica (38 archivos)
│   ├── 1.png ... 27.png
│   ├── Imagen 1 celular.jpeg ... Imagen 10 celular.jpeg
│   └── Logo.webp
└── 📄 README.md
```

---

## 📡 Plataformas Analizadas

<div align="center">

![Uniqode](https://img.shields.io/badge/Uniqode-Seleccionada%20QR%2FNFC-2ea44f?style=for-the-badge)
![TapSpot](https://img.shields.io/badge/TapSpot-QR%2FNFC-004c97?style=for-the-badge)
![Ventipix](https://img.shields.io/badge/Ventipix-QR%2FNFC-003399?style=for-the-badge)
![Bleesk](https://img.shields.io/badge/Bleesk-Seleccionada%20BLE-2ea44f?style=for-the-badge)
![Kontakt.io](https://img.shields.io/badge/Kontakt.io-BLE-c60b1e?style=for-the-badge)
![Estimote](https://img.shields.io/badge/Estimote-BLE-fcd116?style=for-the-badge)

</div>

---

## 👨‍💻 Autor

<div align="center">

**Alejandro De Mendoza**

Laboratorio desarrollado en el marco de la asignatura **Tecnologías Emergentes**

[![GitHub](https://img.shields.io/badge/GitHub-AlejoTechEngineer-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AlejoTechEngineer)

</div>

---

<div align="center">

### 📡 *De la proximidad física a la interacción digital: QR, NFC y balizas Bluetooth como puentes entre el cartel físico y el servicio inteligente*

</div>
