# Setlist builder

Creates timed setlists for a band from its own song list. Songs can be rated shaky, solid or strong, and the builder follows shaky songs with strong ones.

The app is in `index.html`. There is nothing to install or build.

## Run it on a computer

Download the files and double-click `index.html`.

## Put it online with GitHub Pages

1. Create a repository on GitHub and upload all the files in this repository to the top level.
2. Open Settings, then Pages.
3. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a minute or two, the page is at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

On an iPad, open that address in Safari and choose Share, then Add to Home Screen.

## Where songs are kept

Songs, ratings and shows are stored in the browser on each device. They are not in this repository and do not sync between devices.

To move songs to another device or address:

1. In the old copy, choose "Copy my songs".
2. In the new copy, choose "Paste a list", paste, and import.

This moves songs with their ratings, tunings and notes. It does not move saved shows.

## Song list format

One song per line. Only the title is required.

    title | singer | key | BPM | length | energy 1-5 | o or c | artist | style | tuning | rating 1-3 | l | note

- `o` marks an opener and `c` a closer.
- Rating: 1 is shaky, 2 is solid, 3 is strong.
- `l` marks a song the band is still learning. It is left out of sets.

Playlist files (CSV) exported from Spotify with Exportify can also be imported.

## Use it offline

Open the app once while connected, and wait for "Ready to use offline" at the bottom of the page. After that it opens without a connection. When there is a connection, it gets the newest version by itself.

The offline copy is handled by `sw.js`. `manifest.webmanifest` holds the app name and icon.
