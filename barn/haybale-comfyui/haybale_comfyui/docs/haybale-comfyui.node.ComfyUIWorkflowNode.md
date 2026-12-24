# ComfyUI Workflow

Runs a workflow on a ComfyUI server and returns its images

Runs a workflow on a ComfyUI server and returns its images.

Build the workflow in ComfyUI (server address: *ComfyUI* library settings) with the
comfyui-haywire nodes installed, and mark what haywire controls:

- *Haywire Parameter* becomes an inlet (number, integer, toggle, text, prompt, choice).
- *Haywire Image* becomes an IMAGE inlet.
- *Haywire Output* becomes an IMAGE outlet.

While the workflow is open in ComfyUI it appears under `Workflow` by its file name.
Picking it copies it into this node, so the graph runs later without ComfyUI's page
open. When the workflow changes in ComfyUI the card says so; press `Reload` to take
the new version.

The node runs again when an inlet changes. To get a new image from the same inputs,
expose the seed as a Haywire Parameter and change it.

## Config

- **Workflow** · `CHOICES` — A workflow open in ComfyUI that holds a Haywire Output, by its file name. Picking one rebuilds the node's inlets and outlets from its Haywire nodes
- **Reload** · `BOOL` — Take the workflow's latest version from ComfyUI
- **Progress** · `PROGRESS`

## Outlets

- **Image** · `IMAGE` — Haywire Output 'Image'

## Settings

- **Workflow** (source) · default `''` — A workflow open in ComfyUI that holds a Haywire Output, by its file name. Picking one rebuilds the node's inlets and outlets from its Haywire nodes
- **Reload** (source) · default `False` — Take the workflow's latest version from ComfyUI
- **Progress** (progress) · default `PROGRESS(active=False, fraction=None, label='')`

## Reference

- Ports: `out_image` (`haybale-image:type:IMAGE`), `source.workflow` (`haywire-core:type:CHOICES`), `source.reload` (`haywire-core:type:BOOL`), `progress.main` (`haywire-core:type:PROGRESS`)
- Settings: `source.workflow`, `source.reload`, `progress.main`
