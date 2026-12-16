# AMIGA – Una amiga que te escucha

Aplicación móvil de acompañamiento emocional que une inteligencia artificial y psicólogos reales, para adultos de 18 a 45 años en Colombia con ánimo bajo o ansiedad leves a moderados.

**ACT 02 – Validación de mercado y arquitectura funcional de una solución móvil**
Móvil Marketing, Aplicaciones y Monetización · Especialización en Marketing Digital · ESEIT · Docente: Oscar Andrés Moreno Ortiz

**Equipo 3:** Luisa Fernanda Viatela Basto, Andrea González, Ingrid Pinto Suárez, Daniela Álvarez Parra y Gustavo Andrés Mojica López.

## Enlaces

| Recurso | Enlace |
|---|---|
| Prototipo en línea (se instala en el celular) | Pendiente: pegar el enlace de GitHub Pages |
| Video de sustentación (YouTube, no listado) | Pendiente: pegar el enlace |
| Documento PDF | [entregables/AMIGA_ACT02.pdf](entregables/AMIGA_ACT02.pdf) |
| Diapositivas | [diapositivas/AMIGA_Diapositivas_ACT02.pdf](diapositivas/AMIGA_Diapositivas_ACT02.pdf) |
| Mapa de funcionalidad | [mapa-funcional/mapa_funcional_amiga.png](mapa-funcional/mapa_funcional_amiga.png) |

## Contenido del repositorio

| Carpeta | Qué contiene |
|---|---|
| raíz (`index.html`, `manifest.json`, `sw.js`, iconos) | El prototipo funcional como aplicación web progresiva (PWA) |
| `entregables/` | Documento ACT 02 en PDF y Word, y guion del video |
| `diapositivas/` | Presentación de la sustentación en PDF y cada diapositiva en PNG |
| `mapa-funcional/` | Diagrama de los 10 módulos y la navegación |
| `prototipo/capturas/` | Capturas de 9 pantallas del prototipo |
| `FIREBASE.md`, `firebase-config.js`, `firestore.rules` | Guía y archivos para conectar la app a una base de datos en Firebase y usar el panel del equipo con clientes reales |
| `investigacion/` | Resultados de la encuesta en Google Forms (7 respuestas), resumen en CSV y gráfica de hallazgos |

## Cómo probar la app

1. Abre el enlace de GitHub Pages en el celular.
2. En Android (Chrome): menú ⋮ → «Instalar aplicación». En iPhone (Safari): Compartir → «Agregar a inicio».
3. Crea una cuenta de prueba con cualquier alias y correo. Los datos se guardan solo en tu dispositivo.

Es un prototipo: no cobra dinero, no agenda citas reales y no envía correos. Los nombres de psicólogos y los horarios son de ejemplo. Las líneas de ayuda sí son reales: **Línea 106** (salud mental, 24 horas), **WhatsApp 300 754 8933** (Bogotá) y **123** (emergencias).

## Panel del equipo

En `#admin` (por ejemplo `https://TU-USUARIO.github.io/amiga-act02/#admin`) está el panel donde el equipo ve en vivo las alertas de riesgo, las citas y el ánimo de los usuarios, y confirma citas. Sin Firebase funciona en modo demostración: app y panel en dos ventanas del mismo navegador. Con Firebase (ver FIREBASE.md) funciona entre dispositivos.

## Tecnología

- Fase 1: PWA en HTML, CSS y JavaScript, sin servidor; funciona sin conexión después de abrirla una vez.
- Fase 2 (propuesta): app multiplataforma en Flutter para Google Play y App Store.
- Tecnología 4.0: inteligencia artificial conversacional con detección de riesgo y derivación a psicólogos (en el prototipo, simulada con reglas).

## Derechos de autor

© 2026 Luisa Fernanda Viatela Basto, creadora y desarrolladora de AMIGA. **Todos los derechos reservados.** El repositorio es público solo para su revisión académica; no se concede ningún permiso para copiar, modificar, distribuir o usar comercialmente el código, el diseño, los textos, las imágenes ni la marca AMIGA. Ver el archivo [LICENSE](LICENSE).
