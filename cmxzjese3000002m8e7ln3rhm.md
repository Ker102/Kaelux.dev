---
title: "ToolIndex Update: 217 Tools, 121 Contributors and CI That Checks Every Listing"
datePublished: 2026-12-23T02:52:26.010Z
cuid: cmxzjese3000002m8e7ln3rhm
slug: toolindex-update-217-tools-121-contributors-and-ci-that-checks-every-listing
canonical: https://dev.to/ker102/toolindex-update-217-tools-121-contributors-and-ci-that-checks-every-listing-30gg
tags: ai, web-development, open-source, mcp

---

I'm Kristofer Jussmann, and I build [ToolIndex](https://toolindex.org/), a free directory of tools that AI agents and developers can use: CLIs, skills, MCP servers, APIs and more. Every listing links straight to its source. It has been a busy couple of weeks, so here is where things stand.

## The numbers (checked today, 23 Dec)

- **217 tools** listed on [toolindex.org](http://toolindex.org)
- **121 people** in the GitHub contributor list for [OpenRootdev/toolindex](https://github.com/OpenRootdev/toolindex) (bots not counted)
- **174 pull requests merged** since 15 Dec, 331 in total
- **74 stars and 155 forks**

Two days ago the contributor list showed 99 people. Most of that growth is builders opening a PR to list their own tool, which is exactly how I hoped it would work.

![The ToolIndex homepage directory](https://cdn.hashnode.com/uploads/covers/69c053a9d9da55a9a5dc37e2/1ef8eac3-b601-4ce0-9104-6cbdecc68ec6.png align="center")

## What changed

**CI now checks listings against their source.** When someone adds or edits a listing, an automated check looks it up on GitHub, PyPI or npm and confirms the details match. Review is still human, but the boring part (does this package actually exist, is the version right) happens before I even open the PR.

**Clearer PR feedback.** If a listing is missing a prerequisite, a bot comment on the PR now says what is missing instead of leaving people guessing.

**The Feed keeps moving.** New tools show up on the [Feed](https://toolindex.org/feed/) as they get published. Today it has things like a shell command safety checker, a local install-risk reviewer for MCP tools and Zen, an MCP server that tells you whether your machine can take one more agent.

![New tools on the ToolIndex Feed](https://cdn.hashnode.com/uploads/covers/69c053a9d9da55a9a5dc37e2/e7a89558-6baf-4949-991b-9e1f27b3c0ca.png align="center")

## Want your tool listed?

It is free. You can open a PR with the listing template (an AI coding agent can do it in a couple of minutes) or use the [submit form](https://toolindex.org/submit/). Listing it yourself means the contribution and the profile are yours.

Thanks to everyone who listed a tool, reviewed something or sent a PR this month. More soon.

More of what I build lives at [kaelux.org](https://kaelux.org).