## 一步步连接到Revit

### 1. 环境准备

安装以下软件或环境

- 支持mcp服务的客户端，例如claude，cline，cherry等
- Revit
  - nodejs 18或以上

### 2. 构建mcp server服务器

**克隆仓库**

```
git clone https://github.com/revit-mcp/revit-mcp.git
```

**进入项目文件夹**

```
cd ./revit-mcp
```

**安装依赖**

```
npm install
```

如果出现"禁止运行脚本"的错误，则先开启允许脚本运行

打开PowerShell，输入以下命令

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

回车后，根据提示输入Y。然后回到终端重新尝试安装依赖。

**构建项目**

输入以下命令构件项目

```
npm run build
```

成功后，将在当前目录新增一个build文件夹，记录此文件夹路径，例如"C:\project\revit-mcp\build"，稍后会用到

**配置对话客户端**

**cladue**

点击：工具栏->File->Settings->Developer->Edit Config

![image-20250328213159032](https://github.com/user-attachments/assets/6f758039-17f0-4a13-b1a1-2a45d6a6d415)

打开`claude_desktop_config.json`文件，填入以下内容

```json
{
    "mcpServers": {
        "revit-mcp": {
            "command": "node",
            "args": ["<path to the built file>\\build\\index.js"]
        }
    }
}
```

示例

![image-20250328212909366](https://github.com/user-attachments/assets/b4445bb8-bb0b-4f32-9e46-d3c9a12eec61)

保存后重启claude客户端，检查运行状态

![image-20250328213127096](https://github.com/user-attachments/assets/74d61480-f483-46c0-b43d-eb48cdb07edc)

**cherry**

// to do

### 3. 编译Revit插件客户端

**克隆仓库**

```
git clone https://github.com/revit-mcp/revit-mcp-plugin.git
```

**添加引用和编译**

打开项目后，在资源管理器中添加`RevitAPI`和`RevitAPIUI`引用，然后编译项目

**添加Revit插件注册文件**

打开路径`C:\ProgramData\Autodesk\Revit\Addins\<你的版本>`

在这里创建一个`.addin`后缀的文件，格式示例

```xml
<?xml version="1.0" encoding="utf-8"?>
<RevitAddIns>
  <AddIn Type="Application">
    <Name>revit-mcp</Name>
    <Assembly>revit-mcp-plugin.dll</Assembly> 
    <FullClassName>revit_mcp_plugin.Core.Application</FullClassName>
    <ClientId>090A4C8C-61DC-426D-87DF-E4BAE0F80EC1</ClientId>
    <VendorId>revit-mcp</VendorId>
    <VendorDescription>https://github.com/revit-mcp/revit-mcp</VendorDescription>
  </AddIn>
</RevitAddIns>
```

其中，`Assembly`要指向编译出来的`revit-mcp-plugin.dll`文件

### 4. 对话

打开Revit->进入项目->附加模块->mcp服务开关

在对话客户端输入一个命令，例如：创建一堵墙

## 增加自定义功能

### 1. 在mcp server中注册命令

// to do

### 2. 在Revit插件客户端中添加命令实现

// to do