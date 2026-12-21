# Getting started

[Back to ModelBeans](../README.md) · [简体中文](getting-started.zh-CN.md)

This guide covers the Windows x64 release 0.2.3. Download the installer from [release Assets](https://github.com/modelbeans/modelbeans-releases/releases/tag/v0.2.3) and read [compatibility and known limitations](compatibility.md). Models are downloaded separately.

## Run your first model

1. Install and start ModelBeans, then check the inference backend status. If a backend is unavailable, record the error and check the release's runtime and driver requirements.
2. Open the model marketplace and choose Hugging Face or ModelScope. Start with a small compatible text model.
3. Download the model or import an existing file. Downloaded does not mean loaded.
4. Load it from your model library, choosing an available device and a modest context length. Longer contexts consume more memory.
5. Select the model in chat and send a short greeting. Try image or audio features afterward, using the corresponding model and backend.

Model file size is only part of the memory requirement. Context caches, the runtime, and other applications also use memory; an estimate is not a guarantee that loading will succeed.

## Upgrading from Windows 0.2.2 and downloading the B-Line model

1. Save your work and exit ModelBeans. Install 0.2.3 and select **Yes (upgrade/replace)** when prompted to replace Beans Runtime. Choosing to keep the existing runtime leaves the old version in use.
2. Under **Settings → About**, check that `beansd` reports 0.2.3. Check B-Line under **Inference Runtimes**. B-Line uses the system Level Zero loader supplied by the Intel graphics driver. If unavailable, check that driver instead of copying `ze_loader.dll` manually.
3. Select **Qwen4-35B-A3B B-Line INT4** in the recommended models, filter online search by B-Line and search for `qwen4-35b`, or paste the [ModelScope repository link](https://www.modelscope.cn/models/beansai/Qwen4-35B-A3B-B-Line-int4). On unsupported hardware, expand the unavailable results to inspect the card.
4. The checkpoint and DFlash2 draft include 59 files totaling about 45.32 GB (42.21 GiB). Leave room for the app and temporary data. One install selects automatically from ModelScope, Hugging Face and HF-Mirror. Do not download individual shards or install three copies. Use **Retry** in Downloads to reuse matching files and partial downloads from 0.2.2.
5. A compatible Intel GPU is required. On 32 GB systems, start with regular decoding and a short context before trying speculative decoding. Model licenses and [commercial permission for the software](../LICENSING.md) are separate.

## Call the local API

Enable the API service in settings and copy its actual address and local API key. The default address, used below, is `http://127.0.0.1:10723`.

| Client setting | Example |
| --- | --- |
| OpenAI-style base URL | `http://127.0.0.1:10723/v1` |
| Ollama-compatible server address | `http://127.0.0.1:10723`; configure authentication as required by the client |
| Anthropic-style base URL | `http://127.0.0.1:10723`; messages use `/v1/messages` |
| API key | The key from ModelBeans local service settings, not a cloud provider key |
| Model | An actual model ID or an alias you have configured |

Compatibility does not mean every upstream feature is implemented. Check the release's compatibility notes for required endpoints and parameters. Changing the port alone does not change protocol compatibility.

For this Windows PowerShell example, supply the local service key through the current process environment variable `MODELBEANS_API_KEY`. Keep it out of shared scripts. Replace the model ID with your actual model and load it first.

```powershell
if (-not $env:MODELBEANS_API_KEY) { throw 'Set MODELBEANS_API_KEY first.' }
$baseUrl = 'http://127.0.0.1:10723'
$headers = @{ Authorization = "Bearer $env:MODELBEANS_API_KEY" }

# List the model identifiers exposed by the service.
Invoke-RestMethod -Uri "$baseUrl/v1/models" -Headers $headers

$body = @{
    model = 'YOUR_MODEL_ID'
    messages = @(@{ role = 'user'; content = 'Reply with a short greeting.' })
    max_tokens = 256
    chat_template_kwargs = @{ enable_thinking = $false }
    stream = $false
} | ConvertTo-Json -Depth 6

$reply = Invoke-RestMethod -Method Post -Uri "$baseUrl/v1/chat/completions" `
    -Headers $headers -ContentType 'application/json' -Body $body
$reply.choices[0].message.content
```

A name such as `code` only works after you configure that alias. A listing in `/v1/models` also does not mean the model is currently resident in memory.

## Connect a coding tool or use the built-in agent

For third-party tools, start with the client setup options available in your version. For manual setup, use the protocol, address, key, and model settings above. Try a simple request before testing tool calls. If basic requests work but tool calls fail, agent-readiness checks can help assess the model.

For the built-in agent, choose a model, workspace, and tool permissions. Start with a small task in a disposable practice directory. Cloud use requires separate provider configuration and data permissions. Smart routing remains under development; do not rely on it as a stable automatic task assignment feature.

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| Connection refused | Service enabled, correct port, startup complete |
| 401 / 403 | Local service key, client authentication method, permissions |
| Model not found | Correct model ID / alias and an existing alias target |
| Out of memory or load failure | Model/backend compatibility, device availability, context length |
| Repeated requests or tool-call failures | Client protocol support, model tool-use ability, context, logs |

`127.0.0.1` always means the machine making the request. Entering it on another computer will not connect to your ModelBeans computer.

Closing the main window may leave the application running in the system tray. Use the tray's quit action to exit completely.

If you are still stuck, [open an issue](https://github.com/modelbeans/modelbeans-releases/issues) with your version, hardware, model, reproduction steps, and redacted logs.

## Verify the installer

Download the EXE and its .sha256 file, then compare the hash below with the file. GitHub Source code ZIPs are not installers.

```powershell
Get-FileHash .\ModelBeans-0.2.3-win-x64.exe -Algorithm SHA256
```
