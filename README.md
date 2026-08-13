<div align="center">

# Servicios mediante Carteles Inteligentes - QR, NFC y Balizas Bluetooth
## Tecnologías Emergentes - Análisis de Plataformas y Propuesta de Servicios Interactivos

</div>

---

Este repositorio contiene la evidencia y el informe final del **Laboratorio de Tecnologías Emergentes: Servicios mediante Carteles Inteligentes**, desarrollado mediante el análisis de plataformas de gestión de códigos QR, etiquetas NFC y balizas Bluetooth (iBeacon/Eddystone), con propuestas de servicios interactivos reales probados sobre Uniqode y Bleesk.

## Contenido del repositorio:

- `Desarrollo Proyecto Alejandro De Mendoza.pdf` → Informe final completo con el análisis de las seis plataformas (Uniqode, TapSpot, Ventipix, Bleesk, Kontakt.io, Estimote), las matrices de decisión, el cuadro comparativo global y las dos propuestas de servicio (Ruta Patrimonial Inteligente en La Candelaria y UNIR Innovation Fair).
- `WEBSITE 12_8_2026.png` → Código QR dinámico real generado en Uniqode, listo para imprimir, verificado y funcional (redirige a la página piloto de la Ruta Patrimonial).
- `Imagenes/` → Evidencia fotográfica completa de las pruebas realizadas: registro y configuración en Uniqode, generación y escaneo del QR, panel de analítica con datos reales de escaneo, intento de descarga de la app de Bleesk, y prueba técnica independiente de verificación de una trama iBeacon mediante Bluetooth LE Explorer.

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

## Plataformas analizadas:

**Apartado 1 - QR/NFC:** Uniqode (seleccionada), TapSpot, Ventipix
**Apartado 2 - Balizas Bluetooth:** Bleesk (seleccionada), Kontakt.io, Estimote

## Evidencia incluida en el informe

Cada propuesta cuenta con:
- Matriz de decisión multicriterio ponderada.
- Cuadro comparativo global de las seis plataformas.
- Capturas reales de configuración y prueba en Uniqode (registro, QR dinámico, escaneo, analítica con geolocalización).
- Verificación real de disponibilidad de la app de Bleesk y prueba técnica independiente del protocolo iBeacon mediante Bluetooth LE Explorer.
- Indicadores clave (KPI) y consideraciones de privacidad para cada propuesta.

## Autor:

Este laboratorio fue desarrollado en el marco de la asignatura **Tecnologías Emergentes**.

- ***Alejandro De Mendoza*** – [Perfil GitHub](https://github.com/AlejoTechEngineer)
