# Windows 单机 RTX 4090 运行 MiniCPM-o 4.5 语音-视觉全双工 Demo

> 适用环境：Windows 10/11 x64、单张 NVIDIA GeForce RTX 4090（24GB 显存）、摄像头、麦克风和扬声器/耳机。
>
> 本文核对日期：2026-08-28。MiniCPM-o 4.5 的 Demo 与依赖仍在快速更新；遇到与本文不同的界面时，以文末列出的官方链接为准。

## 0. 先看结论

当前这份 `MiniCPM-V` 仓库包含模型说明和离线推理示例，但根目录下的 `web_demos/` 主要是旧版 MiniCPM-V / MiniCPM-o 2.6 Demo，**不是 MiniCPM-o 4.5 的实时语音-视觉全双工 Web Demo**。不要直接运行 `web_demos/web_demo_2.6.py` 来验证 4.5。

对“Windows + 单张 RTX 4090”有两条合理路径：

| 路径 | 是否推荐 | 精度/显存 | 适用对象 |
|---|---:|---|---|
| **A. Windows 原生 Comni 桌面版（llama.cpp-omni）** | **首选** | GGUF；完整全模态 Q4 约 9GB、Q8 约 13GB、F16 约 20GB 显存 | 希望最快跑通摄像头、麦克风、语音输出和全双工 |
| **B. WSL2 + Docker + C++ 后端** | 次选 | GGUF；4090 可用 | 需要源码、Web/API 或二次开发 |
| PyTorch 全精度 Web Demo | **不建议用于本机** | 官方要求 Linux 且显存超过 28GB | 4090 只有 24GB，不满足官方最低要求 |

因此，最稳妥的顺序是：

1. 先走路径 A，确认硬件、模型和完整全双工链路可用；
2. 只有在需要源码/API 时再走路径 B；
3. 不要通过 CPU offload、降低帧率等方式强行把官方 PyTorch Demo 塞进 24GB 显存后仍期待实时全双工性能。

---

# 路径 A：Windows 原生 Comni 桌面版（推荐）

这是官方推荐的免编译 Windows 入口，底层使用 `llama.cpp-omni`。它支持 Windows CUDA、实时摄像头与麦克风输入、文本与语音输出，以及全双工全模态交互。

## Step 1：检查 Windows 和 NVIDIA 驱动

1. 按 `Win + R`，输入 `winver`，确认系统是 Windows 10/11 64 位。
2. 安装或更新 NVIDIA 驱动：
   - https://www.nvidia.com/Download/index.aspx
   - Game Ready Driver 或 Studio Driver 均可；建议使用最新稳定版。
3. 打开 PowerShell，运行：

```powershell
nvidia-smi
```

应看到 `NVIDIA GeForce RTX 4090`，且显存总量约为 `24564 MiB`。如果命令不存在或报错，先修复驱动，不要继续安装 Demo。

4. 关闭可能长期占用显存的程序，例如本地大模型服务、Stable Diffusion、游戏、视频渲染器和其他 CUDA 程序。任务管理器的“性能 -> GPU”可以辅助检查。

## Step 2：准备摄像头、麦克风和音频输出

1. 建议优先使用耳机，避免扬声器声音回灌到麦克风形成啸叫或模型自我对话。
2. 打开“设置 -> 隐私和安全性 -> 摄像头”，允许桌面应用访问摄像头。
3. 打开“设置 -> 隐私和安全性 -> 麦克风”，允许桌面应用访问麦克风。
4. 在“设置 -> 系统 -> 声音”中确认正确的输入、输出设备，并先用 Windows 自带录音机测试麦克风。

## Step 3：下载并安装 Comni

1. 打开官方发布页：

   https://github.com/tc-mb/llama.cpp-omni/releases/latest

2. 下载 Windows x64 安装器：

   `Comni-Setup-win64.exe`

   官方固定下载地址为：

   https://github.com/tc-mb/llama.cpp-omni/releases/latest/download/Comni-Setup-win64.exe

3. 双击安装。若 Windows SmartScreen 弹出提示：
   - 先确认下载来源确实是上面的 GitHub 官方 Release；
   - 再选择“更多信息 -> 仍要运行”。
4. 安装后从开始菜单启动 `Comni`。

不要从不明网盘下载重新打包的安装器。

## Step 4：下载 MiniCPM-o 4.5 GGUF 模型

