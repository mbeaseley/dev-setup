# vim-and-zsh
Personal vim and oh my zsh setup

## Mac Setup
Vim setup:
1. Install latest version, use homebrew: 
   brew install vim

2. To download The Ultimate vimrc, need to install the git client. If needed to install, use home brew: 
   ```bash
   brew install git
   ```

3. Download the vimrc files: 
   ```bash
   git clone [https://github.com/amix/vimrc.git](https://github.com/amix/vimrc.git) ~/.vim_runtime
   ```

4. To install complete version: 
   ```bash
   sh ~/.vim_runtime/install_awesome_vimrc.sh
   ```
   
5. To install Maximum Awesome (collection of vim configuration and plugins):
   ```bash
   git clone [https://github.com/square/maximum-awesome.git](https://github.com/square/maximum-awesome.git)
   cd maximum-awesome
   rake
   ```
   
   For note: "rake" also updates and "rake uninstall" uninstalls
   
Oh-my-zsh setup:
1. install latest version: 
   ```bash
   sh -c "$(curl -fsSL [https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh](https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh))"
   ```

2. To change theme, vim into ~/.zshrc: 
   update this line from ZSH_THEME="robbyrussell" to ZSH_THEME="agnoster"
   
   For note: more information here - https://github.com/robbyrussell/oh-my-zsh

## Windows Setup (WSL2)

1. Install WSL2 and Ubuntu from **PowerShell** (as Administrator):
   ```powershell
   wsl --update
   wsl --set-default-version 2
   wsl --install -d Ubuntu
   ```
   Restart if prompted, then verify the distro is running on WSL2 (not WSL 1):
   ```powershell
   wsl -l -v
   ```
   If an existing distro shows `VERSION 1`, convert it with:
   ```powershell
   wsl --set-version Ubuntu 2
   ```

2. Optional: Cap WSL2 RAM/CPU via `.wslconfig` in your Windows user profile (`$env:USERPROFILE\.wslconfig`), then restart WSL:
   ```powershell
   @"
   [wsl2]
   memory=16GB
   processors=8
   swap=8GB
   "@ | Set-Content -Path "$env:USERPROFILE\.wslconfig" -Encoding ASCII
   wsl --shutdown
   ```
   *(Note: `.wslconfig` does not move the distro drive. To relocate Ubuntu's VHDX to another drive, use `wsl --export` / `wsl --unregister` / `wsl --import --version 2`.)*

3. Install a Nerd Font on Windows for Windows Terminal:
   ```powershell
   winget install --id DEVCOM.JetBrainsMonoNerdFont
   ```

4. Configure **Windows Terminal** (`Ctrl + ,`) for your **Ubuntu** profile:
   * **Starting directory:** `\\wsl.localhost\Ubuntu\home\<username>` (avoids `C:\Windows\System32` and `Z:` path translation warnings)
   * **Appearance → Font face:** `JetBrainsMono Nerd Font`
   * **Theme (`cc-theme`):** Open `settings.json`, add your `cc-theme` scheme under `"schemes": []`, and set `"colorScheme": "cc-theme"` on the Ubuntu profile.

5. Inside Ubuntu, install Vim, Zsh, and core CLI utilities:
   ```bash
   sudo apt update && sudo apt install -y zsh vim git curl unzip ripgrep fzf fd-find bat tree jq build-essential
   chsh -s $(which zsh)
   ```
   Reopen the terminal tab so it launches into Zsh.

6. Install **Oh My Zsh** and plugins:
   ```bash
   sh -c "$(curl -fsSL [https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh](https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh))"
   git clone [https://github.com/zsh-users/zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
   git clone [https://github.com/zsh-users/zsh-syntax-highlighting.git](https://github.com/zsh-users/zsh-syntax-highlighting.git) ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
   ```

7. Install **Starship** and wire `~/.zshrc` using Vim (`vim ~/.zshrc`):
   ```bash
   curl -sS [https://starship.rs/install.sh](https://starship.rs/install.sh) | sh
   mkdir -p ~/.config
   starship preset nerd-font-symbols -o ~/.config/starship.toml
   ```
   In `~/.zshrc`, set:
   ```zsh
   ZSH_THEME=""

   plugins=(
     git
     zsh-autosuggestions
     zsh-syntax-highlighting
   )

   source $ZSH/oh-my-zsh.sh

   alias bat='batcat'
   alias fd='fdfind'

   eval "$(fnm env --use-on-cd --shell zsh)"
   eval "$(starship init zsh)"
   ```
   Reload with `source ~/.zshrc`.

8. Install **Node.js** via `fnm`:
   ```bash
   curl -fsSL [https://fnm.vercel.app/install](https://fnm.vercel.app/install) | bash
   source ~/.zshrc
   fnm install --lts
   fnm default lts-latest
   ```

9. Install **Ruby & Rails** via `rbenv`:
   ```bash
   sudo apt update && sudo apt install -y \
     build-essential libssl-dev libreadline-dev zlib1g-dev \
     libyaml-dev libffi-dev libgdbm-dev autoconf bison rustc
   curl -fsSL [https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer](https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer) | bash
   ```
   Add to `~/.zshrc`:
   ```zsh
   export PATH="$HOME/.rbenv/bin:$PATH"
   eval "$(rbenv init - zsh)"
   ```
   Then install Ruby and Rails:
   ```bash
   source ~/.zshrc
   rbenv install 3.4.10
   rbenv global 3.4.10
   gem install rails
   rbenv rehash
   ```

10. Configure Git, SSH, and workspace layout:
    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    git config --global init.defaultBranch main
    git config --global core.autocrlf input

    ssh-keygen -t ed25519 -C "you@example.com"
    eval "$(ssh-agent -s)"
    ssh-add ~/.ssh/id_ed25519
    cat ~/.ssh/id_ed25519.pub

    mkdir -p ~/projects
    ```
    Keep active repositories inside `~/projects` (Linux filesystem) rather than `/mnt/c`, `/mnt/d`, or `/mnt/e` to avoid cross-filesystem I/O overhead.

11. **VS Code integration:** Install the **WSL** extension (`ms-vscode-remote.remote-wsl`) on Windows VS Code, then run `code .` from inside `~/projects`.

For note: more information:
* WSL docs - https://learn.microsoft.com/windows/wsl/
* Oh My Zsh - https://github.com/ohmyzsh/ohmyzsh
* Starship - https://starship.rs/
* fnm - https://github.com/Schniz/fnm
* rbenv - https://github.com/rbenv/rbenv
