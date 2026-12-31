# Installing Park Graph in Cline

Park Graph is a remote MCP server at https://parkgraph.com/api/mcp. There is nothing to clone, build or run, and no API key.

## Set up

Add this entry to Cline's MCP settings file (`cline_mcp_settings.json`), inside `mcpServers`, keeping any servers already there:

```json
{
  "mcpServers": {
    "park-graph": {
      "type": "streamableHttp",
      "url": "https://parkgraph.com/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. The server lists 22 tools.

For drivers: search_lots, get_lot, quote, reserve, get_session, extend_session, search_events, my_sessions and my_vehicles.
For lot owners: start_owner_signup, resend_confirmation, get_onboarding_status, create_lot, claim_lot, update_lot_pricing, get_sign_files, get_sign_kit_checkout_link, get_payout_setup_link, get_card_link, go_live, list_my_lots and get_earnings_summary.

## Check it works

Call `search_lots` with place "Coors Field, Denver". It names the place it used and lists parking nearby. Park Graph lots are in a limited number of places today. When there is none nearby, it says so.

## Notes

- 22 tools: 9 for drivers and 13 for lot owners. 9 of them need no account or API key. The rest work after a Park Graph sign-in, and you choose what the assistant may do. Without sign-in, those tools answer SIGN_IN_REQUIRED with the sign-in page.
- It works in the United States and Canada. Canadian prices are in Canadian dollars.
- Payment always completes on parkgraph.com with the driver present; no tool charges money on its own. No tool takes card, bank, password or ID details.
- Tools marked destructive hold a space, price more time or change an owner's lot. Don't add them to `autoApprove`.
- Docs: https://parkgraph.com/developers/mcp. Support: support@parkgraph.com.
