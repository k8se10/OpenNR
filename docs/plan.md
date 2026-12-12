# OpenNR plan (2026-12-12)

Nothing here is started. Each stage ends with a check; a failed check stops the next stage. The reference host's side
(baked lighting, buffer export) is planned in
[MW32011NCP](https://github.com/k8se10/MW32011NCP/blob/main/re_notes/neural_rendering_plan.md).

## Stage 0: decide the measurements
- The frame time budget, the weakest GPU supported, and how quality is judged (side by side plus error and stability
  numbers).
- Check Vulkan cooperative matrix and vector support across current drivers.

## Stage 1: matched frame pairs
- Capture the real-time frame and a far more expensive render of the same moment.
- **Done when:** pairs line up to the pixel on a quiet scene. This is the biggest risk, so it goes first.

## Stage 2: input contract
- Fix formats, ranges, color space and conventions for colour, depth, normals, albedo, motion, lighting and masks,
  with a validator that rejects wrong input.
- **Done when:** a host's buffers pass the validator.

## Stage 3: first network
- Train offline on licensed or self-made content; bounded residual output.
- **Done when:** it beats the input on held-out scenes and does not flicker in motion.

## Stage 4: real time
- Inference as Vulkan compute inside the budget on the weakest supported GPU, with a vendor fast path only if it
  gives the same output.
- **Done when:** measured on NVIDIA, AMD and Intel.

## Stage 5: release the SDK
- C API, headers, documentation, training code, reference integration, public weights and their data licences.
