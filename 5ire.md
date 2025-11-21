[5ire](https://5ire.app/) is an MCP Client that's LLM agnostic and very simple to setup.

## Install the 5ire MCP Client
Follow the installation instructions for your Operating System from [https://5ire.app/](https://5ire.app/).

## Configure your LLM
Navigate to `Workspace` -> `Providers` and configure API credentials for your preferred LLM.

## Install the LOLBAS-MCP Server
- Follow the [Quickstart Guide](https://github.com/malwaredetective/LOLBAS-MCP?tab=readme-ov-file#quickstart-guide) documented within projects README to download the `lolbas-mcp-server.py` and install the necessary dependencies.
- Within 5ire, navigate to `Tools` and select `+ Local` to configure a new local server.
   - **Tool Key**: lolbas-mcp
   - **Description**: A Model Context Protocol (MCP) server that interacts with the LOLBAS Project API: https://lolbas-project.github.io/.
   - **Approval Policy**: Select whichever `Never` or `Always` depending on whether or not you would like the 5ire MCP Client to prompt for approval before using a tool from the LOLBAS MCP server.
   - **Command**: `C:\Users\malwaredetective\source\repos\LOLBAS-MCP\venv\Scripts\python.exe C:\Users\malwaredetective\source\repos\LOLBAS-MCP\lolbas-mcp-server.py`

> Note: When executing the MCP server from within a Python Virtual Environment, the startup command may differ depending on your Operating System!

## Example Screenshots
A screenshot with the lolbas-mcp server enabled:

<img width="797" height="182" alt="image" src="https://github.com/user-attachments/assets/b66ea56b-a084-49c3-b8a0-1efe70c9949c" />

A screenshot of the MCP tools available from the lolbas-mcp server:

<img width="592" height="328" alt="image" src="https://github.com/user-attachments/assets/d17d610d-f9a5-4391-a3c0-45bd2c4ff66c" />

