# eye-ascii

![Preview of the ASCII eye](docs/preview.gif)

**[Live demo](https://YOUR_USERNAME.github.io/eye-ascii/)** (the original HTML page, in your browser)

An animated, interactive ASCII art eye, right inside your Kitty terminal. It starts closed, slowly
opens, lazily follows your mouse cursor and blinks at random intervals.

## Requirements

| Need | Why |
| --- | --- |
| Arch Linux | Supported system |
| [Kitty](https://sw.kovidgoyal.net/kitty/) | Displays the images and reports the mouse |
| Python 3 | Runs the `eye` launcher (no extra modules) |
| Chromium | Runs the page in the background, without a window |
| DejaVu fonts | Draws the ASCII characters |
| Git, unzip | Only to download the project |

Install everything:

    sudo pacman -S --needed python chromium kitty ttf-dejavu git unzip

## Installation

Choose **one** method.

### 1. With Git (recommended)

    git clone https://github.com/YOUR_USERNAME/eye-ascii.git
    cd eye-ascii
    bash install.sh

### 2. From the ZIP
On GitHub, click **Code > Download ZIP**, then:

    unzip eye-ascii-main.zip
    cd eye-ascii-main
    bash install.sh

`install.sh` installs the dependencies, copies `eye` to `/usr/local/bin` and the page to
`/usr/local/share/eye-ascii`.

### 3. As a pacman package

    sudo pacman -S --needed base-devel git
    git clone https://github.com/YOUR_USERNAME/eye-ascii.git
    cd eye-ascii
    makepkg -si

> `yay -S eye-ascii-git` does not work yet: the package is not published on the AUR.

## Usage

Open Kitty, then run:

    eye

`sudo eye` also works. Root is not required: under `sudo`, privileges are dropped before Chromium
starts. Press `q`, `Esc` or `Ctrl+C` to quit.

Smaller images, for slower machines:

    EYE_MAXW=800 eye

## Uninstall

Installed with `install.sh`:

    bash uninstall.sh

Installed with `makepkg`:

    sudo pacman -R eye-ascii-git

## Troubleshooting

| Problem | Fix |
| --- | --- |
| “ce programme nécessite le terminal Kitty” | Run the command inside a Kitty window |
| “installez le paquet chromium” | `sudo pacman -S chromium` |
| `/usr/bin/eye existe déjà` | Remove the package first: `sudo pacman -R eye-ascii-git` |
| Slow or sluggish eye | `EYE_MAXW=800 eye` |

## Windows (WSL, untested)

In an administrator PowerShell, run `wsl --install archlinux`. Inside Arch, install the
requirements, follow method 1, start `kitty`, then run `eye` in the Kitty window.

## How it works
`oeil.html` runs in a headless Chromium instance. The `eye` launcher streams each frame to the
terminal with the Kitty graphics protocol and sends mouse movements back to the page. Nothing is
pre-recorded.

## Limitations
- Kitty only. tmux and SSH are not supported.
- The terminal displays images of the page's canvas, not text characters.
- Below 20 frames per second, eye movements look slowed down.
- The mouse is only tracked while it is over the Kitty window.

<img width="640" height="360" alt="preview" src="https://github.com/user-attachments/assets/0e2c018d-c544-44a9-a2b1-431a6af1932f" />

<img width="640" height="360" alt="preview" src="https://github.com/user-attachments/assets/ae250697-64e3-4a6c-8003-30c6d1a40162" />
