# SANDWALKER: FIRST CONTACT

Original cinematic desert-exploration prototype for landscape mobile browsers.

## Run
Open https://izgisyigit.github.io/sandwalker/ after enabling GitHub Pages (Settings → Pages → Deploy from branch → main / root). Three.js and the optional HDRI load from the internet.

## Controls
- Mobile: left joystick to move; drag the right side to look.
- Desktop: WASD to move; drag to look.
- SESSİZ ADIM: use the irregular low-vibration gait.
- SCAN: locate the spice field.
- THUMPER: activate or pause the lure.
- TRAP: deploy the diversion trap during the hunt.

## Wind, dust and creature surface update
- Denser warm desert haze plus layered airborne sand: thousands of advected wind particles and a closer near-ground grit layer.
- Explorer clothing and carried gear react to gusts: cloak, scarf streamers, straps, pack and canisters sway with delayed motion. These are procedural rigid-mesh approximations, not cloth simulation.
- Sand and worm hide use generated micro-relief bump textures. The worm's hide and armor have stronger mottled surface detail.

## Rendering systems in the prototype
- Procedural terrain displacement: the continuous ground mesh is vertex-displaced by a multi-frequency dune height function.
- PBR terrain: diffuse/albedo, normal and roughness texture maps.
- GPU instancing: spice crystals are drawn through an InstancedMesh batch.
- Shadow mapping: directional sun shadows with PCF soft filtering.
- Ambient occlusion: SSAO post-processing pass.
- HDRI: optional Poly Haven sky environment for image-based ambient reflections; procedural sky remains as fallback.
- Atmospheric depth: custom sky gradient, exponential distance fog and drifting dust particles.
- Bloom: restrained UnrealBloomPass highlight glow.
- Color grading: warm film-style contrast, saturation and tint pass; ACES tone mapping remains enabled.

## Blender asset pipeline
Blender is the intended authoring tool for future production-quality explorer, worm, rock and prop assets. It is not a runtime graphics effect and is not embedded in this browser prototype. The current character and worm are still procedural Three.js geometry, not finished Blender-authored models.

## Performance and limitations
The rendering pipeline is a first implementation, not a verified final quality preset. SSAO, shadows and post-processing can be expensive on phones; quality and resolution may need tuning after real iPhone 13 testing. The project has not been verified on a physical device in this update. The optional HDRI and PBR textures require an internet connection. This is a browser prototype, not a native iOS app. App Store release requires a later iOS build, signing and device testing.

## Next production steps
Replace procedural character and worm geometry with optimized Blender-exported glTF/GLB assets; add proper rigged animation, advanced sand interaction, mission progression, and device-specific graphics presets.
