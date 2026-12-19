# ReelFarm plugin

Create TikTok slideshows and Instagram carousels from a link, a topic or your own copy, right inside your AI agent.

This plugin connects your agent to [ReelFarm](https://reel.farm)'s hosted MCP server and adds a skill that tells the agent when and how to use it. It works with Cursor, Grok and any agent that supports the [Open Plugin](https://agent-plugins.org) format.

## What you can do

- Copy the design of any public TikTok or Instagram slideshow by pasting its link, then fill it with your own topic.
- Make a new slideshow or carousel from a topic, your own copy (a blog post, a tweet, a list) or a saved ReelFarm format.
- Find photos from Pinterest and Google Images, posters and stills for movies and TV shows, and App Store icons and screenshots.
- Change any slide by asking: new text, a different photo, a slide added or removed.
- Save designs as reusable formats.

ReelFarm only creates slideshows. It doesn't post, schedule or connect to your social accounts, and it doesn't generate video. It makes AI images only when you ask for them.

## Other AI models

Your agent writes the slides and picks the photos. For the steps below, ReelFarm sends your request to another AI model, and that model writes or draws the result.

| Step | AI model | Run by |
| --- | --- | --- |
| Designing or changing a format, including copying a post's design | Claude | Anthropic |
| Writing or rewriting slide text, when your agent asks ReelFarm to write it | Claude | Anthropic |
| Picking new topics for a format | Claude | Anthropic |
| Choosing photo searches, when your agent leaves the photos to ReelFarm | Claude | Anthropic |
| Drawing AI images, only when you ask for them | Gemini image models (Nano Banana) | Google |
| Removing a photo's background | Bria's remove-background model | Replicate |

Each model receives what its step works from: your text or description, and any post link or images you gave for that step.

## Setup

Install the plugin, then use any ReelFarm tool. You'll be asked to sign in to your ReelFarm account in the browser the first time. A ReelFarm account is required: [reel.farm](https://reel.farm).

To add the server by hand instead:

```json
{
  "mcpServers": {
    "reelfarm": {
      "type": "http",
      "url": "https://reel.farm/api/v2/mcp"
    }
  }
}
```

## Try it

- "Make a TikTok slideshow about 5 morning habits that changed my life"
- "Copy this slideshow: https://www.instagram.com/p/…"
- "Make a carousel of the top 10 movies of the past year"
- "Make a slideshow promoting the Strava app with its real screenshots"

## What's in this repo

| Path | Purpose |
| --- | --- |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `.grok-plugin/plugin.json` | Grok plugin manifest |
| `.plugin/plugin.json` | Open Plugin (agent-plugins.org) manifest |
| `mcp.json` | Points to ReelFarm's hosted MCP server |
| `skills/reelfarm/SKILL.md` | Tells the agent when and how to use ReelFarm |
| `assets/logo.png` | Logo |

The MCP server itself is hosted by ReelFarm. This repo contains no server code or credentials.

## Links

- Website: https://reel.farm
- MCP docs: https://reel.farm/mcp
- Support: https://reel.farm/support
- Privacy policy: https://reel.farm/privacy
- Terms of service: https://reel.farm/tos

## License

MIT
