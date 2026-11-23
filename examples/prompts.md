# Example prompts for the Google Ads MCP server

These work as written in Claude, ChatGPT, Cursor, Codex, Gemini CLI and the other clients listed in the README. Anything that changes the account comes back as an approval first.

## Read and report

- With Sprites, how did Google Ads do last 30 days vs the 30 before?
- Use Sprites to find search terms that spent over $50 with no conversion last month.
- With Sprites, which campaigns are losing impression share to budget rather than rank?
- Use Sprites to audit our Performance Max campaign and list what to fix.

## Change, create and launch

- Ask Sprites to build a Search campaign for our pricing page at $80/day.
- Have Sprites raise the Brand Exact budget to $65/day and tell me why first.
- Ask Sprites to add "free" and "jobs" as phrase-match negatives to the Generic ad group.
- With Sprites, write 15 new headlines for the Pricing ad group based on the ads that convert.
- Have Sprites pause every keyword that spent over $100 last month with zero conversions.

## Recurring

- Use Sprites to send me a Google Ads waste check every Monday at 8am.

## Tips

- Name the campaign, ad set or page in full. Sprites receives only the request, not the earlier chat.
- Say the period ("last 30 days", "this quarter"); your client passes today's date so it resolves correctly.
- Working on several businesses? Say "switch to <business name>" first (`choose_business`).
- To compare channels, ask about them in one request, for example "compare Google and Meta CPA last month".
