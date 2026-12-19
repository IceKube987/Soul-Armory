# Soul Armory

This guide applies to the entire repository. Soul Armory is a Minecraft 1.20.1
Forge mod. Combat builds Soul on equipment, skills spend it, and forging tasks
unlock gear and abilities.

## Build and verify

Use JDK 17 and the Gradle wrapper from the repository root. Check
`gradle.properties` for Minecraft, Forge, and Parchment versions. On macOS or
Linux, replace `.\gradlew.bat` with `./gradlew`.

| PowerShell command | When to use it |
| --- | --- |
| `.\gradlew.bat classes` | Compile Java and process resources during development. |
| `.\gradlew.bat build` | Check the full build and produce the reobfuscated mod JAR in `build/libs/`. |
| `.\gradlew.bat runClient` | Check gameplay, models, overlays, translations, and the guide book. |
| `.\gradlew.bat runServer` | Check dedicated server startup, packet handling, and multiplayer behavior. |

There are currently no checked-in unit tests or Forge GameTests. For gameplay
changes, describe what you exercised in game and what remains unverified.
With command permissions, hold a compatible weapon in your main hand and use
`/soul-armory grant-skill everything` to test skills. Test forging separately
on a fresh weapon since the command bypasses progression.

Keep local worlds, logs, caches, and build outputs out of commits. Edit
handwritten resources in `src/main/resources/`. The `runData` task writes
to `src/generated/resources/`.

## Code and resources

- Java sources live under `src/main/java/com/iceKube/soulArmory/`. Preserve
  package casing, four-space indentation, and UTF-8 encoding. Use
  `SoulArmoryMod.MODID` for the `soul_armory` namespace in Java.
- Start at `SoulArmoryMod` for lifecycle hooks and registration. Follow the
  existing deferred registers in `registries/`. Gameplay events live in
  `events/ModForgeEvents.java`.
- Keep gameplay changes server-authoritative. Validate client requests against
  the sender's equipment and unlocked skills. Isolate rendering, input, and
  other client-only references so dedicated servers can load common classes.
- Append packets to `ModPacketHandler.register()` because registration order
  determines packet IDs. Keep read and write order aligned and review
  `PROTOCOL_VERSION` when changing the wire format.
- Put gameplay settings in `Config` and local preferences in `ClientConfig`.
  The server sends common settings through `ConfigSyncS2CPacket` on login.
  Check client displays against server values when changing synced settings.
- Under `src/main/resources/`, keep client assets in `assets/soul_armory/`
  and recipes, advancements, and loot in `data/soul_armory/`. Update both
  `en_us` and `zh_cn` translations and relevant Patchouli guide entries
  when changing player-facing text or mechanics.

## Skills and forging

1. Implement a skill in `soulSkill/skills/`, register it in
   `SoulSkills.registerSoulSkills()`, and check each compatible item's
   `getAllPossibleSkills()`.
2. For a craftable unlock, add a task in `soulForging/tasks/` and register it
   in `ForgingTasks.registerForgingTasks()`. Match the recipe's `forging_task`
   to the task's resource ID. For example, `UnlockBladeWaveSkill` and
   `recipes/unlock_blade_wave.json` both use `soul_armory:unlock_blade_wave`.
3. Preserve saved IDs and reuse the NBT constants in `BaseSoulWeaponItem`.
   `SoulForgingRecipe.matches` must leave inputs untouched, require exactly
   one `Forgeable` with an explicit `NO_FORGING_TASK` value, and reject
   already unlocked skills. Assembly copies one item and changes only
   `CURRENT_FORGING_TASK`. Verify that Soul, skills, and instance ID survive.