Comni 新版通常提供模型管理或下载入口。首次运行时：

1. 打开模型管理页面；
2. 选择 **MiniCPM-o 4.5**，不要选 MiniCPM-o 2.6，也不要选 MiniCPM-V 4.5；
3. 首次建议选择 `Q4_K_M`，它最容易确认整条链路正常；
4. 模型来源优先选：
   - Hugging Face：`openbmb/MiniCPM-o-4_5-gguf`
   - ModelScope（国内网络通常更稳定）：在应用中选择对应 ModelScope 源；
5. 等待全部组件下载完成。全模态模型不只有一个 LLM 文件，还必须包含视觉、音频、TTS 和 Token2Wav 组件；不要在下载未结束时开始会话。

常见的完整目录结构如下，实际文件名可能随版本略有变化：

```text
MiniCPM-o-4_5-gguf/
├─ MiniCPM-o-4_5-Q4_K_M.gguf
├─ audio/
│  └─ MiniCPM-o-4_5-audio-F16.gguf
├─ vision/
│  └─ MiniCPM-o-4_5-vision-F16.gguf
├─ tts/
│  ├─ MiniCPM-o-4_5-tts-F16.gguf
│  └─ MiniCPM-o-4_5-projector-F16.gguf
└─ token2wav-gguf/
   ├─ encoder.gguf
   ├─ flow_matching.gguf
   ├─ flow_extra.gguf
   ├─ hifigan2.gguf
   └─ prompt_cache.gguf
```

量化选择建议：

- `Q4_K_M`：首跑推荐，完整全模态约 9GB 显存；
- `Q8_0`：质量和占用折中，约 13GB 显存；
- `F16`：约 20GB 显存，4090 理论上能容纳，但还要给 CUDA 上下文、KV cache、桌面显示和其他程序留余量。首跑不要选它。

如果应用内下载失败，可以从以下页面手动下载，但必须保留完整目录结构：

- https://huggingface.co/openbmb/MiniCPM-o-4_5-gguf
- https://modelscope.cn/models/OpenBMB/MiniCPM-o-4_5-gguf

## Step 5：选择 CUDA 并加载模型

1. 在 Comni 设置中选择 NVIDIA/CUDA 后端；如果有设备下拉框，选择 `GPU 0 - RTX 4090`。
2. GPU layers 使用默认值或全部卸载到 GPU（常见值为 `99`）。
3. Context size 首次使用默认值；若需要手动填写，先用 `4096` 或 `8192`，不要一开始设置非常大的上下文。
4. 选择刚下载的 `MiniCPM-o 4.5 Q4_K_M` 完整模型目录。
5. 点击加载，等待状态变为 Ready/Idle。首次初始化可能需要几十秒。
6. 另开 PowerShell，运行：

```powershell
nvidia-smi -l 1
```

应看到 Comni/llama 相关进程占用 GPU 显存。按 `Ctrl + C` 停止监控。

## Step 6：先做音频全双工测试

先排除摄像头因素：

1. 在模式页选择 `Audio Full-Duplex` / “音频全双工”；
2. 允许应用使用麦克风；
3. 点击开始；
4. 用普通语速说：“你好，请用中文简单介绍你自己。”；
5. 模型开始说话后，再说：“先暂停，我还有一个问题。”，检查模型是否能在输出期间继续接收你的语音。

通过标准：

- 能识别你的语音；
- 能流式显示文本并播放语音；
- 模型输出时输入通道仍工作，而不是必须等它说完；
- 停止会话后显存能够稳定或被会话重置。

如果只有文字没有声音，优先检查 Windows 默认输出设备、应用音量混合器和 TTS/Token2Wav 文件是否完整。

## Step 7：运行语音-视觉全双工 Demo

1. 返回模式页，选择 `Omnimodal Full-Duplex` / `Omni` / “全模态全双工”；
2. 在摄像头列表中选择正确设备；
3. 在麦克风列表中选择正确设备；
4. 保持 TTS/Voice Output 开启；
5. 首次测试先使用默认系统提示词和默认参考音频；
6. 点击开始，将一个物体或文字放到摄像头前并说：

   “请告诉我你看到了什么。接下来如果画面发生明显变化，请主动提醒我。”

