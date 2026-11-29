# CubeShift 1.20.1 source migration audit

This audit was prepared from the supplied `cubeshift-1.0.2-source.zip` (42 archive entries).

## Source inventory

### Common/server Java
- `Cubeshift.java` — mod initializer, entity and sound registration, commands, networking callbacks.
- `ServerConfig.java` — server configuration.
- `ShiftBoat.java` — custom boat entity and shore detection.
- `Shifting.java` — water-to-boat and boat-to-player state machine.
- `ShiftPrefPayload.java` — client preference payload.

### Client Java
- `Armor.java`, `SkinCubes.java` — skin/armour texture extraction.
- `VoxelBody.java`, `CubeDraw.java`, `CubeRender.java` — voxel geometry and rendering.
- `BoatLayout.java`, `ShiftBoatRenderer.java` — boat geometry/rendering.
- `BlockForm.java` — block disguise geometry and tinting.
- `BodyHooks.java`, `Forms.java`, `CameraGlide.java` — client animation/state.
- `CubeshiftClient.java`, `ClientConfig.java` — client initialization and configuration.
- Seven mixins under `client/mixin`.

## Confirmed incompatibilities in supplied source

The supplied source is written for Minecraft 26.3 / Java 25 / Fabric API 0.161.0 and cannot compile as a 1.20.1 mod by changing metadata alone.

1. **Networking:** `ShiftPrefPayload` implements `CustomPacketPayload` and uses `StreamCodec`. For 1.20.1 this must be replaced with an `Identifier` channel and `PacketByteBuf`/Fabric play networking receiver and send APIs.
2. **Entity registration:** current `Cubeshift.java` uses modern `ResourceKey` and entity builder registration forms. Re-register the entity using 1.20.1 `Registry.register`, `RegistryKey`/identifier and 1.20.1 `EntityType.Builder` APIs.
3. **Boat entity:** `ShiftBoat` calls the newer `Boat(EntityType, Level, Supplier<Item>)` constructor and overrides newer damage/input hooks. Rework constructor, input access and damage method against 1.20.1 `Boat`.
4. **Rendering:** client code uses the newer submit-node/render-state pipeline (`SubmitNodeCollector`, `AvatarRenderState`, `BoatRenderState`, `RenderType` package changes). Rewrite around 1.20.1 `PoseStack`, `MultiBufferSource`, `VertexConsumer`, `EntityRenderer` and player render layers.
5. **Equipment/texture APIs:** `Armor` uses equipment asset managers and data components that do not exist in 1.20.1. Reimplement armour texture/dye lookup using the 1.20.1 item and armour APIs.
6. **Mixin targets:** all renderer mixin method names/descriptors must be checked against 1.20.1 mappings; the current targets include classes introduced or substantially changed after 1.20.1.
7. **Java level:** source uses Java 25-era APIs/syntax assumptions; target Java 17 and dependencies must be checked throughout.

## Safe build/release policy

- Do not publish a JAR until the entire source compiles with Minecraft 1.20.1, Fabric Loader 0.15.x and Java 17.
- Verify both a dedicated server launch and a client launch.
- Verify boat conversion, riding, shore return, preference toggle, cube player rendering, armour, fall effect and block disguise individually.
- A successful Gradle build alone is not sufficient to claim in-game compatibility.

## Current status

The uploaded source archive is now available for the migration work. This branch still does not contain the migrated Java implementation. No playable JAR or release is claimed by this audit.
