# bazzite-nvidia-open with nix mountpoint

Bazzite (and other universal blue distros) use an immutable root filesystem which makes it impossible to install nix.
This image is based on bazzite-nvidia-open and adds an empty `/nix` directory so the [Lix installer](https://lix.systems/install/) functions normally.

```
rpm-ostree rebase ostree-image-signed:registry:ghcr.io/niklaskorz/bazzite-nvidia-open-nix
```