7. 在模型说话时移动物体，或把另一个物体放入画面，再继续说话，验证它是否能边看、边听、边说；
8. 完成后使用界面的 Stop/End Session 正常结束，不要直接在生成中强杀进程。

建议首跑条件：

- 摄像头 720p；
- 光线充足；
- 使用耳机；
- Q4_K_M；
- 不开自定义声音克隆；
- 关闭其他 GPU 程序。

## Step 8：可选——设置中文系统提示词和参考音频

基础链路正常后再自定义：

```text
你是一个中文实时视觉语音助手。请持续关注摄像头画面和用户语音，回答简洁自然；当画面出现明显变化或潜在危险时主动提醒。不要在没有必要时频繁打断用户。
```

参考音频建议：

- 单人、无背景音乐、无混响；
- WAV 格式优先；
- 清晰、音量稳定；
- 内容不宜过短；
- 仅使用你有权使用的声音，不要未经许可克隆他人声音。

---

# 路径 B：WSL2 + Docker + C++ Web Demo（需要源码/API 时）

该路径继续使用 4090 友好的 GGUF/C++ 后端，但通过官方 `MiniCPM-o-Demo` 提供 HTTPS Web 页面、Gateway、Worker 和 API。它不是“纯 Windows 原生 Python”，而是在 Windows 的 WSL2 Linux 环境中运行。

> 注意：这里应克隆独立的 `OpenBMB/MiniCPM-o-Demo` 仓库。当前这份 `MiniCPM-V` 仓库不是 4.5 实时 Demo 服务仓库。

## Step 1：启用 WSL2

以管理员身份打开 PowerShell：

```powershell
wsl --install -d Ubuntu-24.04
wsl --update
wsl --set-default-version 2
```

按提示重启，首次打开 Ubuntu 时创建 Linux 用户。然后检查：

```powershell
wsl --status
wsl -l -v
```

Ubuntu 的 VERSION 应为 `2`。

## Step 2：安装支持 WSL2 GPU 的 NVIDIA 驱动

Windows 主机安装最新 NVIDIA 驱动即可，**不要在 WSL 内另外安装 Linux NVIDIA 内核驱动**。进入 Ubuntu 后运行：

```bash
nvidia-smi
```

如果 WSL 中看不到 4090，先参考 NVIDIA 官方 WSL 指南修复：

https://docs.nvidia.com/cuda/wsl-user-guide/index.html

## Step 3：安装 Docker Desktop

1. 下载并安装 Docker Desktop：
   https://www.docker.com/products/docker-desktop/
2. 在 Docker Desktop 中启用：
   - `Use the WSL 2 based engine`
   - `Resources -> WSL Integration -> Ubuntu-24.04`
3. 在 WSL 的 Ubuntu 终端验证：

```bash
docker version
docker compose version
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

最后一条命令必须能在容器中看到 RTX 4090。

## Step 4：在 WSL 的 Linux 文件系统中准备代码

不要把项目放在 `/mnt/c/...` 后运行，跨文件系统会明显拖慢大量小文件和构建操作。使用 WSL 的 `$HOME`：

```bash
sudo apt update
sudo apt install -y git git-lfs openssl python3-venv
cd ~
git clone https://github.com/OpenBMB/MiniCPM-o-Demo.git
cd MiniCPM-o-Demo
```

官方当前维护的 Docker Compose 快速启动文件在主分支中。先确认文件存在：

```bash
ls docker-compose.cpp.yml docker/Dockerfile.cpp-worker-backend
```

## Step 5：下载 GGUF 模型

安装 Hugging Face CLI：

```bash
python3 -m venv ~/venvs/hf
source ~/venvs/hf/bin/activate
python -m pip install -U pip huggingface_hub
```

下载 Q4_K_M 和全模态配套组件：

```bash
mkdir -p ~/models/MiniCPM-o-4_5-gguf
huggingface-cli download openbmb/MiniCPM-o-4_5-gguf \
  --include "MiniCPM-o-4_5-Q4_K_M.gguf" "audio/*" "vision/*" "tts/*" "token2wav-gguf/*" \
  --local-dir ~/models/MiniCPM-o-4_5-gguf
```

如果当前 `huggingface_hub` 只提供新命令，也可将开头替换为：

```bash
hf download openbmb/MiniCPM-o-4_5-gguf \
  --include "MiniCPM-o-4_5-Q4_K_M.gguf" "audio/*" "vision/*" "tts/*" "token2wav-gguf/*" \
  --local-dir ~/models/MiniCPM-o-4_5-gguf
