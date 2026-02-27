# GeckoLink Wiki — Push to GitHub

The Markdown files in this folder are formatted for the [GitHub Wiki](https://github.com/joncms95/geckolink/wiki). To publish them:

## 1. Enable the Wiki (if needed)

On GitHub: **Repository → Settings → Features** → check **Wiki**, then save.

## 2. Clone the wiki repo

GitHub wikis use a separate git repo. Clone it (use your repo URL):

```bash
git clone https://github.com/joncms95/geckolink.wiki.git
cd geckolink.wiki
```

## 3. Copy the wiki pages

From your **geckolink** project root:

```bash
cp wiki/Home.md geckolink.wiki/
cp wiki/Deploy.md geckolink.wiki/
cp wiki/Short-URL-Generation-Strategy.md geckolink.wiki/
cp wiki/Roadmap.md geckolink.wiki/
cp wiki/Rules.md geckolink.wiki/
cp wiki/Question.md geckolink.wiki/
```

Or copy the whole contents of the `wiki/` folder into the cloned wiki repo (excluding this README if you prefer the wiki repo to only have the pages).

## 4. Commit and push

```bash
cd geckolink.wiki
git add *.md
git commit -m "Add wiki pages from docs and README"
git push origin master
```

GitHub will render **Home.md** as the wiki front page. Other files become pages like **Deploy**, **Short-URL-Generation-Strategy**, **Roadmap**, **Rules**, **Question**.

## Page → URL

| File                                 | Wiki URL (after push)                          |
| ------------------------------------ | ----------------------------------------------- |
| `Home.md`                            | `https://github.com/joncms95/geckolink/wiki`   |
| `Deploy.md`                          | `.../wiki/Deploy`                               |
| `Short-URL-Generation-Strategy.md`   | `.../wiki/Short-URL-Generation-Strategy`       |
| `Roadmap.md`                         | `.../wiki/Roadmap`                              |
| `Rules.md`                           | `.../wiki/Rules`                                |
| `Question.md`                        | `.../wiki/Question`                             |

## Updating the wiki later

Edit the `.md` files in **either** place:

- In this repo under `wiki/`, then copy into `geckolink.wiki` and push (keeps docs in main repo).
- Or edit directly in the cloned `geckolink.wiki` repo and push.

Internal links like `[Deploy](Deploy)` work on GitHub between wiki pages.
