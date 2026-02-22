# AI Marketing Intelligence

AI-powered marketing strategy generator that creates complete marketing plans, audience analysis, competitor research, ad creatives, content calendars, and more — powered by Claude AI or Google Gemini.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-green.svg)

## Features

- **Campaign Generation** — 4 distinct campaign concepts with unique creative directions, palettes, and ad copy
- **Competitor Research** — Real-time competitor analysis via web search with market insights
- **Ad Creatives** — AI-generated SVG ad visuals for every campaign variant
- **Multi-Format Assets** — Square posts, stories, banners, LinkedIn, Facebook, and email headers
- **Strategy Report** — Full markdown report with channel strategies, budgets, KPIs, and 30-60-90 day plan
- **Dual AI Provider** — Claude (full power) or Gemini (free demo mode)
- **Rate Limit Protection** — Built-in token tracking, request queuing, and automatic retry with backoff
- **Export** — Download reports, save strategies, and export ad creatives

## Quick Start

### Option 1: Deploy to Render.com (Recommended — Free)

1. Fork this repo
2. Go to [render.com](https://render.com) and sign up (free)
3. Click **New** → **Web Service**
4. Connect your GitHub repo
5. Settings are auto-detected from `render.yaml`
6. Click **Create Web Service** — done!

### Option 2: Deploy to Railway.app (Free)

1. Go to [railway.app](https://railway.app)
2. Click **New Project** → **Deploy from GitHub**
3. Select this repo — it auto-detects Node.js and runs `npm start`

### Option 3: Deploy to Heroku

1. Fork this repo
2. Connect to Heroku via GitHub integration
3. Deploy — it detects Node.js automatically

### Option 4: Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/ai-marketing-intelligence.git
cd ai-marketing-intelligence
node server.js
```

Open [http://localhost:3000](http://localhost:3000)

### Option 5: WordPress Plugin

Download the WordPress plugin from [Releases](../../releases) and install via **Plugins → Add New → Upload Plugin**. Add `[ai_marketing]` shortcode to any page.

## How It Works

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Browser    │────▶│  server.js   │────▶│  Claude API     │
│   (React)    │◀────│  (proxy)     │◀────│  (Anthropic)    │
└─────────────┘     └──────────────┘     └─────────────────┘
       │
       │ (direct, no proxy needed)
       ▼
┌─────────────────┐
│  Gemini API     │
│  (Google)       │
└─────────────────┘
```

- **Claude API calls** are proxied through `server.js` at `/api/claude` to handle CORS
- **Gemini API calls** go directly from the browser (Google allows CORS)
- **API keys** are entered by the user and stay in browser memory only — never stored on the server
- **Rate limiting** is handled client-side with token tracking and automatic backoff

## API Keys

Users provide their own API keys:

| Provider | Get Key | Cost |
|----------|---------|------|
| **Claude** (Anthropic) | [console.anthropic.com](https://console.anthropic.com) | $5 free credit |
| **Gemini** (Google) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | Free, no credit card |

## Rate Limit Handling

The app includes built-in rate limit protection for the free Claude tier (10,000 input tokens/minute):

- **Token estimation** — Tracks approximate token usage per request
- **Request queuing** — Waits for token budget before sending new requests
- **Automatic retry** — Retries with exponential backoff on 429 errors (up to 3 retries)
- **Compressed prompts** — Optimized prompts to minimize token usage
- **Paced generation** — 8-second delays between major API calls

For higher rate limits, add credits to your Anthropic account or contact [Anthropic sales](https://www.anthropic.com/contact-sales).

## Project Structure

```
ai-marketing-intelligence/
├── server.js              # Node.js server + Claude API proxy
├── package.json           # Dependencies and scripts
├── render.yaml            # Render.com deployment config
├── public/
│   └── index.html         # Full React app (self-contained)
├── .github/
│   └── workflows/
│       └── deploy.yml     # GitHub Actions CI
├── .gitignore
├── LICENSE
└── README.md
```

## WordPress Plugin

A WordPress plugin version is also available that:
- Installs via standard WordPress plugin upload
- Proxies Claude API calls through WordPress REST API
- Adds `[ai_marketing]` shortcode for any page/post
- Includes admin settings page (Settings → AI Marketing)

Download from [Releases](../../releases).

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Server port |

## Contributing

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
