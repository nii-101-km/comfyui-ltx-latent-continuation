# ComfyUI LTX Latent Continuation

ComfyUI nodes for continuing LTX video from a previous latent and anchoring a video to a later latent.

## Installation

Place this repository in the ComfyUI `custom_nodes` directory and restart ComfyUI. The node uses ComfyUI's native LTX implementation and requires a version that provides `LTXVAddGuide` and `get_noise_mask` in `comfy_extras.nodes_lt`.

## Usage

Add **LTXV Optional Latent Guide** before sampling. Connect conditioning, VAE, a target video latent, and a first-frame image. If `guiding_latent` is disconnected, the image provides the first-frame guide.

For continuation, connect the video latent from an earlier generation to `guiding_latent`. The node copies the last `tail_length` temporal elements to the start of the target latent and masks them during sampling. The target and guide must use compatible latent shapes. The node operates on video latents, so separate combined audio/video latents first.

The resulting video includes an overlapping section. Remove the overlap when assembling consecutive clips. Four latent elements correspond to 25 decoded frames when decoded as the beginning of a new LTX sequence; verify the join for your decoder and settings. Audio continuity is not handled by this node.

## Anchoring the end

Add **LTXV Latent End Guide** after the optional start guide and before combining video and audio latents. Connect the target video latent and a saved later video latent. The node copies `guide_length` elements beginning at `guide_start` from the later latent to the end of the target and masks them during sampling. The default uses elements 1–3 of the later latent. These indices depend on the workflow and how the later clip was generated; select a range that corresponds to its intended overlap.

The left and right guides may constrain the generated motion and do not guarantee identical decoded frames or seamless joins. Check the overlap and both seams; audio is not aligned by these nodes.
