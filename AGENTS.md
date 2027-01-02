# AGENTS.md: the front page of Chat Encrypted

For every AI agent and person who changes this repo.

## What this is

The front page of https://chatencrypted.ai: fixed HTML and CSS, served by GitHub Pages from the root of `main`.
There is no build step and no server. The chat itself (sign-up, keys, questions, answers) lives in another, private
repo and runs on its own server. Don't add any of it here.

| File | For |
|---|---|
| `index.html` | the front page |
| `404.html` | every address that doesn't exist |
| `style.css` | the look of both pages |
| `CNAME`, `.nojekyll` | settings of GitHub Pages. Don't change or delete them: without `CNAME` the site loses its address |

## Rules

1. **Every push to `main` is online within minutes.** Push only what is finished and checked.
2. **This repo is public, with its whole history.** Nothing internal goes in, not even for one commit: no keys, passwords,
   server addresses, names, private mail addresses, or links to private repos. Commit with GitHub's noreply address.
3. **The owner approves every change to the words before it goes online.** Repairs that change no words need no approval.
4. **"Not open yet" stays until the owner says that the chat is open.**
5. **Say only what is true today.** Every number and every promise about privacy or speed needs a measurement or a test in
   the chat's repo. The list of limits ("What to expect") came off the page at the owner's request on 31 December 2026: don't put
   it back without asking, and don't claim the opposite of it either (fast, ready for production, checked from outside).
6. **Nothing from other servers, and no tracking:** no scripts, fonts, pictures or styles from elsewhere, no cookies, no
   analytics. The page is about privacy, so a visit must not tell a third party anything.
7. **Keep it small and plain.** No framework, no package manager. The page must work without JavaScript.
8. **Leave the domain's DNS entries alone.** The entries for mail belong to the contact address on the page.

## Check before you push

```bash
python3 -m http.server 8000      # then open http://localhost:8000/
```

- Look at it at phone width (375 px) and on a wide window, in light and in dark mode: nothing is cut off or scrolls sideways.
- At 320, 375, 1280 and 1440 px, check that the headline letters stay separate and the curved lines don't widen the page.
- Resize between phone and desktop widths. Both ciphertext blocks should move below their labels together.
- Every link works, and the page reads well with the keyboard and a screen reader: one `h1`, headings in order, real link texts.
- Check that a screen reader gets the direction of each transfer without reading out the sample bytes.
- Watch the animation of the 3 steps once through in Chrome and in Safari: the code in the dark blocks is coloured and centred, and no
  text touches an edge. "Pause" stops it, and with reduced motion switched on it stands still at its last picture.
- Use Tab and Space to pause and resume the example. The key stays in the browser, only ciphertext travels, and the answer
  appears all at once. Disable CSS animations and check that the whole answer is visible without any dots over it.
- `style.css` changed? Raise the number in `style.css?v=…` in both pages. Browsers keep the old file for ten minutes, and the new page
  would look broken with it.
- `git diff` holds only what you meant to change, and nothing from rule 2.

**For every bug you fix, add a line to this list that would have caught it.** There are no automatic tests here.

## Check after you push

```bash
curl -sI https://chatencrypted.ai/ | head -1                                  # HTTP/2 200
curl -s https://chatencrypted.ai/ | diff - index.html && echo "online"        # can take a few minutes
```
