# 通过MCP驱动Revit

## 步骤指南

### 1. 环境准备

安装以下软件或环境：

- 支持MCP服务的客户端，如Claude、Cline、Cherry等
- Revit 软件
- Node.js 18或更高版本

### 2. 构建MCP服务器

**克隆仓库**

```bash
git clone https://github.com/revit-mcp/revit-mcp.git
```

**进入项目文件夹**

```bash
cd ./revit-mcp
```

**安装依赖**

```bash
npm install
```

如果遇到"脚本执行已禁用"错误，首先启用脚本执行：

打开PowerShell并输入以下命令：

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

按回车后，出现提示时输入'Y'。然后返回终端尝试重新安装依赖。

**构建项目**

输入以下命令构建项目：

```bash
npm run build
```

成功完成后，当前目录将添加一个新的'build'文件夹。记下此文件夹路径，例如"C:\project\revit-mcp\build"，稍后将需要它。

**配置对话客户端**

**Claude**

点击：工具栏 -> 文件 -> 设置 -> 开发者 -> 编辑配置

![Claude设置](https://github.com/user-attachments/assets/6f758039-17f0-4a13-b1a1-2a45d6a6d415)

打开`claude_desktop_config.json`文件，并输入以下内容：

```json
{
    "mcpServers": {
        "revit-mcp": {
            "command": "node",
            "args": ["<构建文件的路径>\\build\\index.js"]
        }
    }
}
```

示例：

![Claude配置示例](https://github.com/user-attachments/assets/b4445bb8-bb0b-4f32-9e46-d3c9a12eec61)

保存并重启Claude客户端，然后检查运行状态：

![运行状态](https://github.com/user-attachments/assets/74d61480-f483-46c0-b43d-eb48cdb07edc)

**Cherry**

// 待添加

### 3. 编译Revit插件客户端

**克隆仓库**

```bash
git clone https://github.com/revit-mcp/revit-mcp-plugin.git
```

**添加引用并编译**

打开项目后，在文件资源管理器中添加`RevitAPI`和`RevitAPIUI`引用，然后编译项目。

**添加Revit插件注册文件**

打开路径`C:\ProgramData\Autodesk\Revit\Addins\<你的版本号>`

在此处创建一个后缀为`.addin`的文件，格式示例如下：

```xml
<?xml version="1.0" encoding="utf-8"?>
<RevitAddIns>
  <AddIn Type="Application">
    <n>revit-mcp</n>
    <Assembly>revit-mcp-plugin.dll</Assembly> 
    <FullClassName>revit_mcp_plugin.Core.Application</FullClassName>
    <ClientId>090A4C8C-61DC-426D-87DF-E4BAE0F80EC1</ClientId>
    <VendorId>revit-mcp</VendorId>
    <VendorDescription>https://github.com/revit-mcp/revit-mcp</VendorDescription>
  </AddIn>
</RevitAddIns>
```

`Assembly`应该指向编译后的`revit-mcp-plugin.dll`文件。

### 4. 对话操作

打开Revit -> 进入项目 -> 加载项 -> MCP服务开关

在对话客户端中，输入命令，例如：创建一面墙

## 添加自定义功能

### 1. 在MCP服务器中注册命令

// 待添加

### 2. 在Revit插件客户端中添加命令实现

// 待添加 