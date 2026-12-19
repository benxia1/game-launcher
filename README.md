# Game launcher

A small home-screen web app with a **Get latest** button. It downloads `play-offline.html`
from the game's private repo (default `benxia1/pvz-idk`, branch `main`) through the GitHub API,
keeps it on the phone so it also plays offline, and opens it full screen. Saved progress stays
across updates. Repo, branch and file can be changed in the launcher's Settings.

This repo holds only the launcher: no game files and no access key. The key is entered on the
phone and kept only there. Use a fine-grained key with **Contents: Read-only** on the game repo.

## Host it

Make this repo public, then Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.
The app is then at https://benxia1.github.io/game-launcher/
