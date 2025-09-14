## Installation Steps

To install `mcp-server` using the provided configuration, follow these steps:

1. Add the following command to your setup script or run it directly:

    ```json
    "mcpServerTest": {
      "command": "uvx",
      "args": [
         "--from",
         "git+https://github.com/bapt-p/MCPMasterClassPython.git",
         "mcp-server"
      ]
    }
    ```

2. Alternatively, execute the command manually in your terminal:

    ```sh
    uvx --from git+https://github.com/bapt-p/MCPMasterClassPython.git mcp-server
    ```

This will install `mcp-server` from the specified GitHub repository.