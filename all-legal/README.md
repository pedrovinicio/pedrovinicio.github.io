# all-legal

Support and privacy pages for all of Pedro's games, served with GitHub Pages from `main` (root).
One folder per game, so a new game doesn't need its own legal repo.

| Game | Support URL | Privacy URL |
|---|---|---|
| Carom Legends | https://pedrovinicio.github.io/all-legal/carom-legends/support.html | https://pedrovinicio.github.io/all-legal/carom-legends/privacy.html |
| Riot Racers | https://pedrovinicio.github.io/all-legal/riot-racers/support.html | https://pedrovinicio.github.io/all-legal/riot-racers/privacy.html |
| Gold Rush: World Games | https://pedrovinicio.github.io/all-legal/gold-rush/support.html | https://pedrovinicio.github.io/all-legal/gold-rush/privacy.html |

## Adding a game

1. Copy `riot-racers/` to `<game-slug>/` and rewrite `index.html`, `support.html` and `privacy.html` for the new game
   (what it stores, which SDKs collect data, purchases).
2. In `support.html`, point "Open an issue" at
   `https://github.com/pedrovinicio/all-legal/issues/new?title=%5B<Game%20Name>%5D%20` so issues are tagged by game.
3. Add a row to the table above and a line to the root `index.html`.
4. Use `https://pedrovinicio.github.io/all-legal/<game-slug>/...` in App Store Connect (Support URL, Privacy Policy URL)
   and in the AdMob consent message's privacy URL.

## Old repos (to delete)

Each game used to have its own legal repo. Their pages were moved here with history (Nov 2026), and every page in the
old repos now just redirects to the matching page here, so store listings that still use the old URLs keep working.

Delete an old repo only after **both** of these are true for that game:
- the live App Store version's Support URL and Privacy Policy URL point to `all-legal/<game>/` (App Store Connect →
  App Information / version page), and
- the AdMob consent message's privacy URL points to `all-legal/<game>/` (AdMob → Privacy & messaging), where the game uses AdMob.

Older versions people still have installed keep the URLs from the current listing, not the binary, so once the listing is
switched nothing else depends on the old repo. Wait a release or two to be safe, then delete it.

| Old repo | Moves to | Switch the URLs in |
|---|---|---|
| `pedrovinicio/gold-rush-legal` | `gold-rush/` | the next Gold Rush release |
| `pedrovinicio/riot-racers-legal` | `riot-racers/` | the next Riot Racers release (1.0/1.1 still use the old URLs) |
| `pedrovinicio/carom-legends-legal` | `carom-legends/` | Carom Legends 1.1 (1.0 still uses the old URLs) |
