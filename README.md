# devops.green: descargas

Versiones de la app de escritorio de [devops.green](https://devops.green). Este repositorio solo guarda los archivos de
cada versión: el código no está aquí.

| Sistema | Archivo |
| --- | --- |
| Windows 10 y 11 (x64) | [`devops-green-windows-x64.zip`](https://github.com/mgodoyr/devops-green-descargas/releases/latest/download/devops-green-windows-x64.zip) |
| macOS con chip Apple (M1 o posterior) | [`devops-green-macos-apple-silicon.zip`](https://github.com/mgodoyr/devops-green-descargas/releases/latest/download/devops-green-macos-apple-silicon.zip) |
| macOS con Intel | [`devops-green-macos-intel.zip`](https://github.com/mgodoyr/devops-green-descargas/releases/latest/download/devops-green-macos-intel.zip) |
| Linux x64 | [`devops-green-linux-x64.tar.gz`](https://github.com/mgodoyr/devops-green-descargas/releases/latest/download/devops-green-linux-x64.tar.gz) |

Los nombres son los mismos en todas las versiones: los enlaces de arriba siempre bajan la última.

## Instalar

- **Windows:** descomprime el zip (clic derecho, "Extraer todo") y abre `devops-green.exe`. No necesita permisos de
  administrador. Si aparece "Windows protegió su PC", pulsa "Más información" y "Ejecutar de todas formas": el aviso
  sale porque la app todavía no tiene firma de editor, no porque se haya encontrado algo malo.
- **macOS:** descomprime el zip y arrastra `devops.green.app` a Aplicaciones. La primera vez ábrela con clic derecho, "Abrir"
  (la app no está notarizada). En macOS 15 o posterior, si no aparece la opción: Ajustes del Sistema, Privacidad y
  seguridad, "Abrir igualmente".
- **Linux:** `tar xzf devops-green-linux-x64.tar.gz` y abre `./devops-green/devops-green`. Necesita GTK 3 y WebKitGTK 4.1
  (`sudo apt install libgtk-3-0 libwebkit2gtk-4.1-0` en Debian o Ubuntu).

La app se actualiza sola. `devops-green-windows-x64-instalador.exe` es el instalador con el que se actualizan las instalaciones hechas en
Archivos de programa con versiones anteriores; para instalar por primera vez usa el zip.

## Comprobar el archivo

`SHA256SUMS` trae la huella SHA-256 de cada archivo de la versión. `latest.json` describe la versión con la misma
información y va firmado: la app verifica la firma antes de actualizarse.

```
Get-FileHash -Algorithm SHA256 .\devops-green-windows-x64.zip     # Windows (PowerShell)
shasum -a 256 devops-green-macos-apple-silicon.zip                         # macOS
sha256sum devops-green-linux-x64.tar.gz                               # Linux
```

Guía completa: <https://devops.green/docs/instalacion>
