基于 Python embedded 打包 nanobot-ai

[nanobot-ai](https://github.com/HKUDS/nanobot) 简介：

> nanobot 是一个通用 AI Agent 运行时。它可以读取你的工作区、编辑文件、执行命令、调用工具和 API，并通过终端或聊天应用与你对话。

本项目用 github 的 actions 打包一份基于 embedded Python 的程序。

版权归各自所有者。


# 使用方法

文件夹有1个子文件夹和3个 bat 文件。

- nanobot-ai 是 python embed 及安装的 package
- setup.bat 对应 onboard 命令
- start-gateway.bat 对应 gateway 命令
- start-shell.bat 对应打开命令行窗口。会自动把 nanobot-ai 目录加入环境变量 `PATH`。

# 构建说明
- Python embedded 版本：3.13
- 修改 python313._pth 使能 import site
- 安装 get-pip
- 再使用 pip install nanobot-ai
- 全部删除 __pycache__ 文件夹
- 增加3个 bat 脚本:
  - 执行命令 `%CURRENT_DIR%/python.exe -m nanobot onboard`
  - 执行命令 `%CURRENT_DIR%/python.exe -m nanobot gateway`
  - 打开命令行窗口，并执行 `set Path=%CURRENT_DIR%;%Path%`
  - 上述的 CURRENT_DIR 需要替换为当前文件夹
- 打包全部文件
