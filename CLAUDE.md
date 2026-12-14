# CLAUDE.md

## Standing instructions

- **No Claude attribution in commits.** Never add `Co-Authored-By: Claude ...` trailers or any other Claude/AI attribution to commit messages.
- **License stays MIT.** Keep `LICENSE` as MIT; don't add code or assets under an incompatible license.
- **Use `gh` for GitHub.** Repo settings (description, homepage, topics, features, Pages) are managed with the GitHub CLI.

## Project facts

- Single static page: everything lives in `index.html` (HTML, CSS, vanilla JS). No build step, no dependencies.
- Brand rule: pure black `#000000` and white `#FFFFFF` only. The palette is the two CSS variables `--w` and `--k`.
- Hosted on GitHub Pages from `main` at the repo root; live at https://praneeth-rdy.com/bw/ (custom domain from the user's `praneeth-rdy.github.io` site).
- The git remote is SSH (`git@github.com:praneeth-rdy/bw.git`); HTTPS has no stored credentials on this machine.
- Keep `README.md` in sync when features, SEO or hosting details change.
