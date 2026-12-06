# ComfyUI LTX Latent Continuation

A ComfyUI custom node for continuing LTX video from the latent tail of a previous generation.

## Installation

Place this repository in the ComfyUI `custom_nodes` directory and restart ComfyUI. The node uses ComfyUI's native LTX implementation and requires a version that provides `LTXVAddGuide` and `get_noise_mask` in `comfy_extras.nodes_lt`.

## Usage

Add **LTXV Optional Latent Guide** before sampling. Connect conditioning, VAE, a target video latent, and a first-frame image. If `guiding_latent` is disconnected, the image provides the first-frame guide.

For continuation, connect the video latent from an earlier generation to `guiding_latent`. The node copies the last `tail_length` temporal elements to the start of the target latent and masks them during sampling. The target and guide must use compatible latent shapes. The node operates on video latents, so separate combined audio/video latents first.

The resulting video includes an overlapping section. Remove the overlap when assembling consecutive clips. Four latent elements correspond to 25 decoded frames when decoded as the beginning of a new LTX sequence; verify the join for your decoder and settings. Audio continuity is not handled by this node.
