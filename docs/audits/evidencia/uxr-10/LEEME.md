# UXR-10: capturas del rediseño visual

Capturas del panel con el sistema nuevo (ADR-042), tomadas el 2026-11-19.

## Cómo se tomaron

- Origen: `pnpm dev` en `ui/` (vite, `http://localhost:5173/`), que en el navegador usa los datos de ejemplo de `ui/src/mock.ts` (proyecto inventado `tienda-demo`, ver `docs/UI-REFERENCIA.md`).
- Captura: Chrome sin cabeza controlado por el protocolo de depuración, a 380×520 con escala 2 (PNG de 760×1040). El tema se fijó con la preferencia de color del sistema (claro u oscuro) y el idioma con el idioma del navegador (`es-CL` o `en-US`); en cada captura se comprobó que `data-theme` y `lang` de la página coincidían con lo pedido.
- Las hojas se abrieron pulsando el botón real de la vista (no se simuló nada): Configuración desde el engranaje, Gestionar proyectos en Compartidos, Adoptar, Reclasificar, Ignorar y Ver ignorados en Sin proyecto, y las confirmaciones Terminar (Atención) y Detener (Sin proyecto).

## Nombres

`<vista>-<tema>-<idioma>.png`, con tema `light` o `dark` e idioma `es` o `en`.

| Vista o hoja | Archivo |
|---|---|
| Atención | `attention-*` |
| Proyectos | `projects-*` |
| Compartidos | `shared-*` |
| Sin proyecto | `orphans-*` |
| Actividad | `activity-*` |
| Configuración | `sheet-settings-*` |
| Gestionar proyectos | `sheet-consumers-*` |
| Adoptar | `sheet-adopt-*` |
| Reclasificar | `sheet-classify-*` |
| Ignorar | `sheet-ignore-*` |
| Ver ignorados | `sheet-ignored-*` |
| Confirmar terminar | `sheet-confirm-end-*` |
| Confirmar detener | `sheet-confirm-stop-*` |

Total: 52 capturas (5 vistas + 8 hojas y confirmaciones, × 2 temas × 2 idiomas).

## Límites

- Son capturas del navegador con datos de ejemplo, no de la app nativa: no muestran el panel opaco con esquinas redondeadas del webview de Tauri. Eso es M-17 y lo comprueba David; estas capturas no lo reemplazan.
- Cada vista se capturó en su estado inicial (sin desplazar): en Atención y Proyectos el contenido sigue bajo la barra de pestañas.
- No se capturaron estados de error o vacío (Docker apagado, núcleo caído), ni el desplegable «Detalles de».
