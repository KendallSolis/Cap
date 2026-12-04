# Cambios de seguridad — Cap (copia de KendallSolis)

**Revisión:** 2026-12-03, sobre el commit `a91ab1c` (2026-12-03) de `CapSoftware/Cap`.
**Riesgo:** medio. **No es malicioso.** El detalle está en `REVISION.md`, sección 6, hallazgos 6-1 a 6-10.

## Cambios de código

**Ninguno.** El código de Cap no se modificó. Los riesgos encontrados se controlan con ajustes de la app y con la forma de usarla, así que no hace falta compilar una versión propia. La app se instala con el instalador oficial firmado.

## Instalador verificado (no compilado aquí)

| Dato | Valor |
|---|---|
| Archivo | `instaladores\6-cap\Cap_0.6.3_x64-setup.exe` (129,2 MB) |
| Origen | `cdn.crabnebula.app`, el mismo destino que usa la ruta de descarga oficial de `apps/web` |
| SHA256 | `2B24EE786E65925138B141AFF5B05FFF3E375E92A91AB95BE8D952E96D92F1EC` |
| Firma de Windows (Authenticode) | Válida. Firmante: SignPath Foundation; emisor: GlobalSign GCC R45 CodeSigning CA 2020 |
| Firma de actualización (minisign) | Válida contra `UPDATER_PUBLIC_KEY` de `apps/desktop-gpui/src/installer.rs`. La comprobó la sesión «mente open sorce». |
| Windows Defender | Sin amenazas |

El release `cap-v0.6.3` de GitHub no trae instalador, así que no hay un checksum de GitHub con qué compararlo. La confianza viene de las dos firmas.

## Qué apagar o cómo usarlo al abrir la app

1. **Usar el modo «Studio»**, que graba todo en local y no pide cuenta. No usar «Instant»: sube la grabación a cap.so y el video queda público para cualquiera que tenga el enlace (6-1).
2. **Apagar «Capturar teclado»** en Ajustes. Viene prendido y guarda en un archivo cada tecla que presionas mientras grabas, contraseñas incluidas (6-2).
3. **Apagar «Compartir telemetría anónima»** en Ajustes → General → Privacidad (6-7).
4. **No usar `cap update`.** Baja un script de cap.so y lo ejecuta sin verificarlo (`irm | iex`) (6-3). La app de escritorio se actualiza sola, con firma.
5. **No usar `cap agents install`.** Escribe una skill en `~/.claude/skills` y un MCP en `~/.claude.json` (6-4). Si alguna vez se quiere, va por el instalador `.ps1` con respaldo.
6. Dejar apagada la función «Reuniones» (6-6). Ya viene apagada.

## Pruebas

No aplica: no hubo cambios de código. Se verificó el instalador (tabla de arriba).

## Análisis estático con REA 7.0.0 (2026-12-03)

Se corrió `rea audit-release-exposure` sobre `Cap_0.6.3_x64-setup.exe`, solo leyendo:
- No hay archivos de depuración al lado (`.pdb`, `.map`) ni rutas de compilación (PDB) en el instalador.
- Las dependencias de Rust y las rutas de Go quedan como «desconocido», porque el contenido del instalador va comprimido.
- **Límite:** REA no abre instaladores NSIS (`unsupported_target: pe`) y en la PC no hay 7-Zip, así que no se pudo listar ni buscar dominios dentro de la app instalada. Para hacerlo habría que instalar 7-Zip (no se hizo) o analizar la carpeta ya instalada, solo leyendo. La confianza sigue viniendo de las dos firmas (Authenticode y minisign) y de Defender.

## Análisis estático de la app ya instalada (2026-12-03)

La carpeta `C:\Users\kenda\AppData\Local\Cap` se revisó solo leyendo, sin abrir la app: con `rea audit-release-exposure` y con una extracción de URLs (ASCII y UTF-16) de `Cap.exe`, `cap-cli.exe` y `cap-muxer.exe`.

- **Firmas:**
  - `Cap.exe`, `cap-cli.exe` y `cap-muxer.exe`: firmados por SignPath Foundation.
  - `dxcompiler.dll`, `dxil.dll` y las de `onnxruntime`: firmadas por Microsoft.
  - Sin firma, lo habitual en estas piezas: las DLL de FFmpeg (`avcodec`, `avformat`, etc.) y `uninstall.exe`.
- **Binarios raros:** ninguno. Todo corresponde al código: FFmpeg, DirectX Shader Compiler y ONNX Runtime (transcripción local). Además trae fondos, música y licencias.
- **REA:** solo marca `cap_gpui.pdb`, el nombre del archivo de depuración (riesgo bajo, normal). No es Electron, así que no aplican los fuses.
- **Dominios en los binarios:** coinciden con la fase 1:
  - cap.so, l.cap.so y help.cap.so
  - cap.link (Discord)
  - cdn.crabnebula.app (actualizaciones con firma)
  - github.com/CapSoftware/transcription-models y huggingface.co (modelos de transcripción, 6-9)
  - s3.amazonaws.com (solo si configuras tu propio S3)

  Hay 4 que no estaban en la lista, todos inofensivos:
  - `hooks.slack.com`: texto de ejemplo del campo donde tú pondrías tu propio webhook de Slack, más la regla que lo borra de los registros (`settings_pages.rs:6631`, `log_redaction.rs:35`);
  - `cap.openstatus.dev`: página de estado, solo desde el menú Ayuda (`menus.rs:215`);
  - `registry.npmjs.org/playwright-core`: lockfile de la skill `cap-demo` dentro de `cap-cli`; solo se usaría con `cap agents install`, que no se debe usar (6-4);
  - `basement.studio`: créditos de una fuente tipográfica incluida.
- **Telemetría escondida:** no hay. Se buscaron PostHog, Sentry, Mixpanel, Amplitude, Segment, Datadog, Google Analytics y endpoints `telemetry.*` o `/v1/events`, sin resultados.
