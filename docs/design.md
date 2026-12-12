# OpenNR design (2026-12-12)

Design only. Nothing below is built or measured unless it says so.

## The idea
Neural rendering models can create a look from a plain frame. OpenNR takes the opposite position: feed the network a
frame that is already well lit and detailed, plus everything the renderer knows about it, and ask only for a small
correction. A small job can be done by a small network, on more GPUs, with much less room to invent things.

## Rules
1. **Last enhancement before present.** Lighting, textures, geometry, anti-aliasing or upscaling, sharpening, motion
   blur and particles all come first. The HUD is drawn afterwards or masked out.
2. **Bounded output.** A correction with a hard per-pixel limit and a strength setting down to zero.
3. **Full input set.** Colour, depth, normals, albedo, motion, lighting and masks. The host owns its renderer and
   produces them; nothing has to be guessed from the finished picture.
4. **Vendor neutral.** Vulkan compute. Cooperative matrix or cooperative vector support is only a speed-up with the
   same output. Ray tracing and vendor upscalers may improve the input, never be required.
5. **Portable.** The core knows nothing about any game or engine. Buffer capture, pass ordering and HUD handling
   belong to the host.

## Training
- Target: the same scene rendered far more expensively (very high render scale, many samples per pixel).
- The network must be trained with the host's own effects switched on, or it will try to remove them.
- Frames captured from commercial games cannot be published. Public weights are trained on content we may share;
  game-specific weights are trained locally by whoever owns that game.

## Open questions
- Capturing exactly matching frame pairs when the scene moves.
- The per-frame time budget on the weakest supported GPUs, and the network tiers that follow.
- Cooperative vector and matrix driver support across vendors (not yet checked).
- The C API shape.

## Related work
NVIDIA's public Streamline headers define a neural rendering feature (`kFeatureDLSS_NR`) with colour in, colour out
and an optional control mask; the plugin and options header are not published (checked 2026-12-12, SDK 2.14.16).
