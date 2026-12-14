<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Impact Subpack · 加载检测与分割模型定位待精修区域"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

将 Ultralytics 检测或分割模型接入 Impact Pack。按模型类型把边界框检测器或分割检测器接到下游节点，用于定位需要精修的对象。

## 使用示例

![选择目标检测权重 → 加载边界框检测器 → 接入区域检测节点 → 定位待修复对象](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.4.1**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-impact-subpack-offline@1.4.1 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **UltralyticsDetectorProvider**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [UltralyticsDetectorProvider](#node-1) | `UltralyticsDetectorProvider` | 1 / 0 | `BBOX_DETECTOR` · `SEGM_DETECTOR` |

<a name="node-1"></a>

### UltralyticsDetectorProvider

工作流标识 `UltralyticsDetectorProvider`　·　菜单 `ImpactPack`

![UltralyticsDetectorProvider · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `BBOX_DETECTOR` | `BBOX_DETECTOR` | — |
| 输出 2 | `SEGM_DETECTOR` | `SEGM_DETECTOR` | — |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE.txt)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-impact-subpack-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Impact-Subpack](https://github.com/ltdrdata/ComfyUI-Impact-Subpack) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
