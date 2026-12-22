# Visora Flatpak repository

The signed Flatpak repository of [Visora](https://github.com/VisoraLab/Visora), served by GitHub Pages from the `flatpak-repo` branch.

```sh
flatpak install --user https://visoralab.github.io/Visora-Flatpak/visora.flatpakref
```

Updates then come through `flatpak update`.

Nothing is built here: the manifest lives in [`packaging/flatpak`](https://github.com/VisoraLab/Visora/tree/main/packaging/flatpak) of Visora, whose `Flatpak` workflow publishes to the `flatpak-repo` branch. That branch is rewritten on every publication.
