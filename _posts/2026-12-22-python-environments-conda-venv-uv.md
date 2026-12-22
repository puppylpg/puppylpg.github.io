---
title: "Python 怎么找包，Conda、venv 和 uv 又是怎么隔离环境的？"
date: 2026-12-22 22:47:03 +0800
categories: [tech]
tags: [python, conda, venv, uv, pip]
description: "Shell 按 PATH 找到 python，Python 又怎么知道去哪儿找包？从 sys.path 讲到 Conda 的安装前缀、venv 的 pyvenv.cfg，以及 uv sync 怎么给项目配好 Python 和依赖。"
---

1. Table of Contents, ordered
{:toc}

我用 Conda 比较多。`conda activate video` 干了什么，我大概知道。把这个环境的 `bin` 目录放到 `PATH` 最前面，接下来敲 `python`，自然就用上了这个环境里的 Python。

可等到 Python 真跑起来，执行到 `import requests` 这一行，它怎么知道该去哪儿找 `requests`？

换成 venv，这个问题就更有意思了。两个项目的 `.venv/bin/python`，顺着软链接找过去，居然是**同一个 Python**。那它怎么知道这次该用项目 A 的 `requests`，下次又该用项目 B 的？

## Python 也有自己的 PATH

假设有个视频处理项目，Python 代码用 `requests` 下载视频，再调用 FFmpeg 转码。先不处理视频，写个 `main.py` 看看这几个东西都是从哪儿找来的。

```python
import shutil
import sys

import requests

print(sys.executable)
print(requests.__file__)
print(shutil.which("ffmpeg"))
```

先用普通 Python 跑一遍，后面每换一个环境，还是跑这几行代码。

假设在一台 Linux 机器上，Python 3.12 装在 `/usr/local` 下，已经给它装过 `requests`，还没装 FFmpeg。打开一个没激活任何环境的 Shell，在 `/work/video` 下执行 `python main.py`。

```text
/usr/local/bin/python
/usr/local/lib/python3.12/site-packages/requests/__init__.py
None
```

第一行是正在运行的 Python。第二行是它实际导入的 `requests`。两条路径都从 `/usr/local` 开始，一个在 `bin` 里，一个在 `lib` 里。第三行的 `None` 表示沿着当前的 `PATH` 没找到 `ffmpeg`。如果系统已经把 FFmpeg 装在 `/usr/bin` 下，这一行就可能是 `/usr/bin/ffmpeg`。

后面的 Conda、venv 和 uv 分别从这个初始状态出发。**看每次输出时，留意哪几行换了目录，哪几行没变。**

**Shell 用 `PATH` 找 `python`，Python 用 `sys.path` 找 `requests`。** `sys.path` 就是个列表，可以直接打印出来。

```python
import sys

for path in sys.path:
    print(path)
```

在这份列表里就能看到刚才第二行里的 `site-packages`。下面列出 `sys.path` 的常见组成，省略了 zip 等条目，具体路径随安装方式而异。

| 搜索位置 | 怎么来的 | 能找到什么 |
| --- | --- | --- |
| `/work/video` | 入口脚本所在目录 | 自己写的 `utils.py` |
| `/work/common` | 假设设置了 `PYTHONPATH=/work/common` | 额外指定的公共模块 |
| `/usr/local/lib/python3.12` | Python 的标准库目录 | `json`、`asyncio` |
| `/usr/local/lib/python3.12/lib-dynload` | Python 的原生扩展目录 | `_socket` 等扩展模块 |
| `~/.local/lib/python3.12/site-packages` | 用户级包目录，启用且存在时加入 | 装给当前用户的包 |
| `/usr/local/lib/python3.12/site-packages` | 这套 Python 的第三方包目录 | `requests` 等第三方包 |

