# Millis AI Voice Agent MCP Server

A [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that gives Millis AI voice agents the right prompt for each incoming call, and lets them check doctors' availability and book appointments.

Each agent is linked to a phone number. When a call comes in, the server looks up that number and returns the matching prompt.

## Tech stack

Node.js, MCP SDK, MongoDB, Express

## What's inside

| File | Purpose |
| --- | --- |
| `agent-server.js` | MCP server (stdio) with 11 tools |
| `millis-api-bridge.js` | HTTP bridge for services that can't speak MCP |
| `agent-database.js` | MongoDB connection and agent queries |

## Tools

**Agents**

| Tool | What it does |
| --- | --- |
| `create_agent` | Create or update an agent and its phone number |
| `get_agent_by_phone` | Get the agent for a phone number |
| `list_agents` | List agents, with pagination |
| `delete_agent` | Delete an agent |
| `toggle_agent_status` | Turn an agent on or off |

**Appointments** (these need the separate appointment backend set in `API_BASE_URL`)

| Tool | What it does |
| --- | --- |
| `get_prompt_by_phone` | Get a clinic's prompt from its phone number |
| `get_doctors` | List a clinic's doctors |
| `check_doctor_availability` | Find free slots by date, doctor or specialization |
| `book_appointment` | Book a slot |
| `cancel_appointment` | Cancel a booking |
| `find_patient_appointments` | Find a patient's bookings by phone number |

## Setup

You need Node.js 18 or later and a MongoDB database.

```bash
git clone https://github.com/Ansh191124/MCP_server.git
cd MCP_server
npm install
cp .env.example .env    # then add your own values
npm start               # MCP server
npm run bridge          # HTTP bridge, on port 3001 by default
```

Set `API_BASE_URL` in `.env`: the server and the bridge have different defaults.

## Use it with Claude Desktop

Add this to `claude_desktop_config.json`, using your own values, then restart Claude Desktop:

```json
{
  "mcpServers": {
    "millis-agents": {
      "command": "node",
      "args": ["/full/path/to/MCP_server/agent-server.js"],
      "env": {
        "MONGODB_URI": "mongodb://localhost:27017/millis_agents",
        "DB_NAME": "millis_agents",
        "API_BASE_URL": "http://localhost:4000"
      }
    }
  }
}
```

Phone numbers should use the international format, such as `+12025551234`.

## License

MIT
