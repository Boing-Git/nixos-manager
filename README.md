# NixOS Manager

Your NixOS flake in a Material 3 Expressive app: build and update, packages, every option your config has, Home Manager, Discover, the local AI, generations, unused apps.

```
scripts/nixos [system|packages|options|discover|home|generations|unused]
```

Needs: Quickshell, Python 3, nix with flakes, a NixOS flake in ~/Nixos (NIXOS_FLAKE to change it); Ollama with qwen3:8b for the AI, and the Material Symbols Rounded font for the icons. Its look is Material 3
Expressive; the colours are in `shared/nixos/settings/Colors.qml` (link it to a matugen output to follow
your wallpaper). Its sounds are at half volume: `{"sounds": 0}` in `~/.local/state/dotfiles-shared.json`
turns them off. The `.desktop` file in `shared/nixos/` points at the script by an absolute path: change it
to where you put this.

This repo is a copy of `shared/nixos` from [Boing-Git/Dotfiles](https://github.com/Boing-Git/Dotfiles), made
by its `dotfiles publish`: changes are made there, so open issues and pull requests there.
