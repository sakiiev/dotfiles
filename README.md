# dotfiles

![Screenshot](screenshots/1.png)

My dotfiles and configurations for Void Linux, managed with [chezmoi](https://www.chezmoi.io/).

## Installation

> [!WARNING]
> These are my personal configs. 
> Some settings (e.g. monitor output and refresh rate in `.xprofile`) are specific to my hardware.

1. Install `chezmoi`
2. Initialize dotfiles:

```sh
chezmoi init --apply https://github.com/sakiiev/dotfiles.git
```

3. Preview changes before applying:

```sh
chezmoi diff
```

4. Apply dotfiles:

```sh
chezmoi apply
```

5. Done!

After applying `chezmoi` will automatically install:

- [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh)
- [sakiiev/awesome](https://github.com/sakiiev/awesome): My AwesomeWM config
- [sakiiev/nvim](https://github.com/sakiiev/nvim): My Neovim config
- [GeistMono Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases/tag/v3.5.1)
- Yazi plugins

## License

Feel free to take anything you find useful.
