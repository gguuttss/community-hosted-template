# Community Landing

A reusable static landing page that lists community-hosted alternatives for services transitioning away from centralized hosting. No build step, no dependencies — just `index.html` and `config.json`.

Built for Radix services moving to community ownership, but works for anything.

## How it works

When a visitor hits the page (e.g. `academy.radixdlt.com`), they see the service name, a short explanation, and a list of community-hosted options they can click through to.

Everything is driven by `config.json`. To set up a new landing page, you just edit that file.

## Setup

1. Fork or clone this repo
2. Edit `config.json` (see below)
3. Deploy the repo to any static hosting provider

That's it. No install, no build command.

## Configuration

All configuration lives in `config.json`. Here's the current example for Scrypto Academy:

```json
{
  "service": {
    "name": "Scrypto Academy",
    "originalDomain": "academy.radixdlt.com",
    "description": "The options below are maintained independently by Radix community members."
  },
  "options": [
    {
      "name": "Scrypto 101",
      "url": "https://scrypto101.vercel.app",
      "maintainer": "Radix Community",
      "description": "Complete Scrypto 101 course with all lessons and quizzes.",
      "icon": "https://scrypto101.vercel.app/favicon.ico",
      "repo": "https://github.com/gguuttss/scrypto101"
    },
    {
      "name": "Scrypto 101 (Mirror)",
      "url": "https://scrypto101.vercel.app",
      "maintainer": "Radix Community",
      "description": "Mirror of the Scrypto 101 course content.",
      "icon": "book"
    }
  ],
  "footer": {
    "note": "These community-hosted options are not officially maintained by the Radix Foundation."
  }
}
```

### Fields

**`service`** — what this landing page is for:
| Field | Description |
|---|---|
| `name` | Service name, shown as a label above the heading |
| `originalDomain` | The original domain, shown in the header |
| `heading` | (optional) Custom heading. Defaults to "`name` is now community hosted" |
| `description` | Explanation shown below the heading |

**`options[]`** — the list of community alternatives:
| Field | Required | Description |
|---|---|---|
| `name` | yes | Display name |
| `url` | yes | Link to the community-hosted version |
| `maintainer` | yes | Who maintains it |
| `description` | yes | Short description |
| `icon` | no | Preset name or image URL (see below) |
| `repo` | no | GitHub repo URL — shows a GitHub icon button on the card |

**`footer`** — bottom of the page:
| Field | Description |
|---|---|
| `note` | Disclaimer or note shown centered in the footer |

### Icons

The `icon` field on each option supports three modes:

- **Preset name** — one of: `book`, `code`, `globe`, `server`, `archive`, `graduation`, `link`, `doc`
- **URL** — any image URL (favicon, png, svg), e.g. `"https://example.com/favicon.ico"`
- **Omitted** — no icon shown, the card just shows text

## Deploying

This is a static site — two files, no build step. It works on any hosting platform that can serve static files.

### Cloudflare Pages

1. Push this repo to GitHub
2. Go to [Cloudflare Pages](https://pages.cloudflare.com) and create a new project
3. Connect your GitHub repo
4. Set the build settings:
   - **Build command**: _(leave empty)_
   - **Build output directory**: `/`
5. Deploy
6. In Cloudflare DNS, point your domain (e.g. `academy.radixdlt.com`) to the Pages project via a CNAME record

### Other platforms

This works anywhere that serves static files:

- **Vercel** — import the repo, no build settings needed
- **Netlify** — same, just connect and deploy
- **GitHub Pages** — enable Pages on the repo, set source to root
- **Any web server** — just serve the two files from any directory

### Custom domain

After deploying, point your DNS at the hosting provider. For example, to serve this at `academy.radixdlt.com`:

1. Add a CNAME record pointing `academy` to your hosting provider's domain
2. Configure the custom domain in your hosting provider's dashboard
3. Wait for DNS propagation and SSL provisioning

## Local development

To preview locally, serve the files with any static server:

```
npx serve .
```

Opening `index.html` directly won't work because the page fetches `config.json` at runtime, which requires HTTP.

## Reusing for another service

To create a landing page for a different service:

1. Fork/clone this repo into a new repository
2. Replace the contents of `config.json` with your service details
3. Deploy to your preferred host
4. Point the domain at it

Each service gets its own repo and deployment, so they can be managed independently.
