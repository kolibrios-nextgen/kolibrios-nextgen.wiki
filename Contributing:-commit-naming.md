* For kernel commits, the `Krn:` prefix is used. \
If the changes affect one specific subsystem, then it is written after the slash, for example `Krn/boot:`

* For applications, the `Apps:` prefix is used: \
If there is something common to all programs, for example: \
`Apps: Add if.inc macro for HLL-style conditional operations`. \
If there are changes in a specific program then commit name will start with `Apps/appname:`

* NOTE: Text after commit prefix must start with a capital letter

In the same way:
* `Drv:` for drivers
* `Libs:` for libraries
* `Skins` for skins
* `Build:` for build scripts, CI/CD stuff
* `Docs:` for documentation
* `All:` for global changes in repo (e.g. .gitignore update)

Examples: \
`Krn: Now only Russian and English languages ​​are supported` \
`Drv/ar81xx: fix chip detection`
 