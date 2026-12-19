# Updating Nightfall

## Installed system

Run this as your normal user from any terminal directory:

```bash
night-update
```

Updates Nightfall and system packages from configured repositories. You do not need to download this GitHub repository or reinstall the ISO. Review the package summary and authenticate when prompted.

Check installed versions and restart advice:

```bash
night-update status
```

**Requires an installed Nightfall system and an enabled official update repository with published packages for your architecture.** If missing, `night-update configure` can configure it when that channel is available. GitHub changes reach other computers only after signed packages are published. Never use 64-bit packages on i686.

## Working with source code (64-bit)

Your folder can have any name, including spaces. Open the **full source checkout** containing `applications/night-update`; this public repository contains the presentation and documentation.

```bash
cd "/path/to/your/source-folder"
git pull --ff-only
python3 applications/night-update local "$PWD"
```

Builds and installs the local desktop and compositor, and remembers this path for your user. A full system update is optional with `--with-system`. Afterwards, `night-update` uses that checkout and also updates the system, but **does not run `git pull`**. If you move the checkout, register its new location with `local` again.

If Git reports local changes, keep and resolve them before continuing. After a compositor update, log out and back in; follow reboot advice when the kernel changes.

[← Installation](installation.md) · [Español](../es/actualizar.md)
