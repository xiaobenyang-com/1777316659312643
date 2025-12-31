# RFC文档服务 

一个用于从ietf.org网站获取、解析和阅读RFC文档的MCP服务器，提供程序化交互工具。
An MCP server for obtaining, parsing and reading RFC documents from the ietf.org website, providing programmatic interactive tools.## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| get_rfc | Fetch an RFC document by its number |
| search_rfcs | Search for RFCs by keyword |
| get_rfc_section | Get a specific section from an RFC |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777316659312643](https://mcp.xiaobenyang.com/inspector/1777316659312643)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777316659312643](https://mcp.xiaobenyang.com/inspector/1777316659312643)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "RFC文档服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777316659312643/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "RFC文档服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777316659312643/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "RFC文档服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777316659312643",
          },
          "transport": "stdio"
        }
      }
}

```
