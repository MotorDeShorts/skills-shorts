# Instalar, actualizar y quitar

Lo normal está en el [README](README.md). También puedes hacerlo a mano: descomprime la carpeta, abre una terminal dentro y ejecuta `python3 install.py` (en Windows, `python install.py`).

Copia las cuatro skills a `.claude/skills`, en tu carpeta de usuario, y crea una carpeta propia (`~/.cache/shorts-skills`, o `%LOCALAPPDATA%\shorts-skills` en Windows) con lo que necesita. Si no tienes Blender, descarga el oficial (unos 400 MB). No pide contraseña de administrador. Si ya había una skill con el mismo nombre, la mueve a `.claude/skills-backup`; no la borra.

| Quiero | Haz esto |
|---|---|
| solo una skill | `python3 install.py --only relief-map` |
| las skills en un solo proyecto | `python3 install.py --project /ruta/a/mi/proyecto` |
| los tiempos de cada palabra de mi voz | `python3 install.py --voice` (gratis; baja un modelo de unos 480 MB la primera vez) |
| ver qué falta sin instalar nada | `python3 install.py --check` |
| actualizar | descarga otra vez la carpeta y repite la instalación |
| quitarlas | borra las cuatro carpetas de `.claude/skills` y la carpeta propia de arriba |

## Si algo falla

- **No encuentra Blender**: repite la instalación y lo descarga.
- **No encuentra python3**: en Mac, ejecuta `xcode-select --install`; en Windows, instálalo desde python.org y marca «Add to PATH».
- **Un render va muy lento**: pide primero una imagen fija. Cierra otros programas pesados y renderiza las cosas de una en una.
- **Claude pide permiso antes de ejecutar algo**: es normal. Lee lo que quiere hacer y contesta.
