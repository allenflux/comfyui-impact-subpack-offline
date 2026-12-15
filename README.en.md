# Impact Subpack

[简体中文](README.md) · English

## About

Connect Ultralytics detection and segmentation models to Impact Pack to locate objects for regional refinement.

**Features**

- Load Ultralytics detection or segmentation weights
- Expose separate `BBOX_DETECTOR` and `SEGM_DETECTOR` outputs

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Locate objects for refinement with bounding boxes</summary>

Nodes · [UltralyticsDetectorProvider](#node-1)

![Locate objects for refinement with bounding boxes (Chinese diagram)](docs-cn/art/workflow.svg)

![UltralyticsDetectorProvider wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [UltralyticsDetectorProvider](#node-1).

1. Select object detection weights.
2. Load the bounding box detector.
3. Connect the region detection node.
4. Locate objects to refine.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-impact-subpack-offline@1.4.1 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `UltralyticsDetectorProvider`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>UltralyticsDetectorProvider</summary>

Workflow ID `UltralyticsDetectorProvider` · Menu `ImpactPack`

![UltralyticsDetectorProvider · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `BBOX_DETECTOR` | `BBOX_DETECTOR` | — |
| Output 2 | `SEGM_DETECTOR` | `SEGM_DETECTOR` | — |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE.txt) · [Original documentation](README.md#original)
