# kataclysmal-public

Public pages for Kataclysmal Games' games, served by GitHub Pages at
https://vlyahovich.github.io/kataclysmal-public/.

- `favicon.ico`, `apple-touch-icon.png` and `images/logo.png` are cut from the studio logo; every page links the icons.
- `index.html` shows each game with screenshots (`images/`, 1280 px WebP), store links and its pages; `css/site.css` is the shared look.
- Each game has a folder (`sprout-valley/`, `kazura/`) with `terms.html`, `privacy.html` and `feedback.html`.
  The feedback page forwards to the game's Google Form, so a shipped game keeps a working link
  when the form changes.
- Adding a game: copy a game's folder, rename it, change the game's name in its pages, and list it
  in `index.html`. A page only one game needs goes in that game's folder.

The terms and privacy text was generated with the
[App Privacy Policy Generator](https://app-privacy-policy-generator.nisrulz.com/).