这里的 `~` 表示用户主目录。最后两类目录通常由 Python 启动时自动导入的 [`site` 模块](https://docs.python.org/zh-cn/3/library/site.html)加进来。

第一次 `import requests`，按普通文件查找的规则，Python 会依次在这些目录下找 `requests/__init__.py` 或 `requests.py` 等文件。假如我在 `main.py` 旁边也写了个 `requests.py`，很可能先找到自己写的这个。至于用 pip 装的 `requests`，还在 `site-packages` 里好好待着，压根儿没轮到它。

这里要区分一下“遍历”和“递归”。**Python 会依次遍历 `sys.path` 中的目录，但不会递归搜索这些目录下的所有子目录。**

假设 `sys.path` 里只有两个目录，`/A` 排在 `/B` 前面。

```python
sys.path = ["/A", "/B"]
```

```text
/A/
├── utils/
│   └── foo.py
└── bar.py

/B/
└── foo.py
```

这时执行 `import foo`，会导入哪个 `foo.py`？

Python 先在 `/A` 下找，没找到 `/A/foo.py`，接着就去 `/B` 下找，找到了 **`/B/foo.py`**。虽然 `/A` 排在前面，但 `/A` 在 `sys.path` 里，并不意味着 `/A/utils` 也在里面。

要导入 `/A/utils/foo.py`，可以写 `import utils.foo`。这次 Python 先沿着 `sys.path` 找到 `utils` 包，再沿着包自己的 `utils.__path__` 找 `foo.py`。如果想直接写 `import foo` 就找到它，也可以在**第一次导入前**把 `/A/utils` 放到搜索路径最前面。

```python
import sys

sys.path.insert(0, "/A/utils")
import foo
```

为什么强调“第一次导入前”？如果已经导入了 `/B/foo.py`，再改 `sys.path`，下一次 `import foo` 通常会直接复用 [`sys.modules` 缓存](https://docs.python.org/zh-cn/3/reference/import.html#the-module-cache)里的 `foo`，连目录都不用找了。

回到开头的例子，假设 `PATH` 里有两套 Python 的 `bin`，只有第二套装了 `requests`。第一套 Python 找不到 `requests` 时，会接着去第二套里找吗？

**不会。** Shell 找到第一个 `python`，就已经完成任务了。第二套 Python 的 `bin` 即使紧跟在后面，它的 `site-packages` 也不会因此出现在第一套 Python 的 `sys.path` 里。

回头看表里最关心的两个目录，它们前面都有一截 `/usr/local`。

```text
/usr/local/lib/python3.12/                ← 标准库
/usr/local/lib/python3.12/site-packages/  ← 第三方包
```

想让两个项目用不同版本的 `requests`，可以把前面那截 `/usr/local` 整个换掉。也可以让第一行保持原样，只换第二行的前缀。Conda 和 venv 恰好把这两种做法都演示了一遍。

## Conda 给每个环境装一套软件

### 每个环境都像一个小号的 /usr/local

在 Linux 上从源码装过软件的话，可能见过这几行。

```bash
./configure --prefix=/usr/local
make
make install
```

`/usr/local` 叫作**安装前缀（installation prefix）**。软件安装时，可执行文件放到它下面的 `bin/`，库文件放到 `lib/`，头文件放到 `include/`，共享数据放到 `share/`。

既然这个前缀可以自己指定，给项目 A 指一个，给项目 B 再指一个，不就有了两套各自独立的软件目录？

Conda 的环境就可以这么理解。比如给视频项目建个环境。

```bash
conda create -n video -c conda-forge python=3.12 requests ffmpeg
conda activate video
echo "$CONDA_PREFIX"
```

假设 Miniconda 装在家目录下，旁边还有一个用 Python 3.13 的项目。把两个环境展开看看，下面是简化的目录结构。

```text
~/miniconda3/envs/
├── video/
│   ├── bin/
│   │   ├── python
│   │   ├── ffmpeg
│   │   └── ffprobe
│   ├── lib/
│   │   ├── libavcodec.so
│   │   └── python3.12/
│   │       ├── json/
│   │       └── site-packages/
│   │           └── requests/
│   ├── include/
│   ├── share/
│   └── conda-meta/
└── other/
    ├── bin/
    │   └── python
    └── lib/
        └── python3.13/
            ├── json/
            └── site-packages/
```

`video/` 整个目录就是这个环境的前缀。想自己选位置，也可以在 [`conda create`](https://docs.conda.io/projects/conda/en/stable/commands/create.html) 时直接指定 `--prefix /work/envs/video`。

### Python 在 Conda 里也只是一个软件包

[`conda activate video`](https://docs.conda.io/projects/conda/en/stable/dev-guide/deep-dives/activation.html) 会设置 `CONDA_PREFIX`，把 `$CONDA_PREFIX/bin` 放到当前 Shell 的 `PATH` 前面，还可以执行软件包提供的激活脚本。

这时再执行 `python main.py`，典型的输出如下，家目录简写成 `~`。

```text
~/miniconda3/envs/video/bin/python
~/miniconda3/envs/video/lib/python3.12/site-packages/requests/__init__.py
~/miniconda3/envs/video/bin/ffmpeg
```

**三行都变了。** Python 和 `requests` 一起从 `/usr/local` 换到了 `video` 这个前缀下。第三行也从 `None` 变成了一个路径，因为刚才 `conda create` 时连 FFmpeg 也装进去了。

```mermaid
flowchart TD
    A["PATH 最前面是 video/bin"] --> B["执行 python main.py"]
    B --> C["video/bin/python"]
    C --> D["import requests"]
    C --> E["shutil.which('ffmpeg')"]
    D -->|"按 sys.path 查找"| F["video/lib/python3.12/<br/>site-packages/requests/"]
    E -->|"按继承的 PATH 查找"| G["video/bin/ffmpeg"]
    style F fill:#86d9ac
    style G fill:#9dc8fa
```

`video/bin/python` 怎么知道自己的安装前缀是 `video/`？在 Linux 上，CPython 通常从解释器所在的位置往上找。比如在 `video/lib/python3.12/os.py` 找到了标准库的[标志文件](https://docs.python.org/zh-cn/3/library/sys_path_init.html)，就能认出 `video/` 是安装根目录。

这时打印一下 Python 里的两个属性。

```python
import sys

print(sys.base_prefix)
print(sys.prefix)
```

在这个例子里，两行通常都会输出同一个目录，也就是 `~/miniconda3/envs/video`。`site` 模块再把这个前缀下的 `lib/python3.12/site-packages` 加进 `sys.path`。

整个过程用不着 Python 去读 `CONDA_PREFIX`。把这套 Python 单独装在这里，它自己就能顺着目录找到包。

再看 `ffmpeg`。它也是个命令，照样能从 `video/bin` 里找到。要是这里没有 `git`，Shell 还可以接着往后找系统里的 `git`。

至于 FFmpeg 运行时需要的 `libavcodec.so`，那又归动态链接器管了。Conda 打包时可以把[库的相对位置](https://docs.conda.io/projects/conda-build/en/3.21.x/resources/use-shared-libraries.html)写进程序，让它能找到同一个安装前缀下的库。只把 `bin` 加到 `PATH` 里，解决不了动态库的查找问题。

我觉得这才是 Conda 最有用的地方。**哪怕 Python 从来没支持过虚拟环境，给它换个安装前缀，这套办法照样成立。** 再往前想一步，假如我只想给两个项目各装一个版本的 FFmpeg，环境里连 Python 都可以没有。

## venv 让同一个 Python 去不同的地方找包

假设两个项目都用 Python 3.12，只是一个要用老版本的 `requests`，另一个要用新版本。标准库都一样，能不能只给每个项目分一个 `site-packages`？

```bash
/usr/local/bin/python3.12 -m venv /work/video/.venv
/usr/local/bin/python3.12 -m venv /work/other/.venv
```

这次换个角度看目录。假设两个环境都用 `/usr/local/bin/python3.12` 创建，在 Linux 上常见的布局是这样的，图中省略了中间的软链接。

```text
/usr/local/
├── bin/python3.12
└── lib/python3.12/
    ├── json/
    ├── asyncio/
    └── site-packages/

/work/video/.venv/
├── pyvenv.cfg
├── bin/
│   ├── activate
│   └── python -> /usr/local/bin/python3.12
└── lib/python3.12/site-packages/

/work/other/.venv/
├── pyvenv.cfg
├── bin/
│   ├── activate
│   └── python -> /usr/local/bin/python3.12
└── lib/python3.12/site-packages/
```

### 两个软链接指向同一个 Python，它怎么知道自己是谁？

假设现在执行的是 `/work/video/.venv/bin/python`。如果 Python 一上来就把软链接解析到底，只记得自己在 `/usr/local/bin` 下，两个项目的区别就丢了。

所以 [Python 的虚拟环境设计（PEP 405）](https://peps.python.org/pep-0405/)特意保留了这条信息。**找 `pyvenv.cfg` 时，Python 会先看启动它的那个入口旁边和上一级目录。** 顺着 `/work/video/.venv/bin/python` 往上看，刚好就能看到 `/work/video/.venv/pyvenv.cfg`。

```ini
home = /usr/local/bin
include-system-site-packages = false
```

这里最容易看反的是 `home`。它指向创建环境时用的**基础 Python 所在的目录**。至于当前虚拟环境在哪儿，配置文件自己就在那里，没必要再写一遍。

于是 Python 可以把原本相同的两个值分开。它们都是 `sys` 模块的属性，在 Python 里直接打印就能看到。

| 启动哪个 Python | `sys.base_prefix`（基础安装） | `sys.prefix`（当前环境） |
| --- | --- | --- |
| `/usr/local/bin/python3.12` | `/usr/local` | `/usr/local` |
| `/work/video/.venv/bin/python` | `/usr/local` | `/work/video/.venv` |
| `/work/other/.venv/bin/python` | `/usr/local` | `/work/other/.venv` |

这两个值的区别在 Python 启动、准备搜索路径的时候就用上了。标准库目录从 `sys.base_prefix` 推出来，当前环境的 `site-packages` 从 `sys.prefix` 推出来。

```mermaid
flowchart TD
    A["video/.venv/bin/python"] --> S["同一套标准库<br/>/usr/local/lib/python3.12/"]
    B["other/.venv/bin/python"] --> S
    A --> V["/work/video/.venv/lib/python3.12/<br/>site-packages/requests/"]
    B --> O["/work/other/.venv/lib/python3.12/<br/>site-packages/requests/"]
    style S fill:#9dc8fa
    style V fill:#86d9ac
    style O fill:#f9d976
```

配置里的 `include-system-site-packages = false` 还让 Python 跳过基础安装里的第三方包。等执行到 `import`，这些目录已经排进了同一份 `sys.path`。Python 根本不用预先知道 `json` 是标准库、`requests` 是第三方包，按顺序找就行。

**同一个 Python，换个入口启动，标准库的位置没变，找第三方包的地方变了。** 这一步需要 Python 自己认识 `pyvenv.cfg`，也正是 venv 和 Conda 在隔离原理上的区别。

### 那还要 activate 干吗？

在 `/work/video` 下可以直接执行下面两条命令。

```bash
.venv/bin/python -m pip install requests
.venv/bin/python main.py
```

这次 `main.py` 打印的是下面三行。

```text
/work/video/.venv/bin/python
/work/video/.venv/lib/python3.12/site-packages/requests/__init__.py
None
```

和普通 Python 比，**前两行换到了项目的 `.venv` 下，第三行没变。** 第一行虽然是个软链接，第二行却实实在在指向项目自己装的 `requests`。从头到尾都没激活过环境，Python 已经能找到它了。

那 [`source .venv/bin/activate`](https://docs.python.org/zh-cn/3/library/venv.html#how-venvs-work) 有什么用？它会把 `.venv/bin` 放到**当前 Shell** 的 `PATH` 前面。这样以后敲 `python` 就可以省掉前面的 `.venv/bin/`，直到退出环境。

```bash
source .venv/bin/activate
command -v python
# /work/video/.venv/bin/python

deactivate
command -v python
# /usr/local/bin/python
```

这个优先级对 `.venv/bin` 里其他命令也有效。这里我们只装了 `requests`，激活环境也不会凭空多出一个 `ffmpeg`。

## uv 和 venv 的区别在哪儿？

要创建一个虚拟环境，下面两条命令任选一条。只看创建出来的环境，确实很难看出区别。

```bash
# 已经有 Python 3.12，用它自带的 venv 创建环境
python3.12 -m venv .venv

# 或者让 uv 选一个 Python 3.12 来创建环境
uv venv --python 3.12
```

打开 `.venv`，两边都有 `bin/python`、`pyvenv.cfg` 和 `site-packages`。启动后，Python 还是按刚才那套规则找包。

那为什么还要用 uv？看一下上面用 venv 跑项目的过程。敲第一条 `python3.12 -m venv` 之前，我得先有个 Python 3.12。环境建好了，我还得知道项目依赖哪些包、要装哪个版本，再交给 pip 去装。

**venv 解决了隔离的问题。至于拿哪个 Python 来建环境、往里装什么、怎么装，前后两头都得自己管。**

### 换台电脑，能不能进了项目直接 uv sync？

拿这个视频项目来说。在放着 `main.py` 的新项目目录里，第一次用 uv 管理它，只要执行两条命令。

```bash
uv init --bare --pin-python --python 3.12
uv add requests
```

[`uv init`](https://docs.astral.sh/uv/reference/cli/#uv-init) 加上 `--bare`，只生成最精简的项目配置。再加上 `--pin-python`，把指定的版本写进 `.python-version`。需要提交到 Git 的主要是这几个文件。

```text
video/
├── .python-version
├── pyproject.toml
├── uv.lock
└── main.py
```

`.python-version` 里写着 `3.12`。`pyproject.toml` 记录项目对 Python 的要求和直接依赖，简化后可以写成这样。

```toml
[project]
name = "video"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["requests"]
```

`>=3.12` 声明项目要求 Python 3.12 或更高版本，`.python-version` 则告诉 uv 这个项目选用 3.12。`requests` 自己还依赖 `urllib3`、`certifi` 等包。它们最终选了哪些版本，一并记在 `uv.lock` 里。至于 `.venv`，不用提交。

换台电脑，装好 uv，拉下代码，进入项目目录。

```bash
uv sync
```

哪怕这台机器还没装 Python，在平台支持、能联网且允许自动下载的情况下，这条命令连 Python 都可以一起装好。

```mermaid
flowchart TD
    A["uv sync"] --> B["项目指定 Python 3.12"]
    B --> C{"本机有合适的 Python 吗？"}
    C -->|"没有"| D["uv 安装 Python 3.12"]
    C -->|"有"| E["用它在项目下创建 .venv"]
    D --> E
    E --> F["核对 pyproject.toml 和 uv.lock"]
    F --> G["把当前平台所需的依赖<br/>同步到 .venv"]
    style D fill:#f9d976
    style G fill:#86d9ac
```

第一次同步完，再看磁盘上的目录。假设这次用的是 uv 自动安装的 Python，下面是 macOS 和 Linux 上常见的布局。

```text
~/.local/share/uv/python/
└── cpython-3.12.x-.../
    ├── bin/python3.12
    └── lib/python3.12/

video/
├── .python-version
├── pyproject.toml
├── uv.lock
├── main.py
└── .venv/
    ├── pyvenv.cfg
    ├── bin/python -> uv 管理的 Python 3.12
    └── lib/python3.12/site-packages/
        ├── requests/
        ├── urllib3/
        └── certifi/
```

**项目用的环境就在项目下面。** [uv 自动安装的基础 Python](https://docs.astral.sh/uv/concepts/python-versions/) 则放在用户目录里，具体位置可以用 [`uv python dir`](https://docs.astral.sh/uv/reference/storage/#python-versions) 查看。下一个项目也要用 Python 3.12，就可以接着用。

平时执行 [`uv sync`](https://docs.astral.sh/uv/concepts/projects/sync/)，如果项目声明变了，uv 还会按需更新锁文件。要是想保证拉下来的 `uv.lock` 一字不改，可以用 `uv sync --locked`，需要更新锁文件时它会报错。

我在 macOS 上试了一次，给 uv 指定一个空的 Python 安装目录，限制它只能用自己管理的 Python。这样它就找不到机器上原有的解释器了。执行 `uv sync`，uv 下载了 CPython 3.12.13，创建 `.venv`，装好 `requests` 和它依赖的另外四个包。

### uv run 会激活环境吗？

**`uv run` 不会在当前 Shell 里激活 `.venv`。** 它只给这次启动的命令和它的子进程设置项目环境。所以不用提前 `activate`，跑完也不用 `deactivate`。

回到开头的 Linux 例子。在同一个终端里，先执行 `uv run python main.py`。

```text
/work/video/.venv/bin/python
/work/video/.venv/lib/python3.12/site-packages/requests/__init__.py
None
```

和刚才直接执行 `.venv/bin/python main.py` 一样，Python 和 `requests` 都用项目里的。第一行有时会显示 `.venv/bin/python3`，指向的仍是同一个环境。第三行还是 `None`，因为这个项目只声明了 `requests`，`uv sync` 没有安装 FFmpeg。

**接着，什么都不切换，直接敲 `python main.py`。**

```text
/usr/local/bin/python
/usr/local/lib/python3.12/site-packages/requests/__init__.py
None
```

和文章开头一模一样。要是刚才执行的是 `source .venv/bin/activate`，这次敲 `python` 还会用项目里的解释器。

区别就在于改的是谁的 `PATH`。`source` 改的是当前 Shell 的 `PATH`。[`uv run`](https://docs.astral.sh/uv/concepts/projects/run/) 会检查并按需同步项目环境，然后把 `.venv/bin` 放到**即将启动的命令**的 `PATH` 前面。当前 Shell 的 `PATH` 一直没变。

## 三者最核心的区别

把同一个 `main.py` 的三行输出并排放在一起看。表里用各自的安装目录代替完整路径，Conda 那一行对应的是连 FFmpeg 也一起安装的例子。

| 怎么运行 | Python 入口在哪儿 | 用谁的 `site-packages` | 找到的 `ffmpeg` |
| --- | --- | --- | --- |
| 普通 `python main.py` | `/usr/local/bin` | `/usr/local` | `None` |
| `conda activate video` 后运行 | `video/bin` | Conda 的 `video` 环境 | `video/bin/ffmpeg` |
| `.venv/bin/python main.py` | `.venv/bin` | 项目的 `.venv` | `None` |
| `uv run python main.py` | `.venv/bin` | 项目的 `.venv` | `None` |

最后两行看起来完全一样。只看 Python 怎么找包，确实看不出 uv 比 venv 多做了什么。区别在于，**这套环境是谁准备好的？**

**要是 Python 从来没支持过虚拟环境呢？** Conda 照样能用。给每个项目装一套软件，Python 只是其中一个。

**要是两个项目用的压根儿就是同一个 Python 呢？** 这正是 venv 有意思的地方。Python 自己把基础安装和当前环境分开了，同一个解释器也能去不同的地方找包。

**要是我连 Python 都没装呢？** 这就是我觉得 uv 最省事的地方。拿到一个配好的 Python 项目，进目录 `uv sync` 一下，连解释器带依赖就都准备好了。下次再进来，项目的环境就在它自己的 `.venv` 里。我连当初给这个项目起了个什么环境名都不用记。
