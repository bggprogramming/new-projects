# Start a project on OpenToken

Submit a game, tool or experiment that runs in the browser. After your first pull request merges, your project appears on [OpenToken](https://opentoken2.vercel.app/projects) and gets its own GitHub repo.

See how [Tiny Golf started](https://github.com/monterey-ai-labs/new-projects/tree/main/tiny-golf) and [play it now](https://opentoken2.vercel.app/remix/tiny-golf). To improve an existing project, use its own repo, like [Tiny Golf](https://github.com/monterey-ai-labs/tiny-golf) or [Golden Meadow](https://github.com/monterey-ai-labs/golden-meadow).

## Start with Codex or Claude Code

[Fork this repo](https://github.com/monterey-ai-labs/new-projects/fork) and open your fork in your app. Replace the first sentence with your own idea.

```text
Make a game where I steer a paper boat through floating leaves by tapping.
Read AGENTS.md. Add one new project folder with everything it needs.
Try it on a phone and a desktop, and capture a screenshot for cover.png.
Show me the running page and the changes before opening a pull request.
```

## What to submit

Add **one new folder** with an [unused name](https://github.com/orgs/monterey-ai-labs/repositories), like `paper-boats/`. Keep your code and assets inside it. The browser loads `index.html` directly, with no build step. See [AGENTS.md](AGENTS.md) for supported topics and file limits.

```text
paper-boats/
  index.html      What people open
  README.md       # Paper Boats, then a short paragraph for the project page
  cover.png       A 16:9 screenshot of the running project, about 1280 px wide
  opentoken.json  { "topic": "Games" }
```

From the repo root, run `python3 -m http.server 8000 --bind 127.0.0.1`. Open `http://127.0.0.1:8000/paper-boats/` using your folder name. Try a phone-sized window too.

Open a pull request against `main`. GitHub checks the page in Chrome. Eligible changes merge automatically and a comment links to the live project. If a check fails, push a fix to the same branch.
