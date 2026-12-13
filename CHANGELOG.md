# Changelog

## 1.3-lakuna.1 (Paper 1.21.1 port)

- Maven build (paper-api 1.21.1, Java 21, Lombok 1.18.36, VaultAPI 1.7
  provided); Gradle/jcenter build files kept for reference only.
- Sponge backend, FeatherBoard/MVdW hook, Metrics, Updater and
  VersionChecker excluded from compilation (dead services).
- BukkitLoader reflection and onDisable null-guard fixes.
- COPYING / COPYING.LESSER added; license texts shipped in the jar.
- BukkitCommandReceiver ""-executor fallback (fixes /pay shortcut).
