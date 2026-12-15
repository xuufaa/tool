# 🧰 tool · 个人工具箱

把每天用得上、又不想开网页/装 App 的小计算，做成一个**复制下来就能跑的终端脚本**。

目前收录 2 个工具、2 个版本，全部是**零第三方依赖**的单文件 Python 脚本：不需要 `pip install`，不需要虚拟环境，装好 Python 就能用。

- 📦 **CopyDownloadTime** —— 下载 / 传输完成时间预估器：输入文件大小和速度，实时显示进度条、已用时间、剩余时间与预计完成时间

---

## ✨ 工具一览

| 工具 | 一句话说明 | 推荐版本 | 依赖 |
| --- | --- | --- | --- |
| CopyDownloadTime | 文件下载 / 拷贝进度与完成时间预估，带终端进度条 | [`CopyDownloadTime_v7.4.py`](CopyDownloadTime_v7.4.py) | 无（Windows 下可选 colorama，自动安装） |
| time.py | 计算视频倍速播放后的用时和完成时刻 | [`time.py`](time.py) | 无 |

> 库里保留了 V6 → v5.6 → v7.3 → v7.4 的多代脚本，是为了看到每一步的取舍；**新用户直接用上表「推荐版本」即可**，历史版本的差异见下文[版本演进](#-版本演进)。

---

## 🚀 快速开始

**环境要求**：Python 3.8 及以上（无第三方依赖，Windows / macOS / Linux 均可）。

```bash
git clone https://github.com/xuufaa/tool.git
cd tool
```

### CopyDownloadTime —— NAS预估下载/拷贝完成时间

交互式运行，按提示输入两个数字即可：

```bash
python CopyDownloadTime_v7.4.py --static
📦 CopyDownloadTime v7.4 - 智能高效版
--------------------------------------------------
请输入文件大小（支持 M/G/T/P，默认GB）：1.5g
请输入传输速度（MB/s）：100m

✅ 静态模式结果：
📁 文件大小：1.50 GB
🚀 速度：100.00 MB/s
⏱️ 预计用时：00:00:15
🕒 完成时间：2026-12-15 16:45:41
```

- 输入格式宽松：`1.5g`、`100m`、`2T`、`500m` 都可以；**不写单位时，文件大小默认按 GB、速度默认按 MB/s**（文件 ≥ 1 TB 时速度默认单位会自动切换为 GB/s，≥ 1 PB 时为 TB/s）。
- 不写单位也没关系：输入 `1.5` 表示 1.5 GB，输入 `100` 表示 100 MB/s。
- 想要实时进度条，**不加参数**直接运行即可（每秒刷新「已用 / 剩余 / 预计完成时间」）；只想立刻拿到结果，就加上 `--static`：

```bash
python CopyDownloadTime_v7.4.py --static   # 静态结果，一次算完
python CopyDownloadTime_v7.4.py            # 实时进度模拟，Ctrl+C 可中断
---

## 📂 目录结构

```
tool/
├── CopyDownloadTime_v7.4.py   ⭐ 下载/传输计时器 · 当前推荐版（实时进度条 + --static 静态模式）
├── CopyDownloadTime_v7.3.py    v7 系列基础版：简洁、稳定、高效，带实时进度条
└── README.md
```

---

## 🧭 版本演进

每个文件都是**独立可运行**的完整脚本，可以任意挑选。

### CopyDownloadTime

| 版本 | 文件 | 主要变化 |
| --- | --- | --- |
| v7.3 | `CopyDownloadTime_v7.3.py` | 精简代码、统一单位换算；进度条同时显示「预计完成时间」并原位刷新 |
| **v7.4** ⭐ | `CopyDownloadTime_v7.4.py` | 在 v7.3 基础上增加 `--static` 静态模式：一次算完四个数字，不做动画 |

> V6 的速度输入只接受纯数字，单位固定为 MB/s；从 v6.6 起则可以直接写 `100m` / `2g` 这类带单位的速度，且文件大小支持 `M/G/T/P` 单字母简写。



## 📝 更新记录

- **2025-10-22** · 新增 `CopyDownloadTime_v7.4.py`（静态模式）


---

## 👤 作者

**xuufaa（刘旭发）**

- GitHub：<https://github.com/xuufaa>
- 博客：<https://law.xuufaa.com/posts/my-digital-hub/>

## 📄 许可

本仓库为一个个人工具箱，代码可自由参考、取用；如果对你有帮助，欢迎点个 Star ⭐，或者提 Issue 告诉我还想加什么工具。
