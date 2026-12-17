# FileSystem

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-MFC-6E4EA8)
![IDE](https://img.shields.io/badge/IDE-Visual%20Studio%202022-5C2D91?logo=visualstudio&logoColor=white)

**FileSystem** 是一个使用 **C++ / MFC** 编写的 Windows 桌面文件管理小工具，交互方式参考 Windows 资源管理器：左侧以树形结构浏览磁盘目录，右侧查看当前目录下的内容，并支持按文件类型筛选、切换列表视图与重命名。

## 功能特性

- **磁盘目录树**：启动时自动枚举本机所有逻辑驱动器，并展示每个驱动器下的一级文件夹；目录节点使用系统图标。
- **目录内容浏览**：单击目录后，右侧列表默认以“详细信息”视图展示当前目录下的文件与文件夹，包含“文件名”和“文件类型”两列。
- **多种列表视图**：右键单击列表项，可在“大图标”“小图标”“详细信息”三种视图之间切换。
- **按类型筛选**：选中 `.doc`、`.xls` 或 `.jpg`，点击“查询”即可筛选出当前目录下对应扩展名的文件（不区分大小写）。
- **文件重命名**：单击选中列表项，在下方编辑框修改名称，点击“重命名”完成修改；失败时会弹出提示。

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 开发语言 | C++ |
| 界面框架 | MFC 对话框应用（`CDialogEx`） |
| 系统接口 | Windows API：`GetLogicalDrives`、`FindFirstFile` / `FindNextFile`、`SHGetFileInfo`、`MoveFile` 等 |
| 开发环境 | Visual Studio 2022，MSVC v143 平台工具集，Windows SDK 10.0 |
| 目标平台 | Windows 桌面（Win32 / x64） |

## 项目结构

```text
FileSystem/
├─ FileSystem.sln            # Visual Studio 解决方案
├─ FileSystem.vcxproj        # 项目与编译配置（Debug / Release × Win32 / x64）
├─ FileSystem.cpp / .h       # 应用程序类 CFileSystemApp：初始化与启动
├─ FileSystemDlg.cpp / .h    # 主对话框 CFileSystemDlg：界面交互与文件操作
├─ FileSystem.rc             # 对话框、右键菜单等界面资源
├─ resource.h                # 资源 ID 定义
├─ framework.h / targetver.h # 框架与目标平台头文件
├─ pch.h / pch.cpp           # 预编译头
└─ res/                      # 程序图标等资源文件
```

## 环境要求

- **操作系统**：Windows 10 或更高版本
- **开发工具**：[Visual Studio 2022](https://visualstudio.microsoft.com/) 或更新版本
  - 安装“使用 C++ 的桌面开发”工作负载
  - 安装 MFC 组件（如“适用于最新 v143 生成工具的 C++ MFC”）
  - 项目使用 **v143** 平台工具集和 Windows 10 SDK
- 本项目不依赖任何第三方库，无需额外配置

## 快速开始

1. 克隆仓库：

   ```bash
   git clone https://github.com/Completist29/FileSystem.git
   ```

2. 使用 Visual Studio 打开 [FileSystem.sln](FileSystem.sln)。
3. 选择配置（推荐 `Release` | `x64`），按 `Ctrl+Shift+B` 生成解决方案。
4. 按 `F5`（调试运行）或 `Ctrl+F5`（开始执行不调试）运行程序。

生成成功后，`Release | x64` 配置的可执行文件位于 `x64\Release\FileSystem.exe`。

### 命令行构建（可选）

在 Visual Studio 的 Developer Command Prompt 或 Developer PowerShell 中执行：

```powershell
msbuild FileSystem.sln /p:Configuration=Release /p:Platform=x64
```

## 使用说明

1. **浏览目录**：在左侧“磁盘目录”中展开驱动器并单击文件夹，右侧“文件列表”会显示该目录下的内容。
2. **筛选文件**：选中 `.doc`、`.xls` 或 `.jpg` 单选按钮，再点击“查询”，列表将只显示当前目录下对应扩展名的文件。
3. **重命名**：在右侧列表中单击选中一项，其名称会填入下方编辑框；修改后点击“重命名”。
4. **切换视图**：在右侧列表项上点击右键，在菜单中依次选择“大图标”“小图标”或“详细信息”。

## 说明与限制

- 目录树只展示驱动器及每个驱动器下的一级文件夹；类型筛选只作用于当前目录，不会递归子目录。
- 类型筛选只识别 `.doc`、`.xls`、`.jpg` 三种旧版扩展名，不支持 `.docx`、`.xlsx`、`.jpeg` 等。
- 重命名通过 `MoveFile` 实现，只能在当前目录内改名；遇到重名、非法名称等情况时会提示“重命名失败”。
- “大图标 / 小图标”视图目前只切换了列表显示样式，尚未加载具体文件的图标。
- `Release | x64` 配置静态链接 MFC，其余配置动态链接 MFC；分发时请留意目标机器的运行库环境。
- 本项目为 MFC 学习与演示性质，暂未包含自动化测试。

## 贡献

欢迎提交 Issue 反馈问题或提出改进建议，也欢迎 Fork 本仓库后发起 Pull Request 参与改进。

## 许可证

本仓库暂未附带开源许可证（LICENSE）。如需使用、修改或分发本项目代码，请先联系作者确认授权。
