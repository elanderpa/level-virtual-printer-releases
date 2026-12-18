# Level Virtual Printer

Convierte tu equipo en una impresora térmica virtual. Recibe comandos ESC/POS por TCP RAW, revisa recibos de 58 y 80 mm y añade anotaciones sin modificar el original. Puedes copiar la imagen, exportar PNG o imprimir y guardar como PDF.

## Descargas

| Sistema | Descargar 0.1.0-beta.2 |
| --- | --- |
| Windows x64 | [EXE](https://github.com/elanderpa/level-virtual-printer-releases/releases/download/v0.1.0-beta.2/level-virtual-printer-0.1.0-beta.2-windows-x86_64.exe) |
| Mac con Apple Silicon | [DMG](https://github.com/elanderpa/level-virtual-printer-releases/releases/download/v0.1.0-beta.2/level-virtual-printer-0.1.0-beta.2-darwin-aarch64.dmg) |
| Mac con Intel | [DMG](https://github.com/elanderpa/level-virtual-printer-releases/releases/download/v0.1.0-beta.2/level-virtual-printer-0.1.0-beta.2-darwin-x86_64.dmg) |
| Linux x64 | [AppImage](https://github.com/elanderpa/level-virtual-printer-releases/releases/download/v0.1.0-beta.2/level-virtual-printer-0.1.0-beta.2-linux-x86_64.AppImage) |
| Debian y Ubuntu x64 | [DEB](https://github.com/elanderpa/level-virtual-printer-releases/releases/download/v0.1.0-beta.2/level-virtual-printer-0.1.0-beta.2-linux-x86_64.deb) |

[Versiones y firmas](https://github.com/elanderpa/level-virtual-printer-releases/releases). Este repositorio contiene la distribución pública de la aplicación.

Esta beta incluye firmas del actualizador. No cuenta con notarización de Apple ni firma Authenticode. El sistema puede advertir o bloquear la instalación. Conserva las protecciones del equipo.

## Primera prueba

1. Elige el ancho del papel y prueba una impresión local.
2. Para recibir por red, activa la impresora en una red de confianza. Configura el emisor con la IP y el puerto que muestra la aplicación. TCP RAW admite conexiones sin contraseña.
3. Envía una prueba sin datos personales. El emulador admite un subconjunto de ESC/POS y funciona independientemente del software emisor.

El historial es temporal. Exporta lo que necesites antes de cerrar o reiniciar. Busca nuevas versiones en Ajustes. En Linux, usa AppImage para actualizar desde la aplicación o instala manualmente cada DEB.
