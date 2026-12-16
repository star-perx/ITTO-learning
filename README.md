# ITTO 学习资料

本仓库用于整理和保存信息系统项目管理师相关学习资料，方便查阅、同步和版本管理。当前内容以《信息系统项目管理师教程（第 4 版）》为主。

## 资料内容

| 文件 | 说明 |
| --- | --- |
| `教材 信息系统项目管理师教程（第4版）(可搜索版).pdf` | 可搜索版 PDF 教材，约 495 MB，使用 Git LFS 管理 |
| `20260901-112606.jpg` | 配套图片资料 |

## 为什么使用 Git LFS

GitHub 对普通 Git 仓库中的单个文件有 100 MB 的大小限制。本仓库的 PDF 教材超过该限制，因此使用 **Git Large File Storage（Git LFS）** 管理。

Git LFS 会在 Git 仓库中保存轻量级的指针文件，并将实际的大文件内容存储在独立的 LFS 存储空间中。这样既能保留正常的版本管理流程，也能避免大文件直接进入普通 Git 对象库。

本仓库的 `.gitattributes` 已配置为自动跟踪所有 PDF 文件：

```gitattributes
*.pdf filter=lfs diff=lfs merge=lfs -text
```

## 克隆并获取完整资料

### 1. 安装 Git LFS

请先安装 [Git LFS](https://git-lfs.github.com/)，然后执行一次初始化：

```bash
git lfs install
```

如果没有安装 Git LFS，克隆后得到的 PDF 可能只是指针文件，而不是完整教材。

### 2. 克隆仓库

```bash
git clone https://github.com/star-perx/ITTO-learning.git
cd ITTO-learning
```

安装并启用 Git LFS 后，克隆过程通常会自动下载 LFS 文件。如需手动确认或补齐大文件，可执行：

```bash
git lfs pull
```

### 3. 检查 LFS 文件

```bash
git lfs ls-files
```

输出中应包含本仓库的 PDF 教材。

## 新增或更新资料

仓库已经配置 PDF 跟踪规则，新增 PDF 时正常执行 Git 操作即可：

```bash
git add .
git commit -m "更新学习资料"
git push
```

提交前可以通过以下命令确认 PDF 已由 Git LFS 管理：

```bash
git lfs ls-files
```

## 注意事项

- Git LFS 的存储空间和下载流量受 GitHub 账户配额限制。
- 文件较大，克隆或下载前请留意网络流量和可用磁盘空间。
- 本仓库为公开仓库，新增资料前请确认其中不含隐私信息或不宜公开的内容。
- 资料版权归原作者或相关权利人所有，请确保资料的存储、使用和分享符合相应版权要求。
