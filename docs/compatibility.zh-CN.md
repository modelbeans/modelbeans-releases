# 0.2.5 兼容范围与已知限制

Windows x64 安装包和 Linux x86_64 的 DEB、AppImage 均含 RuntimeShare 0.2.5。Linux 构建环境为 Ubuntu 26.04.1，部分组件需要 glibc 2.43，旧发行版兼容性未验证。

Qwen-Image-2.1 Turbo INT8 OpenVINO 版已在配备 32 GB 内存和 Intel Arc B390 的 Windows 电脑上验证。实际可用内存和显卡驱动会影响运行。Halogen 适用于兼容的 AMD 设备，运行依赖按需安装。

Windows 上 B-Line 依赖 Intel 显卡驱动提供的系统 Level Zero 加载器。从旧版升级时，请选择升级/替换现有运行时，旧服务可能不支持新的并发设置。Qwen4-35B-A3B B-Line INT4 与 DFlash2 单独下载，合计约 45.32 GB。

可选并发数取决于模型、设备和可用内存。Strata 在适配的 AMD HIP 设备上最高支持 8 路；B-Line 加载 Qwen4-35B-A3B INT4 时，普通解码和 DFlash2 均支持最高 4 路。输入较长时，部分请求可能排队。可通过并发性能测试查看实际同时生成内容的请求数。

Linux 上通过 SSH 或无桌面服务运行时，请确认启动服务的账号有权读写对应的 `/dev/dri/renderD*` 设备。仅登录 SSH 时，账号可能没有图形桌面会话授予的设备权限，导致 B-Line 探测失败或无法取得内存计划。请在本机桌面登录后重试，或让管理员为服务账号配置 GPU 访问权限。

## 历史资料：0.1.97 预览版（不代表 0.2.5 组件版本）

[English](compatibility.md) · [快速上手](getting-started.zh-CN.md)

ModelBeans 在 Intel 和 AMD 集成显卡 Windows 电脑上开发。首次公开预览提供 Windows x64 完整安装包，包含 RuntimeShare；模型需另行下载。[0.2.0 正式版](https://github.com/modelbeans/modelbeans-releases/releases/tag/v0.2.0) 新增 Linux amd64 的 Debian 安装包和 vLLM 支持，实机测试平台为 Ubuntu 24.04 和 Intel 集成显卡。独立显卡适配与验证属于后续计划。

不同显卡、驱动、模型架构和量化格式不能互相替代验收。最新候选包的 AMD / Strata 实机复核仍待完成，欢迎提供具体设备和模型的运行反馈。

| 后端 | 本包版本 | 使用边界 |
| --- | --- | --- |
| llama.cpp | b12359 | CPU / Vulkan；Intel 本机已有真实模型生成记录 |
| OpenVINO | Runtime 2026.4.1、GenAI 2026.4.1.0 | 已验证原生库加载；本次升级尚未完成真实 OpenVINO 模型推理验收 |
| ONNX | GenAI 0.19.0、ORT DirectML 1.24.4、DirectML 1.15.4 | CPU / DirectML 小型测试模型生成通过，不代表所有 ONNX 模型兼容 |
| stable-diffusion.cpp | master-1098-b521db4 | Intel Vulkan 的 Z-Image Q4_K_M 生图已有验证；其他模型组合需分别验证 |
| audio.cpp | 0.9.4 | 音频功能为实验性，任务、语言与参考音频要求因模型而异 |
| Strata | 套件 0.2.13、引擎 0.1.59 | 本 Windows 包使用 AMD HIP 路径，不支持 Intel 集显运行 Strata；不能由此推断其他后端也不可用 |

## 安装与资源

- 安装包约 629 MiB，解包后的应用与运行时约 2.52 GiB。安装还需共享运行时副本、解压缓存和临时空间；建议先预留至少 10 GiB，再另算模型文件所需空间。这是安装空间建议，不是实测峰值或所有模型的最低要求。
- 模型文件大小不等于运行内存。上下文、输出规模、模型组件和其他程序都会占用内存；集显共享内存不能与系统内存重复相加。
- 本预览包未数字签名，Windows 可能显示未知发布者或 SmartScreen 提示。请核对 GitHub 下载来源与 SHA256；遇到阻止运行时记录提示并反馈。校验值确认文件内容，不替代发布者数字签名。
- 从 Release 的 **Assets** 下载安装器。GitHub 自动生成的 **Source code** ZIP 仅包含公开资料，不是软件安装包。

## 功能边界

- 智能体仍在改进，连接成功和工具就绪评测不保证复杂任务完成。先在独立练习目录尝试，检查工具权限和实际文件变更；自动智能路由不属于本次可用承诺。
- 音频工作室保留语音生成、语音克隆、K 歌合成、音乐生成、声音设计。声音克隆需匹配模型能力和参考音频，不保证每个模型、语言或素材都有理想效果。
- 客户端接入包括 Claude Code、Codex CLI、OpenCode、WorkBuddy、DeepSeek Harness、Marvis。自动配置范围因客户端而异；Marvis 需手动保存接入信息。API 兼容以具体端点为准。
- 内置性能与智能体就绪评测是选型参考，不是完整 BeansEval；后者后续独立发布。
- 嵌入示例用于独立服务进程集成。独立 RuntimeShare / SDK 开发者包尚未发布；请不要把示例目录当成完整 SDK 分发。
- 本地模型推理在本机执行；模型下载、云端模型和联网工具仍会使用网络。

反馈请附版本、系统、CPU/GPU、驱动、模型、后端和复现步骤，并去除密钥、个人路径和私人文件内容。
