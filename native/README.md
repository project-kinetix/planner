# Kinetix native app workspace

This folder contains the Capacitor-based Android and iOS app workspace.

The existing GitHub Pages PWA remains at the repository root and is not replaced by the native build.

## Planned setup

- Keep the web app source at the repository root.
- Copy the web app into `native/www` before syncing Capacitor.
- Generate Android and iOS projects with the Capacitor CLI.
- Keep native-only configuration and build files inside this folder.

Native authentication, local notifications, and persistent storage will be integrated in follow-up steps. The current web app uses browser-based Google sign-in and browser storage, so those features need native-specific handling before the mobile apps are production-ready.
