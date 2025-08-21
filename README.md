# Anypoint Platform API - MCP Server

This project implements a Model Context Protocol (MCP) server for interacting with Anypoint Platform APIs. It provides tools for creating projects, publishing projects, and creating specification files in Design Center.

## MCP Server Endpoint

The MCP server is accessible at: `http://localhost:8081/mcp`

## Available Tools

### 1. createProject

Creates a new project in Anypoint Platform Design Center.

**Parameters:**
```json
{
  "name": "Test-MCP",
  "description": "Project Description",
  "classifier": "raml"
}
```

### 2. publishProject

Publishes a project to Exchange.

**Parameters:**
```json
{
  "name": "salesforce SAPI",
  "apiVersion": "0.1",
  "version": "1.0.1",
  "main": "salesforce-sapi.raml",
  "assetId": "salesforce-sapi",
  "groupId": "5ab94143-989d-4c0f-9dfc-2e58b1a0d77a",
  "classifier": "raml",
  "projectId": "your-project-id"
}
```

### 3. createSpec

Creates specification files in a project.

**Parameters:**
```json
[
  {
    "path": "/folder/text.txt",
    "content": "Content of the file"
  },
  {
    "path": "/folder/text2.txt",
    "content": "Content of the file2"
  }
]
```

## MCP Request Format

To call a tool, send a POST request to the MCP server endpoint with the following JSON format:

```json
{
  "tool": "toolName",
  "parameters": { ... }
}
```

For example, to create a project:

```json
{
  "tool": "createProject",
  "parameters": {
    "name": "Test-MCP",
    "description": "Project Description",
    "classifier": "raml"
  }
}
```

## MCP Response Format

The MCP server responds with the following format:

```json
{
  "content": { ... },
  "content_type": "text/plain"
}
```

The `content` field contains the actual response data from the operation.

## Configuration

The application uses the following configuration properties:

- `http.host`: The host to bind the HTTP listener (default: "0.0.0.0")
- `http.port`: The port to bind the HTTP listener (default: "8081")
- `anypoint.platform.*`: Various Anypoint Platform configuration properties

These properties can be configured in the `src/main/resources/properties/config.yaml` file.

## Secure Properties

Sensitive information such as client IDs, client secrets, and organization IDs are stored in the secure properties file `src/main/resources/properties/secure-config.yaml`.
