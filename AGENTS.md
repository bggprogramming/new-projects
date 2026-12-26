# Starting a new project

Add one new folder, named after it in lowercase, like `paper-boats/`. Leave everything else alone. The name can't be one that [already has a repo here](https://github.com/orgs/monterey-ai-labs/repositories). In it:

- `index.html`: what people open. Plain files, no build step.
- `README.md`: `# Its name`, then a short paragraph saying what it is. That is the post people see, so write it like a person.
- `cover.png`: a 16:9 picture of it running, about 1280 wide.
- `opentoken.json`: `{ "topic": "Games" }`. One of Health, Technology, Science, Business, Energy, Finance, Culture, Music, ML, Games, Climate, Space, Other.

Keep everything it needs in the folder. Other sites are blocked, except Google Fonts. Make it work on a phone too. Keep the code readable, not minified, so other people can build on it. No file over 25 MB.

Try it with `python3 -m http.server`, then open http://localhost:8000/paper-boats/.

When it works, open a pull request against `main`. Fork the repo if you can't push to it.

The page is opened in Chrome. If it works, the pull request merges by itself, and a comment on it links to the live project a couple of minutes later: `https://opentoken2.vercel.app/p/<folder>`. If not, a comment says why. Push a fix and it is checked again.
