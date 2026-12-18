# Omalauncher_WebApp_Builder

An Omalauncher app that turns a name and an https address into a full-screen page and a drawer icon that uses the site's favicon.

## Install

On this phone the launcher runs Arch under proot. Copy the two files into place:

```sh
install -m 755 webapp-builder ~/.local/bin/webapp-builder
install -m 644 webapp-builder.owl ~/.config/omalauncher/widgets/webapp-builder.owl
```

The app needs `python`, `imagemagick`, and `librsvg`. Open **WebApp Builder** from the app drawer, enter a name and an address, and tap create. The new page is a face (`wa-<id>.owl`); its drawer icon is `wa-<id>-open.owl`. Add that face to a home page, then the icon opens it full screen.

Created sites are listed in `~/.config/omalauncher/webapps.json`. Icons are stored in `~/.local/share/webapps/`. Those files stay on the phone and are not part of this repository.
