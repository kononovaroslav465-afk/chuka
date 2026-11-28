# Qerit Client - Fabric, Minecraft 26.2 (Mojang mappings, Java 25)

Right Shift = menu. In menu: LMB toggle module, RMB expand settings (or previous option), MMB then a key = bind
(Delete/Backspace = unbind). Config: .minecraft/config/qerit-client.properties

## Build
Easiest: generate a fresh project at https://fabricmc.net/develop/template/ for 26.2, then copy
`src/` from this archive over the template's `src/` (keep this fabric.mod.json / qerit.mixins.json),
and `./gradlew build`. Jar: build/libs/. Needs JDK 25 + Fabric Loader >=0.19.1 + Fabric API 26.2.

If something fails to compile, 26.2 is very new and I could not compile it here: tell me the error line.
Most likely spots: ModuleManager (window handle / InputConstants), Combat (handleInventoryMouseClick),
Render (setGlowingTag), QeritClient (KeyMapping constructor).
If the mixin fails at runtime: delete "mixins" from fabric.mod.json (NoWeb will stop working).
