# Minecraft 1.20.1 port status

This branch is a migration workspace for the upstream CubeShift 1.0.2 source.

## Target toolchain

- Minecraft: 1.20.1
- Fabric Loader baseline: 0.15.0
- Fabric API: 0.92.2+1.20.1
- Java: 17
- Fabric Loom: 1.6.12
- Mojang official mappings

## Source audit

The supplied upstream source targets Minecraft 26.3 and Java 25. It cannot be made compatible with 1.20.1 by changing only metadata or Gradle properties.

The source uses APIs introduced after 1.20.1, including:
- modern custom-payload / StreamCodec networking;
- the entity-renderer submit-node pipeline and render-state hooks;
- equipment asset and item data-component APIs;
- newer entity and boat APIs.

## Migration work required

1. Replace custom payload networking with the 1.20.1 Fabric networking API.
2. Port entity registration and the custom boat entity to 1.20.1 constructors and registration lifecycle.
3. Rework player, armour, first-person hand, and boat rendering around 1.20.1 PoseStack, MultiBufferSource, VertexConsumer, and renderer APIs.
4. Update mixins to target 1.20.1 renderer methods and descriptors.
5. Compile against the pinned toolchain, fix compiler/mixin errors, then test dedicated server and client.

## CI

A GitHub Actions workflow is configured at `.github/workflows/build.yml`. It runs the Gradle build on pushes to `main` and `port/**`, pull requests, and manual dispatches. Build JARs are uploaded as workflow artifacts when present.

## Verification status

The source migration is not complete. No playable 1.20.1 JAR or release is claimed. A release must only be published after Gradle compilation and client/server verification succeed.
