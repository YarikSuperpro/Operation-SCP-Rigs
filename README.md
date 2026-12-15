# Operation SCP Rigs

**Smooth, skinned Roblox characters. Classic and layered clothing. Matching first-person hands. No Humanoid required.**

Originally built for [Operation SCP](https://operationscp.com/), this pack brings a more anatomical, expressive silhouette to Roblox while keeping the platform's familiar character identity. It gives developers a shared foundation for world characters, first-person animation, clothing and custom item attachment.

![Character variants and matching viewmodels in Roblox Studio](media/studio-lineup.png)

## Built for your own character pipeline

- **Skinned bodies** with smooth joint deformation and five-finger hands made from scratch.
- **Classic 2D clothing-compatible UVs** and **3D layered-clothing cages**, without requiring Humanoids or Shirt/Pants instances in your runtime pipeline.
- **Dedicated custom-UV variants** for clothing and textures made specifically for the character.
- **Male and female body types** built around shared topology and a consistent workflow.
- **Regular skinned and separable variants**, with joint caps for exposed part boundaries in dismemberment or custom character systems.
- **A separate hands viewmodel** using the same hand geometry and a matching animation workflow.
- **Grip and offset bones** for custom item, camera and attachment systems without depending on Roblox Tool instances. The full-body animation rig includes `Grip`, `GripLeft` and `HeadOffset`; the viewmodel includes `Grip` and `GripLeft`.
- **Unified hitbox geometry across the supplied body variants**, keeping cosmetic body shape separate from the intended gameplay collision shape.
- **Custom Blender animation controls and drivers**, with optional IK/FK snapping and a dedicated control interface.

This is a rig and asset pack, not a complete character controller, clothing loader or weapon framework. It is designed to slot into developer-owned systems. Classic clothing compatibility provides a UV layout; your runtime code still supplies the texture. Layered clothing uses the supplied cages/WrapTargets and your attachment pipeline.

## Files

| File | Purpose |
| --- | --- |
| [SetupRig.blend](SetupRig.blend) | Edit the source body, proportions, UVs, caps, colliders and cages; prepare meshes for import into Roblox and rig assembly. |
| [Human.blend](Human.blend) | Animate the full-body character and export animations to Roblox using the required animation tools. |
| [Human_Viewmodel.blend](Human_Viewmodel.blend) | Animate the separate first-person arms and hands and export viewmodel animations. |
| [OperationScpRigs.rbxm](OperationScpRigs.rbxm) | Import the supplied rig models into Roblox Studio. |

The Blender files are compressed. Included textures are packed into the animation files, and stored filesystem paths have been cleared. Roblox mesh and texture asset IDs remain part of the Studio asset workflow; packing a Blender file does not embed those cloud assets into the `.rbxm`.

## Animation setup

Install both parts of the Roblox ↔ Blender animation pipeline:

1. **Roblox Studio:** [RBXMonkey — Blender Animations](https://create.roblox.com/store/asset/16708835782/RBXMonkey-Blender-Animations).
2. **Blender:** [Blender Animations Plugin releases](https://github.com/Cautioned/Blender-Animations-Plugin/releases).

For IK/FK snapping, control-space switching and the custom rig interface, also install **[Rig Data Controls Unified](https://github.com/YarikSuperpro/Rig-Data-Controls-Unified)**.

The supplied files were prepared in Blender 5.3.1. Open `Human.blend` for full-body work or `Human_Viewmodel.blend` for first-person work, select the armature in Pose Mode and use the **Rig Controls** sidebar. Export through the animation pipeline linked above. Keep the deform/export skeleton and its metadata intact when adjusting animation controls.

![Full-body animation rig and control interface in Blender](media/blender-human.png)

![Separate first-person viewmodel and control interface](media/blender-viewmodel.png)

## Consistent shapes, consistent hitboxes

The supplied body variants share a unified hitbox layout: changing the visual body type does not intentionally give a player a different collision silhouette. This is a useful foundation for competitive games and predictable hit detection.

Custom collision geometry was prepared with [Mesh Lab — Collision Editing Utility](https://devforum.roblox.com/t/mesh-lab-collision-editing-utility/3952220). Your damage, raycast, collision-group and replication logic determines how those shapes are used in game.

![Unified collision geometry across the Studio variants](media/studio-hitboxes.png)

## License and attribution

**Our original contributions are released under [Apache License 2.0](LICENSE), to the extent we hold the rights to license them.** This includes the independently created five-finger hand meshes, custom animation-control rig, rig drivers and original supporting configuration and documentation. Rig Data Controls Unified is an original companion project, distributed separately under its own Apache 2.0 license.

The body began as a modification of the **Roblox Boy bundle**. Roblox-owned base meshes, avatar designs, faces, textures, standard cage/template material and other Roblox-derived content are **excluded from our Apache grant** and remain subject to the [Roblox Terms of Use](https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use), including its provisions on Roblox-Owned Content and Modified Classic Avatars. Editing topology, proportions, weights or UVs does not by itself place the underlying Roblox material under Apache 2.0. A `.blend` or `.rbxm` can therefore contain material with different licensing scopes.

The project changes include the reshaped body, skinning and weight painting, classic-clothing UV adaptation, custom UV option, body-type lattice setup, joint caps, colliders, clothing-cage fitting and the animation/viewmodel workflow. That list describes the work performed; the Apache grant applies only to the original contributions and rights identified above. Third-party tools and content retain their own terms. This is an independent community project, not an official Roblox product.

**If your game uses this rig, please credit @Yarik_superpro or Operation SCP.** A credit in your game's credits, description or acknowledgments is appreciated. Retain the applicable license and attribution notices when redistributing the covered work; this credit request adds no separate in-game attribution condition to Apache 2.0.

See [NOTICE](NOTICE) for the attribution and license boundary.

## How AI was used

AI assistance in the asset-production workflow was limited to **helper automation scripts, the companion plugin, and WrapTarget cage wrapping/fitting**. The other modeling, topology work, UV work, skinning, weight painting, animation-control rig construction and artistic decisions were done by hand. The plugin and automation were reviewed and tested during development.

## Background and credits

This grew out of my [custom player rig for an SCP game](https://devforum.roblox.com/t/custom-player-rig-for-scp-game/3980990) and the same focus on deliberate modeling and optimization behind my [958-triangle first gun model](https://devforum.roblox.com/t/first-gun-model-high-quality-super-optimized-only-958-tris/4063966).

Thanks to the creators of RBXMonkey / Blender Animations, Mesh Lab and Blender for the tools behind the workflow. No third-party plugin source is bundled here.

Follow [Operation SCP](https://operationscp.com/) for the game's upcoming Roblox release.
