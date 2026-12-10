# WOT-IA

WOT-IA (Wizards of Technology) es una aplicación de escritorio para Windows que reúne en una sola ventana tus chats de Claude Code (o Gemini) por proyecto: terminal integrada, lectura de chats guardados, respaldo en tu propio repositorio privado de GitHub, tienda de complementos y trabajadores con modelos gratuitos.

## Descargar

Ve a [Releases](../../releases/latest) y descarga `WOT-IA Setup X.Y.Z.exe`. Después de instalar, la app se actualiza sola.

## Requisitos

- Windows 10 u 11 (64 bits).
- Una cuenta de GitHub si quieres respaldo de chats y sincronización de tu perfil (ambos van a repositorios privados tuyos).
- Claude Code o Gemini, que el asistente de la primera ejecución ayuda a instalar.

## Certificado autofirmado

El instalador está firmado con un certificado propio, no con uno de una entidad comercial, por lo que Windows SmartScreen puede avisar al instalar. Para que las actualizaciones automáticas se acepten sin avisos, puedes confiar en el certificado público de WOT-IA: descarga `claude-equipo.cer` de este repositorio e instálalo en «Entidades de certificación raíz de confianza» y «Editores de confianza» de tu usuario, o usa el botón «Confiar en el certificado» en Ajustes → Actualizaciones. El archivo `.cer` contiene solo la parte pública.

## Actualizaciones

WOT-IA busca versiones nuevas al arrancar y cada 6 horas, las descarga en segundo plano y te avisa cuando están listas.