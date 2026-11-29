# Minecraft 1.20.1 port status

This branch is a migration workspace for the upstream CubeShift 1.0.2 source.

## Target toolchain

- Minecraft: 1.20.1
- Fabric Loader baseline: 0.15.0
- Fabric API: 0.92.2+1.20.1
- Java: 17
- Fabric Loom: 1.6.12
- Mojang official mappings (to keep the upstream source's Mojang-named imports readable)

## Source audit

The supplied upstream source targets Minecraft 26.3 and Java 25. It cannot be made compatible with 1.20.1 by changing only fabric.mod.json or Gradle properties.

The source uses several APIs introduced after 1.20.1, including:
- the modern custom-payload / StreamCodec networking API;
- the newer entity renderer submit-node pipeline and render-state hooks;
- newer equipment asset and item data-component APIs;
- newer entity and boat APIs.

## Migration work required

1. Replace custom payload networking with the 1.20.1 Fabric networking API (Identifier, PacketByteBuf, and play networking receivers/senders).
2. Port entity registration and the custom boat entity to the 1.20.1 entity/boat constructors and registration lifecycle.
3. Rework player, armour, first-person hand, and boat rendering around the 1.20.1 PoseStack, MultiBufferSource, VertexConsumer, and renderer APIs.
4. Update mixins to target 1.20.1 renderer methods and descriptors.
5. Compile against the pinned toolchain, fix compiler/mixin errors, then test dedicated server and client.

## Verification status

No playable 1.20.1 JAR is claimed by this branch yet. A release must only be published after Gradle compilation and client/server verification succeed.
