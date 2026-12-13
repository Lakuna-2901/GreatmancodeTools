# GreatmancodeTools

Library to support multiple Minecraft server backends, by Greatman
(William Lebel). This is the prerequisite library of Craftconomy3; the
Bukkit loader in this library is the plugin entry point and it loads the
plugin's `Common` class named in `loader.yml`.

## Paper 1.21.1 port (1.3-lakuna.1)

Revived as part of the fossil-plugin revival project so that
Craftconomy3 3.3.1-lakuna.1 can run on Paper 1.21.1 / Java 21.

- Build moved from Gradle (jcenter-era, Java 7, bukkit 1.12) to Maven:
  paper-api 1.21.1 (provided), Java 21, Lombok 1.18.36, VaultAPI 1.7
  (provided, optional), json-simple 1.1.1, JUnit 4.13.2.
- The Sponge backend (SpongeAPI 3), the MVdWPlaceholderAPI/FeatherBoard
  hook, and the MCStats Metrics / BukkitDev Updater / VersionChecker
  classes are excluded from compilation (dead services/APIs); their
  sources remain in the tree for reference. EventManager and
  ConfigurationManager no longer dispatch to the Sponge backend.
- BukkitLoader: `Class#newInstance` replaced with
  `getDeclaredConstructor().newInstance()`, null guard in onDisable.

- BukkitCommandReceiver: main commands whose only entry is the "" executor
  (e.g. Craftconomy3 /pay) now dispatch with the full argument list;
  previously the first argument was always consumed as a subcommand name
  and such commands only ever showed help.

## License

GNU Lesser General Public License v3 (LGPL-3.0). See `LICENSE.txt`,
`COPYING` (GPL v3) and `COPYING.LESSER` (LGPL v3). Original copyright
notices are unchanged.
