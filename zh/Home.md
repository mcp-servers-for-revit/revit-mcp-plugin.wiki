# Revit-MCP Wiki

欢迎来到Revit-MCP项目Wiki！

## 项目介绍

Revit-MCP是一个基于Autodesk Revit软件实现MCP协议的框架，允许兼容MCP协议的AI对话客户端驱动Revit进行操作。通过这个框架，您可以使用自然语言与AI交互来控制Revit进行建模和其他操作。

## 项目组成

该项目由三个主要部分组成：

1. **[revit-mcp](https://github.com/revit-mcp/revit-mcp)**: 与AI对话客户端连接的部分。负责向AI对话客户端提供可执行的函数，并与Revit进行通信。
2. **[revit-mcp-plugin](https://github.com/revit-mcp/revit-mcp-plugin)**: 这是一个Revit插件，用于接收AI命令、加载命令集并执行特定功能。
3. **[revit-mcp-commandset](https://github.com/revit-mcp/revit-mcp-commandset)**: 命令集是基于Revit外部事件包装的实际可执行命令。开发者可以向命令集添加功能或自定义自己的工作集。

## 文档目录

- [通过MCP驱动Revit](Driving-Revit-through-MCP.md) - 详细的安装和使用说明
- [自定义命令开发](Custom-Command-Development.md) - 如何开发自定义命令（待添加）
- [常见问题解答](FAQ.md) - 常见问题及解决方案（待添加）

## 语言

- [English Version](../Home.md) - 英文文档

## 联系我们

您可以通过以下方式联系我们：

- GitHub: [revit-mcp组织](https://github.com/revit-mcp)
- Discord: [链接待添加]
- QQ群: [群号待添加]

我们期待与您一起构建这个项目！ 