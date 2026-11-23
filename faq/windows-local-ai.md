# Windows 本地 AI 与 Python 实测问答

下面每条都是在真实机器上踩过坑、跑通过的原创解答，不是抄文档。
每条末尾注明了相关的 GitHub issue（别人也在问的同类问题）和实测环境。

## Q1：Windows 上 pip 装包报 `ValueError: check_hostname requires server_hostname` 怎么办？

**现象**：系统代理开着（例如 127.0.0.1:7897）时，`pip install` 直接报错，
换节点、加 `--proxy=""`、清空 pip 配置和环境变量都没用。

**解决**：临时关掉系统代理再装，装完立即开回。

1. 关代理（注册表 `ProxyEnable` 改 0，或在系统设置里关）
2. `pip install <包名>`，直连安装
3. 装完把代理开回（`ProxyEnable` 改 1）

**实测**：2026-10-28，Python 3.10，系统代理 127.0.0.1:7897，
按此办法一次装上 pdfplumber 0.11.10。

**相关 issue**：<https://github.com/pypa/pip/issues/11473>、
<https://github.com/pypa/pip/issues/12906>

## Q2：llama-cpp-python 装了 CUDA 版，GPU 还是没启用怎么办？

**现象**：`import llama_cpp` 不报错，但 `llama_cpp.llama_supports_gpu_offload()`
返回 False；逐个加载 DLL 检查时 `ggml-cuda.dll` 本身 FAIL，其余跟随 FAIL。

**原因**：轮子的 CUDA 大版本和本机装的 CUDA Toolkit 对不上。
例如 cu124 的轮子要 `cudart64_12.dll`，本机只有 CUDA 13.4，
往 PATH 里加 13 版目录也没用。

**解决**：换与本机 CUDA 大版本一致的轮子。

1. 下对应版本的轮子，例如本机 CUDA 13.4 就用 cu132 轮子（v0.3.36-cu132，
   win_amd64，约 218MB）
2. `--no-deps` 本地安装
3. 验证必须一行写齐（先把 CUDA 的 bin 目录放进 PATH 再测）：

```powershell
$env:Path = "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.4\bin\x64;" + $env:Path; python -c "import llama_cpp; print(llama_cpp.llama_supports_gpu_offload())"
```

出 `True`，且初始化日志认到显卡（如 RTX 3060 Laptop 6143MiB），才算通。

**注意**：轮子文件名不能改名，改名即报 `is not a valid wheel filename`，
用文件夹区分版本；pip 走 PyPI 查依赖时同样受系统代理影响（见 Q1），
先关代理装好 `diskcache numpy jinja2` 再开回。

**实测**：2026-11-02，RTX 3060 Laptop 6GB + CUDA Toolkit 13.4 + Python 3.10。

**相关 issue**：<https://github.com/abetlen/llama-cpp-python/issues/2013>

## Q3：Ollama 自己建的看图模型，拖图没反应怎么办？

**现象**：Modelfile 里写了两个 FROM（模型 + mmproj），`ollama create` 报 success，
但 `ollama show` 里 Capabilities 只有 completion / tools / thinking，
没有 vision；聊天窗口拖图进去还是红色报错。

**原因**：Modelfile 双 FROM 挂 mmproj 的写法在本机 Ollama 上无效。
中间输出的 success 不等于能力生效。

**解决**：看图直接用官方 pull 下来的 Gemma，例如 `gemma4:12b`，
不要自己拼 Modelfile。vision 是否生效只认两个标准：

- `ollama show <模型名>` 的 Capabilities 里有 vision，或
- 实际拖一张图进去能正常识别

**实测**：2026-11-10，Windows Ollama，gemma4:12b。

**相关 issue**：<https://github.com/ollama/ollama/issues/16532>、
<https://github.com/ollama/ollama/issues/16264>

## Q4：Windows 上 .bat 文件一跑就报“不是内部或外部命令”，中文全乱了怎么办？

**现象**：.bat 文件用 UTF-8 + LF 换行保存，中文 Windows 的 cmd.exe 解析会错乱，
命令被切碎，报“不是内部或外部命令”。

**原因**：cmd.exe 默认按 GBK（ANSI）编码、按 CRLF 换行解析批处理，
UTF-8 + LF 的文件不在它的预期内。

**解决**：交付前把 .bat 转成 CRLF 换行 + GBK 编码，例如用 Python：

```python
data = open("run.bat", encoding="gbk").read()
open("run.bat", "w", encoding="gbk", newline="").write(data.replace("\n", "\r\n"))
```

转完再双击运行。

**实测**：2026-10-02，小米精简脚本 debloat.bat / restore.bat 交付时遇到并修复。

**相关 issue**：<https://github.com/anomalyco/opencode/issues/31276>
（LF-only 的 .bat/.cmd 在 Windows 上出问题）
