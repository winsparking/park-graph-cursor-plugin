# Park Graph for Cursor

Find and price parking in the US and Canada, or set up your own lot to take payment by phone. The driver always pays on parkgraph.com.

This plugin adds one remote MCP server, https://parkgraph.com/api/mcp. There is nothing to install or run, and no API key.

For drivers: ask for parking near an address, venue, landmark or city. The answer lists nearby lots, nearest first, with spaces left and the current rate when a lot has them. It prices a stay, then gives the lot's pay page, or holds a space where the lot allows it.

For lot owners: describe your lot, and Park Graph starts your setup and emails you a private link to confirm. After you sign in, your assistant can say what's left to do, add a lot, change a price, show earnings, get your sign files and turn a lot on. You connect your bank yourself, on Stripe. Owner setup isn't open in Quebec yet.

It works in the United States and Canada. Canadian prices are in Canadian dollars. Park Graph lots are in a limited number of places today. When there is none nearby, it says so.

## Tools

22 tools: 9 for drivers and 13 for lot owners. 9 of them need no account or API key. The rest work after a Park Graph sign-in, and you choose what the assistant may do.

- `search_lots`: Search parking lots (read-only)
- `get_lot`: Get lot details (read-only)
- `quote`: Quote a price (read-only)
- `reserve`: Reserve a space (can hold, price or change something)
- `get_session`: Get a parking session (read-only)
- `extend_session`: Extend a parking session (can hold, price or change something)
- `search_events`: Search events (read-only)
- `start_owner_signup`: Start owner signup
- `resend_confirmation`: Resend confirmation
- `my_sessions`: My parking (read-only)
- `my_vehicles`: My vehicles (can hold, price or change something)
- `get_onboarding_status`: Get onboarding status (read-only)
- `create_lot`: Create lot (can hold, price or change something)
- `claim_lot`: Claim lot (can hold, price or change something)
- `update_lot_pricing`: Update lot pricing (can hold, price or change something)
- `get_sign_files`: Get sign files (read-only)
- `get_sign_kit_checkout_link`: Get sign kit checkout link (read-only)
- `get_payout_setup_link`: Get payout setup link (read-only)
- `get_card_link`: Get card link (read-only)
- `go_live`: Go live (can hold, price or change something)
- `list_my_lots`: List my lots (read-only)
- `get_earnings_summary`: Get earnings summary (read-only)

Payment always completes on parkgraph.com with the driver present; no tool charges money on its own. No tool takes card, bank, password or ID details.

## Try it

- "Find parking near Coors Field, Denver."
- "Help me set up my parking lot."
- "Find parking near Union Station, Toronto, Ontario."
- "Check on my parking session. The phone code on my receipt is Q7M4RX and my plate ends in 4FD."

The last one uses sample values that match no session, so the answer is that no session matches.

## Install locally

Copy this folder to `~/.cursor/plugins/local/park-graph`, then run **Developer: Reload Window**. The server shows as `plugin-park-graph-park-graph` in Customize.

## Links

- Docs: https://parkgraph.com/developers/mcp
- Store kit and test prompts: https://parkgraph.com/developers/mcp/store-kit
- Privacy: https://parkgraph.com/legal/privacy
- Developer and AI Agent Terms: https://parkgraph.com/legal/developers
- Support: support@parkgraph.com

## License

MIT. See LICENSE.
