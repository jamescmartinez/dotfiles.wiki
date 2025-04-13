# My macOS

1. Set the DNS servers to [Cloudflare DNS](https://1.1.1.1/dns/) (`1.1.1.1` & `1.0.0.1` & `2606:4700:4700::1111` & `2606:4700:4700::1001`).
1. Install Command Line Tools with `xcode-select --install`
1. [Configure GitHub SSH](https://gist.github.com/jamescmartinez/a1f32830e57cf2a3fa62)
1. Install [my dotfiles](https://github.com/jamescmartinez/dotfiles)
1. Install [Homebrew](https://brew.sh) and run `brew bundle --file ~/Brewfile` to install programs from my dotfiles-installed `Brewfile`.
1. Set fish as the default shell with:
    ```sh
    # Intel
    echo /usr/local/bin/fish | sudo tee -a /etc/shells
    chsh -s /usr/local/bin/fish
    # Apple
    echo /opt/homebrew/bin/fish | sudo tee -a /etc/shells
    chsh -s /opt/homebrew/bin/fish
    ```
1. Install [Fisher](https://github.com/jorgebucaran/fisher) and run `fisher update` to install plugins from my dotfiles-installed `~/.config/fish/fish_plugins`. If `fisher update` does not install the plugins, it's probably because fisher replaced the symlink with a new `fish_plugins` file upon installation. Quick fix: run a `git reset` on `~/dotfiles` and run `fisher update` again.
1. Continue installing other apps.

#### Third-Party Distributed Apps

* Alfred
* AppCleaner
* Charles Proxy
* Deckset
* Docker
* Dropbox
* Figma
* Google Chrome
* [KeyboardCleanTool](https://folivora.ai/keyboardcleantool)
* [kitty](https://github.com/kovidgoyal/kitty)
* [LinearMouse](https://linearmouse.org)
* Notion
* Onyx
* Spotify
* Visual Studio Code
* Zoom

#### App Store Distributed Apps

* 1Password
* Amphetamine
* Gifox
* Hand Mirror
* Hidden Bar
* Magnet
* [MeetingBar](https://github.com/leits/MeetingBar)
* Slack
* Todoist
* Xcode