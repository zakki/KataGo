# Windows ML on ARM64 and x64

Use the ONNX backend with the extracted Microsoft.Windows.AI.MachineLearning NuGet package.
The following PowerShell commands assume version 2.6.93 in the NuGet cache and
an existing vcpkg installation with the same dependencies as an ONNX build.

```powershell
$winml = "$HOME/.nuget/packages/microsoft.windows.ai.machinelearning/2.6.93"
$vcpkg = "<path-to-vcpkg>"
cmake -S . -B build-winml -A ARM64 -DUSE_BACKEND=ONNX "-DWINML_ROOT=$winml" "-DCMAKE_TOOLCHAIN_FILE=$vcpkg/scripts/buildsystems/vcpkg.cmake"
cmake --build build-winml --config Release
```

For x64 use a separate build directory and `-A x64`. WINML_ROOT takes
precedence over ONNXRUNTIME_ROOT. Keep the DLLs deployed beside katago.exe.

## Choose a device

Use the following settings in a GTP, analysis or match configuration. These
are the defaults after selecting Windows ML. The other ONNX providers remain
available directly through onnxProvider.

```ini
onnxProvider = winml
onnxWinMLAutoInstall = false
onnxWinMLDeviceType = AUTO
onnxWinMLExecutionProvider = AUTO
onnxWinMLAllowFallback = true
```

* **AutoInstall** allows Windows ML to prepare certified execution providers
  in the Windows user session. This can download packages. With AUTO provider
  selection, all certified catalog entries are prepared before filtering by
  hardware. Specify a provider name to limit preparation to that provider.
  When disabled, only ready catalog providers and bundled backends are used.
* **DeviceType** accepts AUTO, NPU, GPU or CPU. AUTO prefers NPU, then GPU,
  with bundled DirectML as the last GPU option. This order is independent
  of measured speed. CPU with an automatic provider uses the bundled CPU backend.
* **ExecutionProvider** accepts AUTO or a full case-insensitive name. The device
  index selects from matching devices in runtime order, starting at zero.
* **AllowFallback** lets KataGo retry with other available providers if no
  device matches. NPU may fall back to GPU. GPU and CPU stay within their
  requested class. An invalid device index, session creation error or failed
  accuracy check still stops startup. Individual operations can run on CPU
  even when fallback is disabled.

To require an NPU, use the following configuration.

```ini
onnxProvider = winml
onnxWinMLAutoInstall = true
onnxWinMLDeviceType = NPU
onnxWinMLAllowFallback = false
nnMaxBatchSize = 8
```

For example, to require an NVIDIA RTX provider, replace NPU with GPU and add
`onnxWinMLExecutionProvider = NvTensorRtRtxExecutionProvider`.

| Hardware | Windows ML 2.x provider name |
| --- | --- |
| AMD GPU | AMDGPUExecutionProvider |
| AMD NPU | VitisAIExecutionProvider |
| Intel | OpenVINOExecutionProvider |
| NVIDIA RTX | NvTensorRtRtxExecutionProvider |
| Qualcomm | QNNExecutionProvider |
| Bundled DirectML GPU | DmlExecutionProvider |
| Bundled CPU | CPUExecutionProvider |

See [Windows ML provider requirements](https://learn.microsoft.com/en-us/windows/ai/new-windows-ml/supported-execution-providers)
for supported hardware, drivers and Windows versions. Availability depends on
the local catalog and model support. Hardware testing so far covers Snapdragon
on ARM64, including NPU, GPU and CPU.

## Verify inference

Leave onnxPadBatch and onnxUseFP16 on auto. NPU sessions require a fixed
batch and pad smaller inputs. Catalog GPU sessions also use fixed batches by
default. Precision is provider-specific. The Qualcomm NPU uses FP16 by default
and accepts an explicit precision request. Other catalog providers use their
own defaults (`onnxUseFP16 = true` is rejected; `onnxUseFP16 = false` logs a
warning and keeps the provider default).

Check the startup log for the selected device class, provider, assigned node
count and comparison against CPU results. KataGo rejects catalog sessions
with no nodes assigned to the selected provider. Use the benchmark command
to compare devices on the same model before choosing one for play.
