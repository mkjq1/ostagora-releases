# Ostagora Windows updates

This public repository distributes signed Windows update packages for Ostagora. The source remains in the private `mkjq1/OPEN-Project` repository.

Each stable version release contains only the NSIS installer, its Tauri updater signature, and the updater manifest for each supported edition (`legal` and `max`). The desktop updater accepts stable releases only and verifies the package signature before installation.