```

国内网络可改用 ModelScope。下载完成后确认各组件都存在：

```bash
find ~/models/MiniCPM-o-4_5-gguf -maxdepth 2 -type f | sort
```

这里的 `find` 只检查本地 Linux 目录，不要对网络盘或远程挂载目录递归扫描。

## Step 6：生成本地 HTTPS 证书

摄像头和麦克风的浏览器 API 需要安全上下文。进入 Demo 仓库：

```bash
cd ~/MiniCPM-o-Demo
mkdir -p certs data
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout certs/key.pem \
  -out certs/cert.pem \
  -subj "/CN=minicpm-o"
```

## Step 7：启动 C++ 后端 Compose

```bash
cd ~/MiniCPM-o-Demo
export GGUF_MODEL_HOST_PATH="$HOME/models/MiniCPM-o-4_5-gguf"
export GATEWAY_HOST_PORT=8006
export CPP_GPU_ID=0

docker compose -f docker-compose.cpp.yml up -d --build
```

首次构建和加载耗时较长。查看状态和日志：

```bash
docker compose -f docker-compose.cpp.yml ps
docker compose -f docker-compose.cpp.yml logs -f gateway cpp-worker-backend
```

看到后端完成模型初始化、Worker 处于 idle/ready 后，按 `Ctrl + C` 退出日志跟随；容器仍会在后台运行。

另开 WSL 终端检查显存：

```bash
watch -n 1 nvidia-smi
```

## Step 8：在 Windows 浏览器中打开 Demo

打开：

```text
https://localhost:8006
```

首次访问自签名证书会出现浏览器警告。在确认地址是本机 `localhost:8006` 后，选择继续访问，然后授权摄像头和麦克风。

测试顺序与路径 A 相同：

1. 先测试 Audio Full-Duplex；
2. 再测试 Omnimodal Full-Duplex；
3. 首跑使用 Q4_K_M、720p 摄像头和耳机。

## Step 9：停止、重启与更新

停止：

```bash
cd ~/MiniCPM-o-Demo
docker compose -f docker-compose.cpp.yml down
```

重启：

```bash
cd ~/MiniCPM-o-Demo
export GGUF_MODEL_HOST_PATH="$HOME/models/MiniCPM-o-4_5-gguf"
export GATEWAY_HOST_PORT=8006
export CPP_GPU_ID=0
docker compose -f docker-compose.cpp.yml up -d
```

更新前先停止服务，再拉取并重建：

```bash
cd ~/MiniCPM-o-Demo
docker compose -f docker-compose.cpp.yml down
git pull --ff-only
docker compose -f docker-compose.cpp.yml up -d --build
```

---

# 为什么不推荐在 RTX 4090 上运行 PyTorch 全精度 Web Demo

官方 PyTorch Demo 当前明确要求：

- NVIDIA GPU 显存 **超过 28GB**；
- Linux 操作系统；
- 默认单 Worker 初始化后显存约 21.5GB，但加载峰值、CUDA 工作区、KV cache、视觉/语音流以及运行余量仍使官方最低门槛高于 4090 的 24GB。

本仓库 README 中提到普通 Transformers 推理约 19GB，指的是特定推理场景，**不能等同于完整实时 Web Demo 的峰值显存要求**。完整 Demo 同时包含视觉编码、音频编码、LLM、TTS、Token2Wav、流式缓存和服务层。

所以：

- RTX 4090 上首选 llama.cpp-omni 的 Q4_K_M 或 Q8_0；
- 不要安装本仓库旧的 `requirements.txt` / `requirements_o2.6.txt` 来部署 4.5 Demo；
- 不要把 MiniCPM-o 2.6 的 `web_demos/minicpm-o_2.6/` 当作 4.5 Demo 修改模型名后直接运行；
- 如果未来 PyTorch Demo 官方将门槛降低到 24GB，再按其当时的 README 部署。

---

# 常见问题排查

## 1. 应用没有使用 RTX 4090

检查：

```powershell
nvidia-smi
```

- 更新驱动；
- 在 Windows“设置 -> 系统 -> 显示 -> 图形”中将 Comni 设置为“高性能”；
- 笔记本需确认外接显示/混合显卡设置，但桌面 4090 通常不需要；
- WSL 路径需先通过 `docker run --rm --gpus all ... nvidia-smi`。

## 2. CUDA out of memory

按顺序处理：

1. 停止其他占用显存的程序；
2. 重启 Comni 或容器，清理旧会话；
3. 使用 `Q4_K_M`，不要先用 F16；
4. 降低 context size；
5. 降低摄像头分辨率/高分辨率视觉切片设置；
6. 不要同时启动 Comni 和 WSL Docker Demo。

## 3. 摄像头或麦克风无法打开

- 检查 Windows 隐私权限；
- 关闭正在独占设备的 Zoom、Teams、OBS、微信等；
- Web Demo 必须使用 `https://localhost:8006`，不要使用不安全的普通 HTTP；
- 在浏览器地址栏左侧站点权限中重新允许 Camera/Microphone；
- 更换 Chrome 或 Edge 最新稳定版测试。

