# mars-wallpaper-thumbs

Preview thumbnails of the wallpaper collections Mars offers by default, so Settings shows
them without asking a third-party image service. Nothing here is edited by hand: the `thumbs`
workflow refreshes it every day from the collections named in
[marsian83/dotfiles](https://github.com/marsian83/dotfiles) (`theme/base.toml`'s `recolour`
and each `theme/schemes/*.toml`'s `wallpapers`).

- **Thumbnails**: JPEGs that cover 480×300 and keep the picture's shape (never enlarged),
  named by the git blob hash of the original picture:
  `https://raw.githubusercontent.com/marsian83/mars-wallpaper-thumbs/main/thumbs/AB/ABCD….jpg`
  (`AB` is the hash's first two characters). A changed picture has a new hash, so a
  thumbnail never goes stale; until the next run makes it, Settings shrinks the original
  itself, with the same code, so both look the same.
- **Maker**: `mars-wallpaper-thumbs`, a Rust binary in the dotfiles
  (`src/mars-shell/core/wallthumbs`), built by the workflow from a sparse checkout. It shares
  the collection rules, the picture listing and the shrink with Mars itself.
- **Runs**: `state.json` keeps each collection repo's tree hash and the folders asked for; a
  repo whose pair hasn't changed is skipped, and only pictures without a thumbnail are made.
  It is saved after every repo, and whatever a run made is committed even when the run fails
  or times out. A repo that can't be listed, or whose listing GitHub cut short, is listed again
  the next day; a picture that fails (too large, not a picture) is noted in `state.json` with
  the day and tried again at the next squash. Files are written as `*.partial` and renamed into
  place, so an interrupted write never looks finished; `.gitignore` keeps those out of commits.
- **Squash**: when the last squash (`state.json`'s `squashed`) is 30 or more days old, or on a
  manual run with `squash`, `main` is replaced by a single commit holding only the thumbnails
  of pictures the collections still hold. If any collection repo couldn't be listed in full or
  any scheme couldn't be read, it still squashes the history but deletes no thumbnail, and says
  why in a warning on the run; the next squash is 30 days later as usual. The squash pushes
  only if `main` is still the commit the run started from.

The workflow reads the dotfiles with a read-only deploy key (secret `DOTFILES_DEPLOY_KEY`),
removed from the runner as soon as the checkout is done. Neither checkout keeps a credential:
the run's write token reaches git only in the steps that push, so the build and the picture
downloads never have it on disk.

## Artists

The pictures belong to their artists. These thumbnails are small previews that link back to
the collection a picture comes from; Mars downloads the full picture from that collection
itself and never hosts it here.

If one of your pictures is here, [open an issue](https://github.com/marsian83/mars-wallpaper-thumbs/issues)
and say which one and what you'd like:

- **Take it down**: we drop it from the collection list, and its thumbnail goes at the next
  run.
- **Credit**: tell us the name you want shown, and a link if you like. We'll work out how
  Mars shows it next to your picture.
