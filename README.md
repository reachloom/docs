<p align="center">
  <a href="https://reachloom.app"><img src="public/logo.svg" width="96" height="96" alt="Reachloom logo"></a>
</p>

<h1 align="center">Reachloom docs</h1>

<p align="center">Find pages that fit your product, write to the people behind them,<br>and follow every reply until you get the link.</p>

<p align="center">
  <a href="https://docs.reachloom.app"><strong>Read the docs</strong></a> ·
  <a href="https://reachloom.app">Website</a> ·
  <a href="https://my.reachloom.app">Open the app</a> ·
  <a href="https://github.com/reachloom/docs/issues">Get help</a>
</p>

## What you can find here

| Section | What it covers |
| --- | --- |
| [Get started](https://docs.reachloom.app/getting-started/) | Your first workspace, product profile and campaign |
| [Campaigns and tools](https://docs.reachloom.app/tools/) | Finding pages and people, briefs, automation and activity |
| [Email and results](https://docs.reachloom.app/publishing/) | Mailboxes, sending limits, conversations and link checks |
| [AI and MCP](https://docs.reachloom.app/ai/) | Connect your AI agent. It can read and prepare, but it cannot send |
| [Automation](https://docs.reachloom.app/automation/) | n8n, Make, Zapier and your CRM |
| [Account](https://docs.reachloom.app/account/) | Members, plans, notifications and the do-not-contact list |
| [Troubleshooting](https://docs.reachloom.app/troubleshooting/) | Common problems and how to fix them |

## Found a mistake?

[Open an issue](https://github.com/reachloom/docs/issues) or send a pull request. Pages are MDX files in [`src/content/docs/`](src/content/docs/). Please do not put passwords, API keys or other people's email addresses in an issue. For private questions, write to [hello@reachloom.app](mailto:hello@reachloom.app).

## Run it locally

You need Node.js 22 and pnpm 11. The site is built with [Nimbus Docs](https://nimbus-docs.com) on Astro, Tailwind v4 and Pagefind search.

```sh
pnpm install
pnpm dev          # http://localhost:4321
pnpm build        # static site in dist/
pnpm lint:docs    # check frontmatter and internal links
```

`make help` lists the same commands. See [`AGENT.md`](AGENT.md) for how to add pages and components.

## Deploy

A push to `main` runs CI (`pnpm build`) and deploys `dist/` to GitHub Pages. The custom domain is set in `public/CNAME`.
