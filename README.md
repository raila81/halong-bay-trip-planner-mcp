# Halong Bay Cruise Planner MCP server

Read-only MCP server from halongbaycruise.info, an independent guide to Halong Bay cruises. It compares Halong, Lan Ha, Bai Tu Long and Cat Ba, adds up the official sightseeing fees for a group, plans a month from 35 years of weather records and explains storm-related cruise stops.

- **Website:** [halongbaycruise.info](https://halongbaycruise.info)
- **Documentation:** [halongbaycruise.info/ai-assistants](https://halongbaycruise.info/ai-assistants/)
- **Endpoint:** `https://halongbaycruise.info/mcp?src=mcp` (MCP Streamable HTTP, public, no authentication, no API key)

## Tools

- `compare_bays`: Returns per bay the departure ports, the official routes with their stops (caves such as Sung Sot or Thien Cung, Ti Top Island, fishing villages), the overnight...
- `plan_month`: Returns a verdict (good, fair or risky), the comparison when two months are given, the facts with their IDs and what would change it, and shows a month card
- `trip_costs`: Halong Bay cruise fees and costs
- `storm_suspensions`: Halong Bay storm suspensions

All tools are read-only and stateless. Tool inputs are not stored or logged; see the privacy page.

## Connect

Any MCP client that supports remote servers:

```json
{
  "mcpServers": {
    "halong-bay-cruise-planner": {
      "type": "http",
      "url": "https://halongbaycruise.info/mcp?src=mcp"
    }
  }
}
```

Quick test:

```bash
curl -s -X POST 'https://halongbaycruise.info/mcp?src=mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

This repository holds the listing metadata only. The server itself is a hosted service run by the Halong Bay Cruise Planner website (https://halongbaycruise.info); see [privacy](https://halongbaycruise.info/privacy/#ai-assistants) and [terms](https://halongbaycruise.info/terms/).
