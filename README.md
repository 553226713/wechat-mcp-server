# WeChat MCP Server

A Model Context Protocol (MCP) server for WeChat automation and AI agent integration.

## Features

- Send text messages to contacts and groups
- Receive and process incoming messages
- Group management (create, invite, kick)
- File/image sharing support
- Webhook integration for real-time events

## Installation

```bash
npm install wechat-mcp-server
```

## Usage

```javascript
import { WeChatMCPServer } from 'wechat-mcp-server';

const server = new WeChatMCPServer({
  token: process.env.WECHAT_TOKEN,
});

server.start();
```

## MCP Tools

- `send_message` - Send a message to a contact or group
- `get_contacts` - List all contacts
- `get_groups` - List all groups
- `create_group` - Create a new group
- `invite_member` - Invite members to a group

## License

MIT
