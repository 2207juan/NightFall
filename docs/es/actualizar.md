# Actualizar Nightfall

## Instalación normal

Desde cualquier carpeta de la terminal, como tu usuario habitual:

```bash
night-update
```

- **64 bits** actualiza Nightfall y la base del sistema.
- **32 bits** actualiza el escritorio y el compositor. Si instalaste la ISO i686 del 20 de diciembre de 2026, sigue una vez los pasos del [canal i686 firmado](https://github.com/2207juan/NightFall/releases/tag/packages-i686).

Confirma el resumen y autentícate cuando el sistema lo pida. Puedes actualizar desde tu instalación existente.

Para consultar versiones y si hace falta reiniciar:

```bash
night-update status
```

**Requiere Nightfall instalado y un repositorio oficial de actualizaciones habilitado con paquetes publicados para tu arquitectura.** Si falta, `night-update configure` puede configurarlo cuando ese canal esté disponible. Un cambio subido a GitHub no llega a otros equipos hasta que se publican sus paquetes firmados. No uses paquetes de 64 bits en i686.

## Quienes trabajan con el código (64 bits)

La carpeta puede llamarse como quieras, incluso tener espacios. Entra en la raíz del **código completo**, donde existe `applications/night-update`; este repositorio público contiene la presentación y las guías.

```bash
cd "/ruta/a/tu/carpeta-del-codigo"
git pull --ff-only
python3 applications/night-update local "$PWD"
```

Esto compila e instala el escritorio y compositor locales; recuerda esa ruta para tu usuario. No actualiza todo el sistema salvo con `--with-system`. Después, `night-update` usa esa copia y también actualiza el sistema, pero **no ejecuta `git pull`**. Si mueves la carpeta, registra de nuevo su ruta con el comando `local`.

Si Git avisa de cambios locales, consérvalos y resuélvelos antes de continuar. Tras actualizar el compositor, cierra sesión y vuelve a entrar; sigue la indicación de reinicio si cambia el kernel.

[← Instalación](installation.md) · [English](../en/updating.md)
