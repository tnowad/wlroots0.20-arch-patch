# wlroots0.20 Arch Linux patch — Xwayland selection self-loop

Local Arch Linux package build for `wlroots0.20 0.20.2` with a fix for the Xwayland selection ownership self-loop that can freeze Sway (or leave it spinning with leaked X windows and pipe fds) when using X11 apps such as Ardour, GIMP, or JetBrains IDEs.

## What is patched

Patch: [`xwayland-selection-loop.patch`](xwayland-selection-loop.patch)

- Tracks Xwayland `TARGETS` sync requests with dedicated incoming transfer windows.
- Cancels pending `TARGETS` sync requests on X11/Wayland ownership changes.
- Defers releasing an unconfirmed proxy selection claim until XFixes confirms it, using the claim timestamp.
- Rejects forwarding an Xwayland selection source back through the outgoing X11 selection path.

## Package

Built package: [`wlroots0.20-0.20.2-2-x86_64.pkg.tar.zst`](wlroots0.20-0.20.2-2-x86_64.pkg.tar.zst)

Install:

```bash
sudo pacman -U wlroots0.20-0.20.2-2-x86_64.pkg.tar.zst
```

Then save your work and restart Sway/session so the patched library is loaded.

## Rebuild

Requires Arch `base-devel`, `meson`, `ninja`, `vulkan-headers`, and `xorg-xwayland`. The package uses the official Arch `wlroots0.20` PKGBUILD plus this local patch.

```bash
makepkg -f --skipinteg
sudo pacman -U wlroots0.20-0.20.2-2-x86_64.pkg.tar.zst
```

`--skipinteg` skips PGP signature verification of the upstream git tag; remove it if the wlroots signing keys are imported in your keyring.

## Important notes

- This is a local patched build, not an official Arch or wlroots package.
- A newer Arch `wlroots0.20` package will replace this build on upgrade unless you rebuild or hold it with `IgnorePkg = wlroots0.20`.
- Remove this local override once upstream wlroots ships the fix.

## Links

- Sway issue: https://github.com/swaywm/sway/issues/6974
- Upstream wlroots: https://gitlab.freedesktop.org/wlroots/wlroots