## 4. 有文字但没有语音

- 确认 TTS 没有关闭；
- 检查 Windows 音量混合器和正确输出设备；
- 确认 `tts/` 与 `token2wav-gguf/` 文件完整；
- 重新下载失败或大小异常的文件；
- WSL Docker 路径查看 `cpp-worker-backend` 日志。

## 5. 模型听到自己的声音并反复对话

- 改用耳机；
- 降低扬声器音量和麦克风增益；
- 开启应用中的回声消除（如该版本提供）；
- 不要把“立体声混音/系统回放”选作麦克风输入。

## 6. 延迟高或画面卡顿

- 首先使用 Q4_K_M；
- 摄像头降到 720p；
- 关闭高分辨率或高刷新视觉模式；
- 关闭浏览器其他高负载标签页；
- 保证模型位于本地 SSD，而不是机械硬盘、网络盘或 `/mnt/c` 下的 WSL 跨文件系统目录；
- 检查 GPU 温度、功耗和是否发生降频。

## 7. Hugging Face 下载慢或中断

- 改用 ModelScope；
- 使用 CLI 的断点续传重新执行同一命令；
- 确认磁盘有足够空间；
- 不要只下载主 LLM GGUF，必须下载所有全模态组件。

## 8. 如何确认是真正的全双工

不要只看“能语音聊天”。正确测试是：

1. 模型正在输出语音；
2. 此时你继续说话或改变摄像头画面；
3. 输入流没有因输出而停止；
4. 模型随后能依据输出期间的新语音/新画面继续响应，或被打断/切回监听状态。

轮次式“你说完 -> 模型说完 -> 你再说”属于半双工或轮次对话，不是本文目标。

---

# 建议的验收清单

- [ ] `nvidia-smi` 正确识别 RTX 4090；
- [ ] 使用 MiniCPM-o **4.5**，不是 MiniCPM-V 4.5 或 MiniCPM-o 2.6；
- [ ] Q4_K_M 主模型和 Vision/Audio/TTS/Token2Wav 组件完整；
- [ ] Audio Full-Duplex 能边听边说；
- [ ] Omnimodal Full-Duplex 能同时接收摄像头和麦克风；
- [ ] 有流式文本和语音输出；
- [ ] 模型输出期间改变画面/继续说话，输入仍被处理；
- [ ] 使用耳机时无明显回声自激；
- [ ] 连续运行 10 分钟没有 OOM、崩溃或显存持续增长；
- [ ] 能使用 Stop/End Session 正常结束并开始新会话。

---

# 官方资料

1. MiniCPM-o 4.5 模型主页：
   https://huggingface.co/openbmb/MiniCPM-o-4_5
2. MiniCPM-o 4.5 官方实时 Demo 服务仓库：
   https://github.com/OpenBMB/MiniCPM-o-Demo
3. llama.cpp-omni：
   https://github.com/tc-mb/llama.cpp-omni
4. Windows/macOS Comni 安装器：
   https://github.com/tc-mb/llama.cpp-omni/releases/latest
5. GGUF 模型：
   https://huggingface.co/openbmb/MiniCPM-o-4_5-gguf
6. NVIDIA CUDA on WSL 指南：
   https://docs.nvidia.com/cuda/wsl-user-guide/index.html

如果目标只是“在这台 Windows 4090 上尽快跑通语音-视觉全双工”，请直接从**路径 A**开始。只有需要修改协议、接入 API 或二次开发时，才投入时间配置路径 B。
