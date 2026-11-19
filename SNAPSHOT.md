# DevPorts: Snapshot
> Actualizado: 2026-11-19 · Estructura del contrato del kit (K2-D17); los hechos son los de la última sesión de trabajo, 2026-11-19 (capturas de UXR-10.4) · Detalle completo: [ASSET.md](ASSET.md)

## Dónde quedé

🚧 v0.1 en pruebas: núcleo, CLI y app de barra construidos y verificados contra la máquina real (procesos, Docker Desktop, launchd). Las pruebas de PRUEBAS.md existen todas y una guarda las exige. Instalada en `~/Applications/DevPorts.app`. UXR-1 a UXR-6 y UXR-7.1 completos; UXR-7.2 cerrado ([informe](docs/audits/2026-10-18-uxr-7-2.md)). Tema claro/oscuro e idioma es/en implementados ([plan](docs/plan/tema-e-idioma.md), UXR-9.0 a 9.8 hechas y M-16 aprobada); UXR-10 (rediseño visual, ADR-042) implementado y con 52 capturas guardadas en `docs/audits/evidencia/uxr-10/` (UXR-10.4 sigue abierta solo por M-17); UXR-11 (pulido del panel) hecho y comprobado en la app instalada. Plan de robustez ROB ejecutado el 2026-11-04 (16 de 18 tareas; ver [plan](docs/plan/robustez-y-deuda.md) y ARCHIVES). `devports doctor` (ADR-044) y el aviso de proyecto fuera del alcance ya existen; reinstalar con `tools/install.sh` para usarlos.

## Próximo paso

Solo quedan las puertas humanas: G1 (3 días de uso real, E1–E7, revisión del portafolio), G2 (5 días de uso diario) y reiniciar el Mac una vez (M-15). Quedan además las correcciones UXR restantes (TASKS.md).

## Bloqueos

- (ninguno)

## Decisiones pendientes de David

- M-17: comprobación nativa del rediseño visual (UXR-10).
- ROB-4.4 (comprobación nativa) y ROB-5.4 (opcional).
- Nombre y licencia, en la Fase 4.

## Verificado y no verificado

- Verificado (2026-11-19): en `ui/`, `typecheck`, `lint`, `format:check` y `pnpm test` (310 pruebas en 26 archivos) en verde; 52 capturas del panel en navegador con datos de ejemplo (claro/oscuro × es/en), revisadas a ojo por muestreo, no una por una.
- Verificado (2026-11-04, ARCHIVES «ROB»): `tools/check.sh full` en verde y, en `ui/`, `typecheck`, `lint`, `format:check` y `pnpm test` (309 pruebas). Núcleo, CLI y app de barra contra la máquina real.
- No verificado: G1 y G2 (uso real, humanas), M-15 (reinicio del Mac), M-17, ROB-4.4 y la comprobación del aviso con un servidor real fuera de las raíces. Las capturas son del navegador, no de la app nativa; `tools/check.sh` y Rust no se corrieron el 2026-11-19.

## Comandos para retomar

```bash
git branch --show-current
git status --short
python3 .dcl/dcl.py doc-check
tools/check.sh full
```

---

## ⏳ Pendiente de escribir
> Decisiones confirmadas en conversación que no llegaron a un artefacto formal.

*(vacío)*

---

## 📁 Archivos de detalle

| Archivo | Contenido | Cuándo cargarlo |
|---|---|---|
| [TASKS.md](TASKS.md) | Cola de trabajo, puertas y protocolo para retomar | Siempre |
| [CLAUDE.md](CLAUDE.md) | Reglas del proyecto y cómo retomar en frío | Al iniciar sesión |
| [ASSET.md](ASSET.md) | Ficha completa del asset | Al trabajar en el asset |
| [docs/verificacion-fase0.md](docs/verificacion-fase0.md) | Resultado de V1 a V12 y lo que falta para la puerta G0 | Antes de decidir G0 |
| [docs/DECISIONES.md](docs/DECISIONES.md) | ADR-001 a ADR-041 y puntos abiertos (fuente de verdad) | Siempre antes de implementar |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Fases, tareas y puertas | Para planificar |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | Diseño técnico y verificaciones V1 a V12 | Al construir |
| [docs/CLI.md](docs/CLI.md) | Comandos, códigos de salida, mensajes | Al construir el CLI |
| [docs/MANIFIESTO.md](docs/MANIFIESTO.md) | Esquemas YAML y algoritmos de identidad | Al construir el núcleo |
| [docs/PRUEBAS.md](docs/PRUEBAS.md) | Estrategia y catálogo de pruebas | Al escribir pruebas |
| [docs/PRD.md](docs/PRD.md) | Requisitos y criterios de aceptación | Para validar alcance |
