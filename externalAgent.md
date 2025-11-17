# GCS (Generic Control System) MCP Client Documentation

## Overview
This document provides API documentation for the GCS (Generic Control System) MCP Client, which enables GCS to connect to and interact with external MCP (Model Context Protocol) servers. The client implements the standard MCP protocol for tool discovery and execution, allowing GCS to access tools provided by external MCP servers.

External Agents are simply MCP Servers in this system.

For more information about the Model Context Protocol, see the official [MCP specification](https://modelcontextprotocol.org/).

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [MCP Client API Methods](#mcp-client-api-methods)
3. [Configuration](#configuration)
4. [Connecting to External MCP Servers](#connecting-to-external-mcp-servers)
5. [Tool Discovery and Execution](#tool-discovery-and-execution)
6. [Client Management](#client-management)
7. [Security](#security)

## Architecture Overview

The GCS MCP Client implements the standard Model Context Protocol (MCP) for connecting to external servers:

- **GCS Kernel**: The core orchestration engine that manages all system components
- **MCPClientManager**: Manages multiple connections to external MCP servers
- **MCPClient**: Individual client instances that connect to specific MCP servers
- **MCPConnection**: Handles the underlying streamable HTTP connections
- **ToolExecutionManager**: Coordinates tool execution between local and remote tools
- **Registry**: Maintains a registry of all available tools from local and remote sources

## MCP Client API Methods

The GCS MCP Client implements standard MCP methods for interacting with external servers:

### List Tools
- `list_tools()`
- Discovers all tools available on the connected MCP server

Example usage:
```python
tools = await client.list_tools()
```

Example response:
```json
{
  "tools": [
    {
      "name": "file_read",
      "description": "Read content from a file",
      "parameter_schema": {
        "type": "object",
        "properties": {
          "path": {
            "type": "string",
            "description": "Path to the file to read"
          }
        },
        "required": ["path"]
      }
    }
  ]
}
```

### Call Tool
- `call_tool(tool_name, arguments)`
- Executes a specific tool on the connected MCP server with provided arguments

Example usage:
```python
result = await client.call_tool("file_read", {"path": "/path/to/file.txt"})
```

Request format:
```json
{
  "name": "file_read",
  "arguments": {
    "path": "/path/to/file.txt"
  }
}
```

Response format:
```json
{
  "content": [
    {
      "type": "text",
      "text": "File content here"
    }
  ],
  "isError": false
}
```

### List Prompts
- `list_prompts()`
- Discovers all available prompts on the connected MCP server

Example usage:
```python
prompts = await client.list_prompts()
```

### Get Prompt
- `get_prompt(prompt_name, arguments)`
- Retrieves a specific prompt from the connected MCP server

Example usage:
```python
prompt_content = await client.get_prompt("example_prompt", {"param": "value"})
```

### Submit Tool Execution (Legacy)
- `submit_tool_execution(tool_name, params)`
- Legacy method for submitting tool execution (maintains backward compatibility)

### Get Execution Result (Legacy)
- `get_execution_result(execution_id)`
- Legacy method for getting execution results (maintains backward compatibility, though direct polling is not typically supported in MCP)

## Configuration

### MCPConfig Model
The system uses an MCPConfig model with the following configuration options:

- `server_url`: URL for the MCP server
- `client_id`: Client identifier for authentication (optional)
- `client_secret`: Client secret for authentication (optional, auto-generated if not provided)
- `connection_timeout`: Connection timeout in seconds (default: 30)
- `request_timeout`: Request timeout in seconds (default: 60)
- `runtime_data_directory`: Directory to store runtime data including MCP server registry (default: "./runtime_data")
- `server_registry_filename`: Filename for the MCP server registry file (default: "mcp_servers.json")

## Connecting to External MCP Servers

### Initialize MCP Client Manager
The MCPClientManager handles connections to multiple external MCP servers:

```python
from gcs_kernel.mcp.client_manager import MCPClientManager
from gcs_kernel.models import MCPConfig

config = MCPConfig(server_url="http://localhost:8000")
client_manager = MCPClientManager(config)
await client_manager.initialize()
```

### Connect to an External Server
Connect to an external MCP server to access its tools:

```python
success = await client_manager.connect_to_server(
    server_url="http://external-mcp-server:8000",
    server_name="ExternalToolServer",
    description="MCP server providing specialized tools"
)
```

### Get Client for Server
Retrieve a specific client for direct communication with an external server:

```python
# Get server ID by hashing the URL
import hashlib
server_id = hashlib.md5("http://external-mcp-server:8000".encode()).hexdigest()

client = client_manager.get_client(server_id)
if client:
    # Use the client to communicate directly
    tools = await client.list_tools()
```

### List Known Servers
Get information about all connected or previously registered MCP servers:

```python
# Get basic server IDs
server_ids = await client_manager.list_known_servers()

# Get detailed server information
server_details = await client_manager.list_known_servers_detailed()

# Get standardized server list
server_list = await client_manager.list_mcp_servers()
```

### Disconnect from Server
Disconnect from a specific MCP server:

```python
success = await client_manager.disconnect_from_server(server_id)
```

## Tool Discovery and Execution

### Auto-Discovery Process
When connecting to an external MCP server, the system automatically:
1. Establishes a connection using Streamable HTTP protocol
2. Lists available tools from the server
3. Registers discovered tools in the kernel's registry
4. Makes them available for execution

### Execute Remote Tools
Execute tools from external MCP servers transparently:

```python
# Execute a tool from an external server (handled by ToolExecutionManager)
result = await kernel.tool_execution_manager.execute_tool_for_mcp_client(
    tool_name="external_tool_name",
    params={"param1": "value1"}
)
```

### Find Client for Specific Tool
Identify which connected server provides a specific tool:

```python
client = await client_manager.get_client_for_tool("tool_name")
if client:
    result = await client.call_tool("tool_name", params)
```

### Tool Integration
Tools discovered from external MCP servers are integrated into the kernel's registry and can be accessed alongside local tools. The system handles routing tool calls to the appropriate client automatically.

## Client Management

### Connection Management
The MCPClientManager handles the full lifecycle of MCP server connections:

- Connection establishment using streamable HTTP with proper session management
- Connection monitoring with automatic reconnection for previously registered servers
- Connection cleanup and graceful shutdown procedures
- Server registry maintenance to track connection status

### Notification Handlers
Register handlers for different types of server notifications:

```python
def on_tool_added(server_id: str, tool_data: dict):
    print(f"New tool registered from server {server_id}: {tool_data.get('tool_name')}")

client_manager.register_notification_handler("tool_added", on_tool_added)
```

Available notification types:
- `tool_added`: When a tool becomes available on a connected server (automatically handled by ToolDiscoveryService)
- `tool_removed`: When a tool is no longer available on a connected server
- `tool_updated`: When a tool definition is updated on a connected server
- `server_status_change`: When connection status changes for a registered server

### Registry Management
The system maintains a persistent registry of known MCP servers:
- Stores server metadata including URL, name, description, and capabilities
- Tracks connection status and last connection time
- Enables automatic reconnection to previously registered servers on startup

## Security

### Session Management
- Each MCP server connection has its own dedicated session
- Sessions are established as async context managers for proper resource disposal
- Connection failures are handled gracefully with appropriate logging
- Sessions are terminated properly during system shutdown