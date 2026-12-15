# Impact Subpack

简体中文 · [English](README.en.md)

## 简介

将 Ultralytics 检测或分割模型接入 Impact Pack。

**主要功能**

- 加载 Ultralytics 检测或分割权重
- 分别提供 `BBOX_DETECTOR` 与 `SEGM_DETECTOR` 端口

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>用边界框定位待修复对象</summary>

相关节点　[UltralyticsDetectorProvider](#node-1)

![用边界框定位待修复对象](docs-cn/art/workflow.svg)

![UltralyticsDetectorProvider 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [UltralyticsDetectorProvider](#node-1)。

选择 Ultralytics 权重后，按模型类型将边界框检测器或分割检测器接入 Impact Pack。先预览检测范围，再将目标区域交给精修节点。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-impact-subpack-offline@1.4.1 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `UltralyticsDetectorProvider`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>UltralyticsDetectorProvider</summary>

工作流标识 `UltralyticsDetectorProvider`　·　菜单 `ImpactPack`

![UltralyticsDetectorProvider · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `BBOX_DETECTOR` | `BBOX_DETECTOR` | — |
| 输出 2 | `SEGM_DETECTOR` | `SEGM_DETECTOR` | — |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE.txt)

<a name="original"></a>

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
