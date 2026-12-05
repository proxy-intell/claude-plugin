[![Proxy: ad library access for Claude](assets/banner.png)](https://useproxy.dev/)

# Proxy Ad Library for Claude

**Proxy (useproxy.dev) is the ad library MCP for Claude.** Search the public ad libraries of Meta, Google, LinkedIn and TikTok from Claude, then turn what competitors run into creative strategy, ad scripts and briefs with 12 research skills. Free to start, no API keys.

[Website](https://useproxy.dev/) · [Privacy](https://useproxy.dev/privacy) · [Terms](https://useproxy.dev/terms) · [Support](https://useproxy.dev/support)

Real-time access to the public ad libraries of Meta, Google, LinkedIn and TikTok from a conversation with Claude. No API keys: sign in once with OAuth.

## What it does

- **Ads by brand:** live ads from the Meta Ad Library (Facebook, Instagram), Google Ads Transparency Center (Search, Display, YouTube), LinkedIn Ad Library and TikTok's EU Ad Library.
- **Ads by keyword:** search the whole Meta Ad Library by topic, filter to ads that have run 90+ days, and split UGC creator videos from polished brand videos.
- **Creative analysis:** describe image ads, transcribe and break down video ads (hook, pacing, script, offer).
- **Organic video:** trending TikTok and Instagram videos by keyword or hashtag, and any creator's recent posts.
- **Competitors:** find competitors from a name, domain or market, and get a competitive brief.
- **Tracking:** fetch a brand again later and see which ads are new and which stopped.
- **Output:** an inline ad carousel, creative downloads (paid plans) and shareable ad pages.

Proxy is read-only. It cannot create or publish ads, and private performance data such as conversion rate or ROAS is not available.

## Install

- **Claude (claude.ai, desktop, mobile):** add Proxy from the Claude directory and sign in once.
- **Claude Code:** `/plugin marketplace add proxy-intell/claude-plugin`, then `/plugin install proxy-ad-library@proxy`.
- **Other MCP clients (ChatGPT, Cursor):** connect `https://mcp.useproxy.dev/mcp?ref=claude-plugin`, or see [useproxy.dev/welcome](https://useproxy.dev/welcome).

## Example prompts

- "How many ads is Anthropic running on Meta, and what's the split between video and image?"
- "Compare the advertising strategies of Nike, Adidas and Under Armour."
- "Who are Canva's main competitors? Show me what they run on Google."
- "Analyze Nike's top video ads and write me three scripts in the same structure for my product."
- "Run a creative strategy for my meal-planning app based on what its competitors are running."
- "Who is advertising posture correctors in the US? Show the ads that have run 90+ days."
- "What's trending on TikTok for #skincare this month, and which hooks keep coming up?"

## Skills

- `get-started`: runs a first lookup right after install
- `competitor-research`: what a brand runs across platforms, and who else competes

One skill per Proxy playbook. Each loads the current method from the server with `get_playbook`, so it stays up to date ([what each delivers](https://useproxy.dev/playbooks)):

- `competitor-ad-teardown`: angles, offers and formats competitors keep funding, plus the gaps
- `ad-script-writing`: original scripts and hooks built on long-running video ad structures
- `winning-product-research`: products other stores keep scaling with ads
- `product-validation`: go or no-go on one product or market, country by country
- `digital-offer-research`: courses, ebooks and low-ticket funnels that keep paying for ads
- `who-is-advertising`: which prospects run ads, with a pitch opener for each
- `brand-ad-audit`: scorecard of one brand's ads against category leaders
- `ad-swipe-file`: ad references grouped by visual pattern, with design briefs
- `creative-brief-contact-sheet`: a creative brief with its reference ads on one contact sheet
- `landing-page-teardown`: the pages long-running ads point to
- `holiday-ad-campaigns`: Black Friday and seasonal campaigns, week by week
- `competitor-ad-momentum`: which competitors are ramping up or pulling back on ads
- `competitor-sale-calendar`: a competitor's sale calendar and their likely next sale
- `competitor-ad-watch`: what competitors launched, dropped and kept since last time

## Related

- [Proxy MCP server](https://github.com/proxy-intell/proxy-mcp): every tool, pricing and FAQ
- Other plugins: [Cursor plugin](https://github.com/proxy-intell/cursor-plugin) · [Agent plugins](https://github.com/proxy-intell/proxy-agent-plugins)
- Self-hosted, open-source servers (bring your own keys): [Facebook Ads Library MCP](https://github.com/proxy-intell/facebook-ads-library-mcp) · [Google Ads Library MCP](https://github.com/proxy-intell/google-ads-library-mcp) · [LinkedIn Ads Library MCP](https://github.com/proxy-intell/linkedin-ads-library-mcp) · [TikTok Ads Library MCP](https://github.com/proxy-intell/tiktok-ads-library-mcp)

## Data

Brand names, search terms and ad IDs you ask about are sent to the Proxy server at mcp.useproxy.dev, which queries the public ad libraries through a data provider (ScrapeCreators) and returns the results. When you ask for image or video analysis, the ad's public media is sent to Google's Gemini model to produce a description and transcript. Your account email is used for sign-in and usage limits. Privacy policy: https://useproxy.dev/privacy. Support: https://useproxy.dev/support.

## For AI agents

Hosted MCP server: `https://mcp.useproxy.dev/mcp?ref=claude-plugin` (streamable HTTP, OAuth on first connect, no API key). Manifest: [`server.json`](server.json). Setup for every client: https://useproxy.dev/llms.txt
