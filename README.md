# SLADE

This is an unofficial package for [SLADE](https://slade.mancubus.net/) which is more updated than the EOL official flatpak.

Current version: SLADE 3.3.2 @ GNOME 51 runtime

GZDoom is no longer bundled with the application.

To install, you'll need to build the flatpak locally. Make sure you have `org.flatpak.Builder` plus the correct versions of both `org.gnome.Sdk` and `org.gnome.Platform` then follow the steps below:
1) `git clone --recurse-submodules https://github.com/candelavla/local.candelavla.SLADE`
2) `cd local.candelavla.SLADE`
3) `flatpak run org.flatpak.Builder --install --user --force-clean ~/local.candelavla.SLADE/build local.candelavla.SLADE.yaml`

## Security consideration

SLADE will have has access to your entire home directory by default, as it would if installed outside of Flatpak.
