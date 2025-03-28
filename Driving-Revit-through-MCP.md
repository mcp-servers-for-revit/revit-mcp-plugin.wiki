# Driving Revit through MCP

## Step-by-Step Connection to Revit

### 1. Environment Preparation

Install the following software or environments:

- An MCP service-supported client, such as Claude, Cline, Cherry, etc.
- Revit
- Node.js 18 or above

### 2. Building the MCP Server

**Clone the repository**

```
git clone https://github.com/revit-mcp/revit-mcp.git
```

**Navigate to the project folder**

```
cd ./revit-mcp
```

**Install dependencies**

```
npm install
```

If you encounter a "Script execution is disabled" error, first enable script execution:

Open PowerShell and enter the following command:

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

After pressing Enter, type 'Y' when prompted. Then return to the terminal and try reinstalling the dependencies.

**Build the project**

Enter the following command to build the project:

```
npm run build
```

Upon successful completion, a new 'build' folder will be added to the current directory. Note this folder path, for example "C:\project\revit-mcp\build", as you will need it later.

**Configure the dialog client**

**Claude**

Click: Toolbar -> File -> Settings -> Developer -> Edit Config

![image-20250328213159032](https://github.com/user-attachments/assets/6f758039-17f0-4a13-b1a1-2a45d6a6d415)

Open the `claude_desktop_config.json` file, and enter the following content:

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

Example:

![image-20250328212909366](https://github.com/user-attachments/assets/b4445bb8-bb0b-4f32-9e46-d3c9a12eec61)

Save and restart the Claude client, then check the running status:

![image-20250328213127096](https://github.com/user-attachments/assets/74d61480-f483-46c0-b43d-eb48cdb07edc)

**Cherry**

// to do

### 3. Compiling the Revit Plugin Client

**Clone the repository**

```
git clone https://github.com/revit-mcp/revit-mcp-plugin.git
```

**Add references and compile**

After opening the project, add the `RevitAPI` and `RevitAPIUI` references in the file explorer, then compile the project.

**Add Revit plugin registration file**

Open the path `C:\ProgramData\Autodesk\Revit\Addins\<your version>`

Create a file with the `.addin` suffix here, with the following format example:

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

The `Assembly` should point to the compiled `revit-mcp-plugin.dll` file.

### 4. Dialogue

Open Revit -> Enter project -> Add-ins -> MCP service switch

In the dialogue client, enter a command, for example: Create a wall

## Adding Custom Functionality

### 1. Register commands in the MCP server

// to do

### 2. Add command implementation in the Revit plugin client

// to do