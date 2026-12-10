# WOT-IA

WOT-IA (Wizards of Technology) es una aplicación de escritorio para Windows que reúne en una sola ventana tus chats de Claude Code por proyecto, con un equipo de IA que trabaja para ti: Opus como líder, subagentes de Claude y trabajadores con modelos gratuitos.

## Qué incluye

- **Chats de Claude Code por proyecto:** terminal integrada, lectura y búsqueda de chats guardados, y proyectos que puedes fijar, ordenar u ocultar.
- **Equipo en vivo:** en cada chat ves quién está trabajando (líder, subagentes y trabajadores externos), con qué modelo y en qué tarea.
- **Trabajadores gratuitos:** NVIDIA NIM, OpenCode, free-claude-code y Antigravity leen, analizan y escriben código por ti. Cada uno usa el mejor modelo disponible y, si uno falla o se agota, pasa al siguiente.
- **Tres modos:** *Máximo* (todo con Claude), *Equilibrado* (primero los trabajadores gratis y Claude de respaldo) y *Ahorro* (solo gratis). Al ~90 % de tu cuota de Claude pasa solo a Ahorro.
- **Relevo de líder:** si Opus llega al 95 % de su cuota o se agota, tus chats continúan con un líder suplente gratuito, y Opus retoma el control cuando la cuota se reinicia.
- **Chat con modelos gratis:** Claude Code a través de free-claude-code, sin gastar tu cuota de Claude.
- **Respaldo y perfil:** tus chats y tu configuración se guardan en repositorios privados tuyos de GitHub.
- **Tienda de complementos** (skills, MCP y plugins) y **Magito**, el mago que acompaña tu trabajo.

## Descargar

Ve a [Releases](../../releases/latest) y descarga `WOT-IA-Setup-X.Y.Z.exe`. Después de instalarla, la app se actualiza sola.

## Requisitos

- Windows 10 u 11 (64 bits).
- Claude Code, que el asistente de la primera ejecución ayuda a instalar. Para los trabajadores gratuitos, una clave gratuita de NVIDIA NIM o las herramientas que elijas (la app ayuda a instalarlas).
- Una cuenta de GitHub si quieres respaldo de chats y sincronización de tu perfil (ambos van a repositorios privados tuyos).

## Certificado autofirmado

El instalador está firmado con un certificado propio, no con uno de una entidad comercial, por lo que Windows SmartScreen puede avisar al instalar. Para que las actualizaciones automáticas se acepten sin avisos, puedes confiar en el certificado público de WOT-IA: descarga `wot-ia.cer` de este repositorio e instálalo en «Entidades de certificación raíz de confianza» y «Editores de confianza» de tu usuario, o usa el botón «Confiar en el certificado» en Ajustes → Actualizaciones. El archivo `.cer` contiene solo la parte pública.

## Actualizaciones

WOT-IA busca versiones nuevas al arrancar y cada 6 horas, las descarga en segundo plano y te avisa cuando están listas.
