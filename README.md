# FixYouTube

Better YouTube embeds for Discord, Telegram, Slack, and other platforms, inspired by [FxEmbed](https://github.com/FxEmbed/FxEmbed).

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button?projectName=FixYouTube)](https://deploy.workers.cloudflare.com/?url=https://github.com/moshiax/fixyoutube)

Replace `youtube.com` with your Worker hostname in a link. Social bots get rich previews with video details, statistics, images, and polls; people are redirected to YouTube.

Works with Discord, Telegram, Slack, iMessage, and other apps that read Open Graph tags.

## Usage

```text
https://www.youtube.com/watch?v=dQw4w9WgXcQ
→ https://<your-worker>.workers.dev/watch?v=dQw4w9WgXcQ
```

Supported links:

- Videos (`/watch?v=...`, `youtu.be/...`)
- Shorts (`/shorts/...`)
- Community posts (`/post/...`), including polls
- Channels (`/@handle`, `/channel/...`)
- Playlists (`/playlist?list=...`)

Embeds include view/like/comment counts and publish date when YouTube exposes them.

### Deploy from a local clone

```bash
npm install
npm run dev
```

Production:

```bash
npm run deploy
```

To run the optional Node.js server locally, use `npm run dev:node`.

`INNERTUBE_CLIENT_VERSION` can be set in `wrangler.toml` under `[vars]` or in your local `.dev.vars` file.

## API

```bash
curl "https://<your-worker>/oembed?url=https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

## How it works

- Hono handles requests on Cloudflare Workers.
- Bot user agents receive Open Graph and Twitter Card HTML; browsers are redirected to YouTube.
- YouTube InnerTube supplies video metadata, with page and oEmbed fallbacks.
- Community posts, images, and polls are parsed from YouTube pages.

## Contributing

Issues and pull requests are welcome. Please open an issue first for large changes.

```bash
npm test
npm run check
```

## License

MIT
